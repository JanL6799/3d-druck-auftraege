# 3D-Druck Auftragserfassung

Stand: 22. Juli 2026

Werkzeug zum Erfassen und Kalkulieren von 3D-Druckaufträgen, die über eBay, Etsy oder Amazon
hereinkommen. STL/3MF laden → Material und Farbe wählen → Preis → Auftragsblatt als PDF.
Aufträge werden lokal mit Status, Suche und Filter verwaltet; Bestellungen kommen per
CSV-Import, raus geht es per Backup-JSON und Umsatz-CSV.

Seit der zehnten Runde in zwei Seiten aufgeteilt: `index.html` ist die öffentliche, cleane
Seite für alle, die die Domain aufrufen (Modell hochladen, Preis sehen, per Mail anfragen).
`backend.html` ist Jans eigenes Werkzeug für Kalkulationsbasis, Auftragsdaten und die
Auftragsliste — öffnet er selbst, wenn eine Anfrage reingekommen ist. Details unter
„Öffentliche Seite vs. Backend" weiter unten.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | Öffentliche Seite: Modell, Kalkulation, Material, Kontakt, Notizen, PDF, Mail — keine Auftragsverwaltung |
| `backend.html` | Internes Backend: zusätzlich Kalkulationsbasis, Auftragsdaten, Aufträge (Suche/Filter/Frist-Sortierung/CSV-Import/Backup), Slicer-Zeit-Übersteuerung |
| `impressum.html` | Impressum nach § 5 TMG **und** Datenschutzerklärung nach DSGVO (seit der Kontakt-E-Mail-Erhebung nötig) |
| `server/api-server.js` | Optionaler API-Server auf dem Pi (Backup, Mail-Versand, Kalkulationsbasis), siehe unten |
| `deploy/setup-mail-feature.sh` | Einmal-Setup-Skript für den Resend-Mailversand auf dem Pi (systemd-Unit + nginx-Route + Webroot-Kopie), siehe „Deployment" |
| `deploy/setup-backend-lokal.sh` | Einmal-Setup-Skript: sperrt backend.html von der öffentlichen Domain weg, macht es nur im Heimnetz erreichbar, siehe „Deployment" |
| `deploy/setup-ki-vorschlag.sh` | Einmal-Setup für den KI-Vorschlag (Key in die Unit, nginx-Route für **beide** Sites, Webroot-Kopien). Mit `--nur-backend` bleibt die öffentliche Seite unangetastet, siehe „Deployment“ |
| `dev/serve.mjs` | Nur lokal: liefert `index.html` aus und proxyt `/api/*` an den Dienst, damit beides dieselbe Origin hat (`npm run dev`). Wird nicht deployed |
| `dev/foto-moderation-testen.sh` | Testet `/api/model` gegen die Live-Domain mit einem echten Foto — sagt an, ob angenommen oder mit welcher Kategorie abgelehnt. Speichert nichts. |
| `README.md` | Kurzvorstellung mit Screenshot (`docs/screenshot.png`) |
| `tests/e2e.mjs` | 45 Playwright-Tests gegen beide Seiten (`page` = index.html, `pageB` = backend.html) |
| `tests/server.mjs` | 44 Tests der reinen Server-Logik ohne Netz (Rate-Limit, Palette-Prüfung, Schema- und Prompt-Bau) |
| `.github/workflows/test.yml` | CI: Tests laufen bei jedem Push |

## Deployment

Läuft produktiv auf dem Raspberry Pi unter `https://drucken.luetje.me`, zusätzlich zur
lokalen Doppelklick-Nutzung. Setup:

- **nginx liefert `index.html` öffentlich** aus `/var/www/drucken.luetje.me/index.html`
  (Port 80, kein PHP/Node dahinter — reine Datei). Nicht direkt aus dem Repo-Checkout im
  Home-Verzeichnis, weil `/home/jan` `drwx------` ist und `www-data` da nicht durchkäme.
- **`backend.html` liegt separat und nur im Heimnetz** unter `/var/www/backend.druckauftrag/`,
  ausgeliefert von einer eigenen nginx-Site auf Port 8080 — dieser Port ist **nicht** im
  Cloudflare-Tunnel konfiguriert (siehe unten) und damit von außen unerreichbar, zusätzlich per
  `allow`/`deny` auf private Adressbereiche beschränkt. Aufruf: `http://<Pi-LAN-IP>:8080/`.
  `deploy/setup-backend-lokal.sh` richtet das ein (siehe unten) — vorher unbedingt die
  bestehende Auftragsliste per „Backup exportieren" sichern, der Ortswechsel ist ein
  Origin-Wechsel und nimmt den bisherigen `localStorage`-Stand nicht automatisch mit.
- **Cloudflare Tunnel** (`cloudflared`, systemd-Dienst, `enabled`) verbindet den Pi ausgehend
  mit Cloudflare — kein eingehendes Port-Forwarding nötig. Grund: Der Hauptanschluss läuft
  über Starlink, das hinter Carrier-Grade-NAT sitzt (WAN-IP im `100.64.0.0/10`-Bereich),
  klassisches Port-Forwarding auf der Router-WAN-IP geht dort ins Leere. Der DSL-Zweitanschluss
  hängt zusätzlich hinter einem doppelten NAT. Tunnel umgeht beides.
- **DNS:** `drucken.luetje.me` ist ein CNAME auf den Tunnel (von `cloudflared tunnel route dns`
  gesetzt), TLS/HTTPS übernimmt Cloudflare am Edge. Kein certbot/Let's-Encrypt-Zertifikat auf
  dem Pi nötig.
- **Update nach Codeänderung:** `index.html` liegt nicht automatisch aktuell im Webroot, nach
  `git pull` manuell nachziehen: `sudo cp index.html /var/www/drucken.luetje.me/`. Für
  `backend.html` dieselbe Kopie nach `/var/www/backend.druckauftrag/` (oder das Setup-Skript
  erneut laufen lassen, siehe unten).
- **API-Server** (`server/api-server.js`, systemd-Dienst `druckauftrag-backup`, nur
  `127.0.0.1:8181`), vier Routen:
  - `POST /api/backup` — aktuelle Auftragsliste (`persistOrders()` ruft das bei jeder Änderung
    mit) landet unter `/var/backups/druckauftrag/` (`latest.json` + eine Tageskopie).
  - `POST /api/send-mail` — verschickt die Auftrags-Mail über die **Resend-API**
    (`https://api.resend.com/emails`) inklusive echtem Dateianhang (Modell als STL, Stand als
    JSON, jeweils base64 im Request-Body vom Client) und `reply_to` (die vom Kunden
    eingetragene Kontakt-E-Mail, serverseitig per Regex geprüft). Absender `onboarding@resend.dev`
    (Resend-Testdomain, funktioniert ohne eigene Domain-Verifizierung nur an die eigene
    Resend-Account-Adresse — reicht, weil immer an `jan@luetje.me` verschickt wird). Für Mails
    an andere Adressen müsste `luetje.me` erst bei Resend verifiziert werden (DNS-Einträge über
    Cloudflare).
  - `GET`/`POST /api/calcbase` — Kalkulationsbasis als kleine JSON-Datei unter
    `/var/backups/druckauftrag/calcbase.json`. Ersetzt seit der Trennung von `backend.html`
    auf einen eigenen Origin den früheren `localStorage`-Sharing-Mechanismus (siehe
    „Öffentliche Seite vs. Backend").

  nginx leitet die Pfade weiter — **öffentliche Site** bekommt `/api/send-mail` und
  `/api/calcbase` (GET, von index.html gelesen), **Heimnetz-Site** (`backend-lokal`, Port 8080)
  bekommt zusätzlich `/api/backup` und schreibt `/api/calcbase` (POST). `X-Backup-Secret` ist
  **kein echtes Geheimnis** — die Apps sind clientseitige Seiten, der Wert steht im Quelltext
  und im öffentlichen GitHub-Repo. Er bremst nur zufälliges Abgreifen durch Bots, kein Schutz
  gegen gezielte Angriffe. Der **Resend-API-Key dagegen ist ein echtes Geheimnis** und steht nur
  server-seitig als Umgebungsvariable — niemals im Quelltext oder im Repo committen. Setup auf
  dem Pi:
  ```
  sudo mkdir -p /var/backups/druckauftrag
  sudo chown jan:jan /var/backups/druckauftrag
  ```
  systemd-Unit `/etc/systemd/system/druckauftrag-backup.service`:
  ```
  [Unit]
  Description=API-Server für die 3D-Druck-Auftragserfassung (Backup, Mail-Versand, Kalkulationsbasis)
  After=network.target

  [Service]
  ExecStart=/usr/bin/node /home/jan/3d-druck-auftraege/server/api-server.js
  Environment=BACKUP_SECRET=<gleicher Wert wie BACKUP_SECRET in index.html/backend.html>
  Environment=BACKUP_DIR=/var/backups/druckauftrag
  Environment=RESEND_API_KEY=<Resend-API-Key, NICHT ins Repo>
  Environment=MAIL_TO=jan@luetje.me
  Restart=on-failure
  User=jan

  [Install]
  WantedBy=multi-user.target
  ```
  nginx-Ergänzung in `/etc/nginx/sites-available/drucken.luetje.me` (vor der `location /`):
  ```
  location /api/send-mail {
      proxy_pass http://127.0.0.1:8181/send-mail;
      client_max_body_size 35m;
  }
  location /api/calcbase {
      proxy_pass http://127.0.0.1:8181/calcbase;
  }
  ```
  Danach `sudo systemctl daemon-reload && sudo systemctl enable --now druckauftrag-backup`
  und `sudo systemctl reload nginx`.

  `deploy/setup-mail-feature.sh` automatisiert die Resend-/systemd-Seite davon (Webroot-Kopie,
  Unit-Umstellung inkl. `RESEND_API_KEY`-Abfrage, `/api/send-mail`-Route) — `BACKUP_SECRET`/
  `BACKUP_DIR` übernimmt es unverändert aus der laufenden Unit, fragt nur den Resend-Key
  interaktiv ab (landet nirgends im Klartext im Repo oder in einer Konversation). Aufruf:
  `sudo bash deploy/setup-mail-feature.sh`.

  `deploy/setup-backend-lokal.sh` richtet die Heimnetz-Site für `backend.html` ein (eigener
  Webroot, eigene nginx-Site auf Port 8080, `/api/backup`+`/api/calcbase`-Route dort, ergänzt
  `/api/calcbase` auf der öffentlichen Site) und entfernt `backend.html` aus dem öffentlichen
  Webroot, falls es dort lag. Fragt vorher interaktiv, ob die Auftragsliste schon exportiert
  wurde (Origin-Wechsel, siehe oben). Aufruf: `sudo bash deploy/setup-backend-lokal.sh`.

**Kein `build_standalone.py` wie in den anderen Ordnern.** Diese Seite wurde von vornherein als
vollständiges HTML-Dokument mit eigenem `<head>` geschrieben, nicht als Artifact-Quelle. Sie hat
keine externen Abhängigkeiten: STL-/3MF-Parser, 3D-Renderer und PDF-Ausgabe sind selbst
geschrieben, kein CDN, kein Server. Das 3MF-Entpacken liest das ZIP-Zentralverzeichnis von Hand
und nutzt für Deflate das native `DecompressionStream` des Browsers — keine Bibliothek. Falls die
Seite später als Artifact veröffentlicht werden soll, muss der `<head>` raus — dann lohnt ein
Build-Skript wie bei PV und E-Auto.

## Öffentliche Seite vs. Backend

`index.html` (öffentlich, `https://drucken.luetje.me`) und `backend.html` (nur im Heimnetz,
eigener Port, siehe „Deployment") sind zwei separate HTML-Dokumente auf **unterschiedlichen
Origins** — sie teilen sich deshalb **keinen** `localStorage` mehr. Was sie trotzdem
verbindet, läuft über den API-Server auf dem Pi (`server/api-server.js`, `/api/calcbase`).

- **index.html** (öffentlich): Modelldatei, Druckeinstellungen, Kalkulation, Material & Farbe,
  Kontakt-E-Mail (Pflichtfeld für „Per Mail senden"), „PDF exportieren", „Per Mail senden"
  (hervorgehoben, steht als letzter Knopf in der Kopfzeile — die Hauptaktion für alle, die die
  Seite aufrufen). Kennt weder Kalkulationsbasis-Eingabefelder noch Auftragsdaten noch die
  Auftragsliste. Die Kalkulationsbasis holt es per `fetch("/api/calcbase")` einmal beim Laden
  (`CALCBASE`-Objekt im Code, mit eingebauten Startwerten als Fallback, falls der API-Server
  nicht erreichbar ist, z. B. beim lokalen Doppelklick-Öffnen ohne Server).
- **backend.html** (intern, für Jan, nur im Heimnetz erreichbar): identisch zu index.html,
  zusätzlich Kalkulationsbasis (schreibt bei jeder Kalkulation per `POST /api/calcbase`),
  Auftragsdaten und Aufträge (Suche, Status, Filter, Frist-Sortierung, CSV-Import, Backup,
  Umsatz-CSV) — die komplette bisherige Anwendung, nur umbenannt/mit Link zurück zur
  öffentlichen Seite im Footer.
- **Warum kein `#orderId`/`#buyer` mehr in index.html:** Diese Felder waren Jans eigene
  Bestell-Verwaltung, nicht Teil dessen, was jemand von außen ausfüllen soll. Wer über
  index.html eine Anfrage schickt, trägt nur seine eigene Kontakt-E-Mail ein und schickt den
  Rest über „Per Mail senden" — Jan trägt Plattform/Bestellnummer/Käufer erst im Backend nach,
  wenn er die Mail bearbeitet.
- **PDF/Mail auf index.html ohne Auftragsdaten:** Beide Funktionen laufen unverändert, zeigen
  für Plattform/Bestellnummer/Käufer/Liefern-bis/Notizen aber leer bzw. „–", weil es dafür kein
  Eingabefeld mehr gibt (`g()`-Helfer in beiden Handlern ist jetzt Null-sicher).
- **Kontakt-E-Mail:** Pflichtfeld auf beiden Seiten, erste Karte in der rechten Spalte (bewusst
  ganz oben, direkt neben der Modell-Karte sichtbar — nicht erst nach dem Scrollen). `#customerEmail`,
  einfache Regex-Prüfung client- und serverseitig, `autocomplete="off"` gegen Browser-Autofill.
  Geht als `replyTo` an `/api/send-mail`, der Server reicht sie als `reply_to` an Resend weiter —
  eine normale Antwort im Mailprogramm geht damit direkt an den Kunden, nicht an die
  Resend-Testabsenderadresse. Steht zusätzlich als Klartextzeile („Kontakt: …") im Mailtext,
  falls jemand die Mail ohne Antwortfunktion weiterverarbeitet.
- **Kontakt-E-Mail wird nirgends gespeichert.** Bewusst nicht Teil von `FIELDS` (mit Kommentar
  im Code markiert, damit sie dort nicht versehentlich ergänzt wird) — landet deshalb weder im
  `STORE_KEY`-Autoload noch im JSON-Download von „Stand speichern" noch in einem
  Auftrags-Snapshot. Einzige Verwendung ist der direkte Mailversand. Durch `tests/e2e.mjs`
  regressionsgesichert (füllt die Adresse, klickt „Stand speichern", prüft `localStorage` und
  `snapshot()` explizit auf Abwesenheit).
- **Frist-Countdown (nur Backend):** `dueDays()`/`dueLabel()` errechnen aus dem
  „Liefern bis"-Feld die Resttage und zeigen sie als kleine Badge neben dem Status
  (grau = mehr als 2 Tage, amber = ≤ 2 Tage/heute fällig, rot = überfällig). Zwei Sortierchips
  über der Auftragsliste („Neueste zuerst" / „Frist zuerst") schalten zwischen Speicherdatum
  und Dringlichkeit um; Aufträge ohne Termin landen bei „Frist zuerst" ans Ende statt das
  Ergebnis zu verfälschen.
- **Slicer-Zeit-Übersteuerung nur im Backend.** index.html rechnet immer mit der eingebauten
  Schätzung, `parseSlicerTime()`/das Eingabefeld existieren dort nicht mehr. `calc()` auf
  index.html hat dadurch kein `slicer`-Flag mehr im Rückgabewert (auf beiden Seiten sonst
  identischer Rechenweg).
- **Notizen-Kommentar ist auf index.html zurück**, aber als eigene, volle Breite einnehmende
  Karte ganz unten auf der Seite (nicht mehr Teil der entfernten Auftragsdaten-Karte). Nutzt
  bewusst dieselbe Feld-ID `notes` wie im Backend — die schon vorhandene Mail-/PDF-Logik
  (`g("notes")`) greift dadurch ohne weitere Änderung. Anders als die Kontakt-E-Mail **wird**
  der Kommentar über „Stand speichern" gesichert (Teil von `FIELDS`) — unkritisch, kein
  Datenschutzthema wie bei der E-Mail-Adresse.

## Was drin ist

Ab hier gilt alles für beide Seiten, außer wo **(nur Backend)** steht.

- **Auftragsliste (nur Backend):** mehrere Aufträge nebeneinander, lokal in `localStorage`
  (`druckauftrag.orders.v1`). „Sichern“ legt den aktuellen Stand ab bzw. aktualisiert den
  geladenen Auftrag, „Neu“ beginnt einen frischen. Klick auf einen Eintrag lädt ihn zurück.
  Jeder Auftrag hat einen **Status** (offen → gedruckt → versendet → bezahlt, Klick aufs
  Badge schaltet weiter), dazu **Suche** (Bestellnummer/Käufer/Plattform) und **Filter-Chips**
  pro Status. **⧉ dupliziert** einen Auftrag für Wiederholungskäufe — gleiches Modell und
  gleiche Einstellungen, Käufer/Bestellnummer/Termin leer.
- **Frist-Countdown & Sortierung (nur Backend):** Badge neben dem Status zeigt die Resttage
  bis „Liefern bis" (grau/amber/rot je nach Dringlichkeit), zwei Chips über der Liste
  schalten zwischen „Neueste zuerst" (Standard) und „Frist zuerst" um. Rein internes
  Hilfsmittel zum eigenen Priorisieren — Kunden sehen weder die Auftragsliste noch dieses
  Feld, index.html hat kein „Liefern bis"-Eingabefeld.
- **Speicher-Diät (nur Backend):** Aufträge betten die Modellgeometrie nicht mehr einzeln ein,
  sondern referenzieren sie per Hash im deduplizierten Mesh-Speicher (`druckauftrag.meshes.v1`).
  Zehn Aufträge mit demselben Modell kosten so nur einmal Quota; verwaiste Geometrien werden
  beim Löschen aufgeräumt. Alte Aufträge mit eingebetteter Geometrie laden weiterhin.
- **Backup & Buchhaltung (nur Backend):** „Backup exportieren/laden“ sichert die komplette
  Auftragsliste inklusive Geometrien als eine JSON-Datei (Import überspringt bereits vorhandene
  IDs) — wichtig, weil `localStorage` browsergebunden ist. „Umsatz-CSV“ exportiert Datum,
  Plattform, Bestellnummer, Käufer, Status und Bruttopreis mit Semikolon und BOM für Excel.
- **CSV-Import (nur Backend):** Bestellexport von eBay, Etsy oder Amazon per Drag-and-drop oder
  Einfügen. Erkennt Trennzeichen (`;`, Tab, `,`) und die Spalten für Bestellnummer und Käufer
  selbst, entdoppelt und legt jede Bestellung als Auftrag an. Alles lokal, keine API, kein Server.
- **Upload:** STL binär und ASCII sowie 3MF, per Drag-and-drop. Alles bleibt lokal im Browser.
  Der 3MF-Parser ist namespace-fest (auch `<m:object>`-Prefixe), rechnet das `unit`-Attribut
  nach mm um (micron bis meter) und löst die 3MF-Production-Extension auf: Bambu Studio lagert
  die Geometrie bei größeren Modellen in eine eigene Datei im ZIP aus (z. B.
  `3D/Objects/object_1.model`), referenziert per `<component p:path="…">` aus der Hauptdatei
  `3D/3dmodel.model` — der Parser lädt diese Datei dateiübergreifend nach.
- **Wasserdichtheits-Check:** Beim Laden wird geprüft, ob jede Kante zu genau zwei Dreiecken
  gehört. Löchrige Meshes liefern beliebig falsche Volumina — statt still einen falschen Preis
  zu zeigen, warnt die App mit der Zahl der offenen Kanten. (Ab 300.000 Dreiecken wird die
  Prüfung aus Tempogründen übersprungen.)
- **Slicer-Zeit (nur Backend):** Die eingebaute Druckzeit-Schätzung lässt sich pro Auftrag durch
  die echte Zeit aus dem Slicer übersteuern (Formate: `4:30`, `270`, `1,5h`) — Maschinen- und
  Stromkosten rechnen dann exakt. Kalkulation und PDF kennzeichnen das mit „Slicer“.
- **Vorschau:** eigener Software-Renderer auf Canvas (Painter's Algorithm, Flat-Shading),
  drehbar, zoombar, in der gewählten Filamentfarbe. Ab ~40.000 Dreiecken wird die Vorschau
  ausgedünnt (jedes n-te Dreieck), damit das Drehen flüssig bleibt — die Kalkulation rechnet
  immer mit dem vollen Mesh, und der Hinweis unter dem Canvas zeigt die Reduktion an.
- **Bauraum:** X/Y/Z einstellbar nur im Backend (Startwert 256³), die Größenwarnung selbst läuft
  auf beiden Seiten (index.html liest die Werte nur aus `CALCBASE`). Berücksichtigt ein Drehen
  um 90° in der Ebene (sortierte Grundfläche gegen sortierte Bett-Grundfläche, Höhe separat).
- **Material & Farbe:** 90 offizielle Bambu-Lab-Farben (PLA Basic/Matte/CF/Translucent/Pure,
  PETG Basic/CF), gruppiert nach Linie mit Preis pro kg — bewusst keine eigene Farbe mehr, da
  nur gekauft und gedruckt werden kann, was Bambu tatsächlich anbietet. Die Farbwahl legt
  Material (Preis, Dichte, Tempo) und Farbe in einem Schritt fest, keine separate
  Materialliste mehr.
- **Einstellungen:** Füllung, Schichthöhe, Wandlinien, Stückzahl, Skalierung.
- **PDF:** einseitiges A4-Auftragsblatt mit Vorschaubild über den Druckdialog → „Als PDF sichern“.
  Bewusst ohne jsPDF, das wäre eine externe Abhängigkeit.
- **Mail:** „Per Mail senden“ verschickt Auftrag, Modell (als STL) und Stand direkt über den
  API-Server auf dem Pi (Resend-API) an Jan — echter Anhang, kein mailto:-Link und kein
  manueller Download mehr. Erfordert eine Kontakt-E-Mail (Pflichtfeld, siehe „Öffentliche Seite
  vs. Backend"), die als `reply_to` mitgeht. Siehe „Deployment“ oben.
- **Zwischenstand:** JSON-Download inklusive Modellgeometrie und Farbe.
  Zusätzlich in `localStorage` (Schlüssel `druckauftrag.v2`) → beim Öffnen ist der letzte Stand da.

## Rechenmodell

```
Schale  = min(Volumen, Oberfläche × Wandlinien × 0,4 mm)
Solid   = Schale + (Volumen − Schale) × Füllung
Gramm   = Solid × Dichte / 1000
Stunden = Solid / (8 mm³/s × Tempo × (Schichthöhe / 0,2)) / 3600 × 1,25
Preis   = ((Material + Strom + Maschine) × (1 + Marge) + Rüsten) × Stück × (1 + MwSt.) + Versand
```

Versand ist eine feste Pauschale von **4,99 €** (`SHIPPING`), nur mit gesetztem Haken „Versand
gewünscht" im Kontakt-Block, und fällt **einmal pro Auftrag** an — nicht je Stück, deshalb steht
sie außerhalb der `× Stück`-Klammer und wird aus allen „pro Stück"-Angaben herausgerechnet.

Strom ist eine eigene Position: **Leistung (W) × Druckzeit × €/kWh**. Startwerte 120 W und
0,27 €/kWh (Jans Tarif). Wichtig: In „Maschine €/h“ gehören nur Abschreibung, Düsen und Wartung —
**ohne Strom**, sonst zählt er doppelt. Der Faktor 1,25 in der Zeitformel deckt Bewegung und
Retraktion ab, die 8 mm³/s sind der Referenzdurchsatz bei 0,2 mm Schicht und PLA.

Keine Plattformgebühr mehr (früher fest für eBay/Etsy/Amazon hinterlegt, auf Wunsch entfernt).
Kein Materialaufschlag für Stützstrukturen mehr (früher ein freier Prozentregler, ebenfalls auf
Wunsch entfernt) — Solid rechnet jetzt direkt aus Schale und Füllung, ohne Zuschlag.

Weitere Startwerte: Maschine 1 €/h, Rüsten 1,50 €, Marge 15 %, MwSt. 0 %, Bauraum 256 × 256 ×
256 mm (frei einstellbar).

## Verifiziert

Die früheren Ad-hoc-Prüfungen sind jetzt **31 eingecheckte Playwright-Tests** (`tests/e2e.mjs`),
die bei jedem Push per GitHub Actions laufen (`npm test` lokal). Läuft gegen zwei parallele
Playwright-Pages: `page` (index.html) für alles Öffentliche, `pageB` (backend.html) für
Kalkulationsbasis/Auftragsdaten/Aufträge. Abgedeckt:

- Testwürfel 20 mm → **exakt 8000 mm³** über STL- und 3MF-Pfad, inklusive Abmessungen.
- Wasserdichtheit: intakter Würfel warnt nicht, Würfel mit fehlendem Dreieck warnt.
- 3MF mit ausgelagerter Objektdatei (Production Extension, z. B. aus Bambu Studio) wird
  korrekt aufgelöst.
- Slicer-Zeit `2:30` übersteuert die Schätzung („2 h 30 min · Slicer“) und lässt sich leeren —
  auf `pageB` (index.html hat das Feld nicht mehr, eigener Test prüft dessen Abwesenheit).
- Bauraum-Warnung inkl. 90°-Rotationslogik (12 × 30 passt, 12 × 20 nicht) — auf `pageB`.
- CSV-Import filtert Duplikate/Leerzeilen; Klick lädt Bestellnummer und Käufer — auf `pageB`.
- Auftragsänderung löst einen Server-Backup-Versuch aus (`POST /api/backup`, fire-and-forget) —
  auf `pageB`.
- Status weiterschalten + Filter-Chips + Suche — auf `pageB`.
- Auftrag sichern legt `meshHash` statt eingebetteter Geometrie ab, Mesh-Speicher gefüllt —
  auf `pageB`.
- Duplizieren übernimmt das Modell, leert Käufer/Bestellnummer — auf `pageB`.
- Backup-Restore übernimmt neue Aufträge und überspringt bekannte IDs — auf `pageB`.
- Frist-Countdown zeigt „X Tage überfällig"/„noch X Tage" korrekt und „Frist zuerst" sortiert
  überfällig → bald fällig → weit entfernt → ohne Termin — auf `pageB`.
- Farbwahl legt das Material (und damit den Materialpreis) für die Kalkulation fest.
- Versand-Haken: +4,99 € einmalig (auch bei Stückzahl 2), Stückpreis ohne Versand, Haken
  überlebt den Stand-Rundlauf, `SHIPPING` auf beiden Seiten identisch.
- Mail-Button warnt ohne gültige Kunden-E-Mail (leer oder falsches Format).
- Kontakt-E-Mail landet nach „Stand speichern" weder in `localStorage` noch in `snapshot()` —
  auf beiden Seiten einzeln geprüft; der Notizen-Kommentar dagegen **wird** gesichert (bewusster
  Unterschied, siehe „Öffentliche Seite vs. Backend").
- Mail-Versand: „Per Mail senden“ schickt Auftrag inkl. echtem STL- und Stand-JSON-Anhang an
  `/api/send-mail`, mit der Kunden-E-Mail als `replyTo` im Payload, als „Kontakt: …“-Zeile und
  dem Notizen-Kommentar als „Notizen: …“-Zeile im Mailtext; ohne geladenes Modell erscheint
  stattdessen eine Warnung. Mailtext enthält bewusst kein Plattform/Bestellnummer/Käufer/
  Liefern-bis mehr (index.html hat diese Felder nicht).
- Darstellung-Umschalter merkt sich die Wahl über einen Reload.
- v1-Stand migriert (einmal mit der vollen Feldliste auf `pageB`, einmal mit der kurzen
  Feldliste auf `page`), neuere Formate werden mit klarer Meldung abgelehnt.
- index.html: Mail-Button ist hervorgehoben und steht nach PDF, Kalkulationsbasis/Auftragsdaten/
  Aufträge/Modal existieren nicht im DOM.
- backend.html: Kalkulationsbasis/Auftragsdaten/Aufträge existieren weiterhin vollständig.
- Kein einziger JS-Fehler im gesamten Lauf, auf beiden Seiten.

Aus früheren Runden zusätzlich von Hand geprüft: Stromformel linear (doppelter Preis/Leistung →
doppelte Kosten), Speichern/Laden-Rundlauf identisch, PDF-Summe deckt sich mit der Anzeige.

## Grenzen des Modells

1. **Die Druckzeit-Schätzung bleibt eine Durchsatz-Näherung, kein Slicing.** Sie kennt weder
   Beschleunigungswerte noch reale Stützgeometrie. Im Backend lässt sich die echte Slicer-Zeit
   ins Übersteuerungsfeld eintragen — dann rechnen Maschinen- und Stromkosten exakt. Auf der
   öffentlichen Seite gibt es dieses Feld nicht, dort zählt immer die Schätzung.
2. **Der Datei-Export („Stand speichern“) bettet die Geometrie weiterhin ein** — gewollt, damit
   die JSON-Datei in sich vollständig ist. Nur die Auftragsliste dedupliziert über den
   Mesh-Speicher. Sehr große Modelle können den `localStorage`-Autosave weiterhin sprengen
   (still abgefangen, der Download klappt trotzdem).
3. **v1-Migration ist Best-effort.** `migrateV1()` übernimmt Felder aus einem flachen v1-Objekt;
   was v1 nicht gespeichert hat, kann sie nicht rekonstruieren.
4. **3MF: Farb- und Materialdaten werden ignoriert** — nur die Geometrie zählt für die
   Kalkulation. Einheiten (`unit`-Attribut) und Prefix-Namespaces werden inzwischen korrekt
   behandelt.
5. **Der Wasserdichtheits-Check pausiert ab 300.000 Dreiecken** (sonst hakt das Laden); sehr
   große Meshes werden also ungeprüft kalkuliert.
6. **Der CSV-Import erkennt Spalten über gängige Kopfzeilen-Namen** (Order number/Bestellnummer,
   Buyer/Käufer …). Exotische oder umbenannte Exporte werden nicht gefunden — dann bleibt das
   Einfügefeld für manuelles Nacharbeiten.

## Erledigt

Fünfzehnte Runde (25. Juli 2026):

1. **Versand-Haken im Kontakt-Block** (`#ship`) auf beiden Seiten, direkt unter dem E-Mail-Feld:
   „Versand gewünscht (+4,99 €)". Bewusst **ohne Adressfeld** — die Lieferadresse klärt Jan per
   Mail, die Seite speichert sie nirgends. Die Pauschale (`SHIPPING = 4.99`, in beiden Dateien
   gleich) kommt als Endbetrag auf den Bruttopreis, einmal pro Auftrag statt je Stück; die
   „pro Stück"-Angaben in Kalkulation, PDF und Mail rechnen sie deshalb heraus. Kalkulation und
   PDF zeigen eine eigene Zeile „Versand" (`Abholung`, wenn kein Haken), der Mailtext eine
   Zeile „Versand: …", die über den n8n-Workflow ungeändert in Push und Eingangsbestätigung
   landet. Der Haken hängt im Stand-JSON (`d.ship`, nicht in `FIELDS` — das trägt nur
   `.value`-Felder) und überlebt damit Speichern/Laden und den Auftrags-Snapshot im Backend.
2. **Test dazu** (`npm test`, 31/31 grün): Haken erhöht den Preis um exakt 4,99 € bei Stückzahl
   2, Stückpreis bleibt ohne Versand, Haken kommt aus dem Stand zurück, und `SHIPPING` ist auf
   index.html und backend.html identisch — sonst würde ein geladener Kunden-Stand im Backend
   einen anderen Preis ergeben als der Kunde gesehen hat.

Vierzehnte Runde (24. Juli 2026):

1. **Notizen-Karte in die rechte Spalte verschoben**, direkt unter „Kontakt" statt als eigene
   volle-Breite-Karte ganz unten. Reine DOM-Verschiebung, Feld-ID `notes` unverändert.
2. **iOS-Zoom-Bug behoben:** `input,select,textarea` liefen mit `font-size:15px` — unter 16px
   zoomt Safari beim Fokussieren automatisch rein. Auf 16px angehoben.
3. **`.row`/`.row3` brechen unter 480px auf eine Spalte um** — vorher wurde z. B. der
   Wandstärke-Select ("3 Linien · 1,2 mm") auf iPhone-Breite (390px) auf drei Spalten gepresst
   und der Text dadurch abgeschnitten. Mit Playwright im iPhone-13-Viewport verifiziert.
4. **Modell online suchen (Thingiverse) versucht, dann wieder verworfen.** Server-Proxy
   (`/model-search`, `/model-files`, `/model-download`) und Such-Karte in index.html gebaut und
   mit Playwright durchgetestet, aber die App-Registrierung bei Thingiverse (nötig für den
   `THINGIVERSE_APP_TOKEN`) verlangt mehr Angaben zum Projekt, als das wert war — Feature komplett
   zurückgebaut, kein toter Code übrig. MyMiniFactory und Printables waren aus anderen Gründen
   ohnehin schon ausgeschlossen (MMF: Datei-Download nur mit OAuth-Nutzerkonto, nicht mit
   API-Key; Printables: keine offizielle API, nur ein reverse-engineerter Endpoint). Damit bleibt
   die Modellsuche bei Bedarf ein Thema für später, aktuell lädt man Dateien nur per Drag&Drop.
5. **Deployed:** Commit f9b90b6 gepusht, `index.html` per `sudo cp` ins Live-Webroot
   (`/var/www/drucken.luetje.me/index.html`) kopiert — kein Server-Neustart nötig, da sich nur
   die statische Seite geändert hat (server/api-server.js ist durch den Revert unverändert).
6. **Push bei neuer Bestellung über n8n:** nach erfolgreichem Resend-Versand feuert
   `/send-mail` zusätzlich fire-and-forget gegen `N8N_ORDER_HOOK` (Workflow-Export unter
   `n8n/workflow-1-neue-bestellung.json`, Webhook → Pushover). Bewusst ohne `await` und mit
   verschlucktem Fehler: ein toter n8n darf einen erfolgreich verschickten Auftrag nie zu
   einem Fehler für den Kunden machen. Leeres `N8N_ORDER_HOOK` schaltet den Push ab.
   Ende-zu-Ende getestet am 24. Juli 2026: Mail mit STL+JSON-Anhang kam an, auch über die App.
   Pushover-User-Key in n8n eingetragen, Push-Test am 24. Juli 2026 erfolgreich angekommen.
   Im Export bleibt der Key ein Platzhalter — er gehört nicht ins öffentliche Repo.
7. **Eingangsbestätigung an den Kunden:** derselbe Workflow schickt parallel zum Push eine
   automatische Antwort per Resend (HTTP-Request-Node) an die `replyTo`-Adresse. Ein IF-Node
   davor überspringt den Versand, wenn keine Adresse mitkam; der Node läuft mit
   `onError: continueRegularOutput`, damit ein Fehlschlag den Push nicht mitreißt.
   Der Text sagt bewusst zu, dass noch nichts bestellt ist und keine Kosten entstehen —
   die Bestätigung ist eine Eingangsmeldung, keine Auftragsannahme.
   Zwischen IF und Mail sitzt ein Wait-Node (30 s), damit die Bestätigung nicht in derselben
   Sekunde wie die Anfrage im Postfach liegt.
   **Offen — Absender ist noch die Resend-Testdomain `onboarding@resend.dev`.** Getestet am
   24. Juli 2026, Mail kam an, aber nur weil sie an die eigene Konto-Adresse ging: über die
   Testdomain stellt Resend ausschließlich an den Kontoinhaber zu, echte Kunden bekommen
   nichts. Weder `luetje.me` noch `drucken.luetje.me` sind bei Resend verifiziert (beide
   liefern 403 `domain is not verified`) — die Auftragsmail an Jan lief immer schon über die
   Testdomain, siehe `MAIL_FROM`-Default in `server/api-server.js`. Für den Produktivbetrieb:
   Domain bei Resend mit DKIM/SPF verifizieren, dann `from` im Workflow auf
   `auftrag@luetje.me` umstellen.
   **Import in n8n:** der Workflow liegt in der n8n-SQLite-DB, nicht als Datei — Änderungen
   kommen per `docker cp` + `n8n import:workflow --input=…` rein, danach
   `n8n update:workflow --id=… --active=true` und Container-Neustart. Vorher den Live-Stand
   aus der DB exportieren und die neuen Nodes daran anhängen, nicht diesen Export drüberbügeln:
   der echte Pushover-User-Key und die Credential-IDs stehen nur in der DB.

Dreizehnte Runde (22. Juli 2026):

1. **Slicer-Zeit-Übersteuerung aus index.html entfernt**, existiert nur noch im Backend.
   `parseSlicerTime()` und das `slicer`-Rückgabefeld von `calc()` komplett aus index.html
   entfernt statt nur das Eingabefeld zu verstecken — index.html rechnet jetzt ausschließlich
   mit der eingebauten Schätzung.
2. **Notizen-Kommentar zu index.html zurückgebracht**, aber als eigene, volle Breite
   einnehmende Karte ganz unten auf der Seite statt als Teil der (entfernten)
   Auftragsdaten-Karte. Wird per Mail mitverschickt — die dafür nötige Logik (`g("notes")` in
   PDF/Mail-Handler) war schon vorhanden und musste nicht angefasst werden, da dieselbe
   Feld-ID `notes` wiederverwendet wird. Anders als die Kontakt-E-Mail wird der Kommentar
   bewusst über „Stand speichern" gesichert.
3. **Playwright-Suite angepasst:** Slicer-Zeit-Test auf `pageB` verschoben (lädt jetzt selbst
   ein Modell), neuer Test prüft die Abwesenheit von `#slicerTime` auf index.html, neuer Test
   für die Notizen-Persistenz, Mail-Test um eine Notizen-Zeile ergänzt. 30/30 Tests grün.

Zwölfte Runde (22. Juli 2026):

1. **Kontakt-Karte nach oben verschoben** — jetzt erste Karte der rechten Spalte auf beiden
   Seiten, direkt neben der Modell-Karte sichtbar statt erst nach dem Scrollen.
2. **Impressum um eine Datenschutzerklärung nach DSGVO ergänzt** (`impressum.html`):
   Verantwortlicher, welche Daten verarbeitet werden, Zweck/Rechtsgrundlage (Art. 6 Abs. 1
   lit. b DSGVO), Resend als Auftragsverarbeiter (USA-Übermittlung), Speicherdauer, kein
   Tracking/Cookies, Hinweis auf Server-Logs, Betroffenenrechte. Nötig geworden, weil seit der
   elften Runde erstmals eine E-Mail-Adresse erhoben wird. **Kein Ersatz für eine echte
   Rechtsberatung** — Standardformulierungen auf Basis der tatsächlichen Datenflüsse im Code,
   vor Live-Betrieb idealerweise gegenprüfen lassen, insbesondere ob mit Resend ein
   Auftragsverarbeitungsvertrag (AVV) besteht.
3. **Kontakt-E-Mail explizit gegen jede Speicherung abgesichert:** `autocomplete="off"` gegen
   Browser-Autofill, Code-Kommentar an `FIELDS` markiert die Auslassung als beabsichtigt, zwei
   neue Tests prüfen nach „Stand speichern", dass die Adresse weder in `localStorage` noch in
   `snapshot()` auftaucht. War technisch schon vorher korrekt (nicht Teil von `FIELDS`), jetzt
   zusätzlich hart abgesichert und dokumentiert.

Elfte Runde (22. Juli 2026):

1. **Kontakt-E-Mail-Pflichtfeld ergänzt** (`#customerEmail`, neue Karte „Kontakt" auf beiden
   Seiten). Blockiert „Per Mail senden" mit einer Warnung, solange keine gültige Adresse
   drinsteht. Geht als `replyTo` an `/api/send-mail`, der Server reicht sie geprüft als
   `reply_to` an Resend weiter und ergänzt sie zusätzlich als Klartextzeile im Mailtext.
2. **Frist-Countdown + Sortierung für die Auftragsliste** (nur Backend). Neue Helfer
   `dueDays()`/`dueLabel()` errechnen aus „Liefern bis" die Resttage, zeigen sie als farbige
   Badge (grau/amber/rot), zwei neue Sortier-Chips schalten zwischen „Neueste zuerst" und
   „Frist zuerst" um.
3. **`backend.html` ist nicht mehr aus dem Internet erreichbar**, nur noch im Heimnetz (Port
   8080, außerhalb des Cloudflare-Tunnels, zusätzlich per nginx `allow`/`deny` auf private
   Adressbereiche beschränkt). Löst den in der zehnten Runde offen gelassenen Punkt zur
   fehlenden Zugriffskontrolle. Neues Skript `deploy/setup-backend-lokal.sh`.
4. **Kalkulationsbasis-Sync auf den Server verlegt** (`GET`/`POST /api/calcbase`), weil
   `backend.html` durch Punkt 3 einen eigenen Origin bekam und sich damit keinen `localStorage`
   mehr mit `index.html` teilt. Ersetzt den bisherigen `localStorage`-Sharing-Mechanismus aus
   der zehnten Runde, der dadurch obsolet wurde.
5. **Playwright-Suite erweitert:** E-Mail-Pflichtfeld-Validierung, `reply_to` im Mail-Payload,
   Frist-Countdown-Text und -Sortierung, E-Mail-Feld-Präsenz auf beiden Seiten — 26/26 Tests grün.

Zehnte Runde (22. Juli 2026):

1. **Öffentliche Seite und internes Backend getrennt.** `backend.html` neu angelegt (identische
   Kopie der bisherigen `index.html`), `index.html` um Kalkulationsbasis, Auftragsdaten und
   Aufträge (inkl. CSV-Import, Backup, Umsatz-CSV, Modal) gekürzt — Kunden sehen künftig nur
   Modell, Kalkulation, Material, PDF und Mail. Details unter „Öffentliche Seite vs. Backend".
2. **Kalkulationsbasis wird über `localStorage` geteilt** (`druckauftrag.calcbase.v1`):
   backend.html schreibt bei jeder Kalkulation, index.html liest nur (mit eingebauten
   Startwerten als Fallback) — die Preisrechnung auf der öffentlichen Seite bleibt exakt
   gleich, nur ohne eigenes Eingabefeld für Jans Betriebskosten.
3. **„Per Mail senden“ hervorgehoben, Platz mit „PDF exportieren“ getauscht:** Mail ist jetzt
   der letzte, farbig hervorgehobene Knopf in der Kopfzeile (die Hauptaktion für Besucher der
   Seite), PDF exportieren ist ein normaler Knopf wie „Stand speichern“/„Stand laden“ und steht
   davor. Nur auf index.html geändert, backend.html blieb unverändert.
4. **Playwright-Suite auf zwei Seiten aufgeteilt** (`page`/`pageB`, siehe „Verifiziert"), zwei
   neue Tests ergänzt (Button-Reihenfolge/-Farbe + fehlende/vorhandene Blöcke), 24 statt 21
   Tests insgesamt, alle grün.

Neunte Runde (22. Juli 2026):

1. **Pi-seitiges Setup zur achten Runde nachgezogen.** Der Mail-PR (#16) war gemergt, aber
   drei Schritte auf dem Pi standen noch aus: `index.html` im Webroot war noch der alte
   mailto:-Stand, die systemd-Unit zeigte noch auf das umbenannte `server/backup-server.js`
   (lief unbemerkt auf dem alten, bereits gelöschten Datei-Handle weiter) ohne
   `RESEND_API_KEY`, und nginx kannte nur `/api/backup`, nicht `/api/send-mail`. Alle drei
   Schritte jetzt nachgeholt, `deploy/setup-mail-feature.sh` dafür ergänzt (siehe „Deployment").
2. Verifiziert über `curl -X POST .../api/send-mail` mit leerem Body — lieferte den
   erwarteten Pflichtfelder-Fehler statt eines nginx-404, also Route + neuer Code + Key
   bestätigt aktiv.

Achte Runde (20. Juli 2026):

1. **Mail-Versand auf echten Anhang umgestellt.** mailto: kann technisch keine Anhänge
   transportieren — die bisherige Download-dann-manuell-anhängen-Lösung war dem Nutzer zu
   umständlich. `server/backup-server.js` zu `server/api-server.js` erweitert (neue Route
   `POST /api/send-mail`), verschickt die Mail direkt über die Resend-API mit Modell (STL) und
   Stand (JSON) als echten Anhängen. Erfordert einen Resend-Account + API-Key (Secret, nur
   server-seitig als Umgebungsvariable, nie im Repo).
2. Nebenbei zwei veraltete NOTIZEN-Abschnitte korrigiert, die noch die längst entfernte
   editierbare Materialliste beschrieben (Rest vom Material-&-Farbe-Merge).

Siebte Runde (20. Juli 2026):

1. **Standardwerte der Kalkulationsbasis angepasst:** Maschine 2,50 € → 1 €/h, MwSt. 19 % → 0 %,
   Strompreis 0,25 € → 0,27 €/kWh, Marge 40 % → 15 %.
2. **Materialaufschlag durch Stützen komplett entfernt** (Schalter „Stützen mitdrucken“ +
   Prozentregler) — auf Wunsch, keine Nachfolgefunktion. `Solid` rechnet jetzt direkt aus
   Schale und Füllung, ohne Zuschlag. Damit auch das dann ungenutzte `.switch`/`.tog`-CSS
   (der Schalter) entfernt.

Sechste Runde (20. Juli 2026):

1. **3D-Vorschau bei feinteiligen Modellen grundlegend überarbeitet.** Die bisherige
   Ausdünnung (jedes n-te Dreieck überspringen) half bei Modellen mit sehr feiner Geometrie
   (viele tausend winzige Facetten, z.B. dünne Lamellen/Rippen) nicht — auch das volle,
   unausgedünnte Mesh sah identisch "gepunktet" aus, wie ein Vergleich mit dem echten
   Nutzer-Testmodell (132.636 Dreiecke) zeigte. Ursache: subpixelkleine Dreiecke, kein
   Ausdünnungs-Bug. Jetzt Vertex-Clustering (Ecken auf ein Gitter runden, entartete/doppelte
   Dreiecke danach verwerfen) statt stumpfem Überspringen — verschmilzt benachbarte kleine
   Facetten zu größeren, tatsächlich sichtbaren Flächen. Nebenbei einen echten Bug im
   Canvas-Resize gefunden und behoben: `draw()` prüfte bisher nur die Breite, nicht die Höhe.
2. **Rüsten-Standardwert auf 1,50 € gesenkt** (vorher 3 €).
3. **Bambu-Lab-Preise aktualisiert** auf aktuelle EU-Straßenpreise (Stand 20. Juli 2026,
   siehe Kommentar im Code für Details/Vorbehalt).

Fünfte Runde (20. Juli 2026):

1. **Bugfix: 3MF-Dateien mit externer Objektdatei wurden als leer abgelehnt**
   ("Keine Dreiecke im 3MF-Modell gefunden"). Bambu Studio legt die Geometrie bei größeren
   Modellen in `3D/Objects/*.model` ab und verweist nur per `<component p:path="…">` darauf —
   der Parser las bisher ausschließlich `3D/3dmodel.model`. Jetzt löst er referenzierte Dateien
   im selben ZIP-Archiv rekursiv auf. Regressionstest mit synthetischer Production-Extension-
   Datei ergänzt.

Vierte Runde (20. Juli 2026):

1. **Farbpalette auf echte Bambu-Lab-Farben umgestellt** (90 Farben aus den offiziellen
   Hex-Code-Tabellen für PLA Basic, PLA Matte, PLA-CF, PLA Translucent, PLA Pure, PETG Basic,
   PETG-CF), gruppiert nach Linie mit Preis pro kg. Eigene Farbe anlegen entfernt — es kann nur
   gedruckt werden, was tatsächlich gekauft werden kann.
2. **Kalkulationsbasis ist jetzt standardmäßig eingeklappt**, Pfeil-Button klappt sie auf.
3. **Aufträge-Karte an das Seitenende verschoben**, volle Breite — das Feld, das von Hand
   ausgefüllt wird, steht nicht mehr ganz oben im Weg.

Dritte Runde (19. Juli 2026, erste im eigenen Repo) — alle zwölf Review-Vorschläge:

1. **Auftragsstatus + Filter + Suche** (offen/gedruckt/versendet/bezahlt, Chips, Volltextsuche).
2. **Komplett-Backup** der Auftragsliste als eine JSON, Import mit ID-Deduplizierung.
3. **Slicer-Zeit-Übersteuerung** für exakte Maschinen- und Stromkosten.
4. **Auftrag duplizieren** für Wiederholungskäufe.
5. **Umsatz-CSV** für die Buchhaltung (Semikolon + BOM, Excel-tauglich).
6. **Wasserdichtheits-Check** — kein stiller Falschpreis mehr bei löchrigen Meshes.
7. **Mesh-Deduplizierung** in der Auftragsliste (Hash-Referenzen statt Geometrie-Kopien).
8. PDF-Fehlermeldung nennt jetzt auch 3MF.
9. **3MF namespace-fest + `unit`-Umrechnung** (micron bis meter).
10. **Vorschau-Ausdünnung** ab ~40.000 Dreiecken gegen Ruckeln.
11. **README** mit Screenshot.
12. **16 Playwright-Tests eingecheckt + GitHub-Actions-CI.**

Erste Runde (PR #1 im alten Sammel-Repo) — durchgängig lokal, ohne Server:

1. **CSV-Import statt reiner Handerfassung.** eBay/Etsy/Amazon erlauben einen CSV-Bestellexport;
   der wird lokal geparst und legt die Aufträge automatisch an. Der ursprünglich befürchtete
   API-/Server-Zwang entfällt damit — die „läuft lokal per Doppelklick“-Eigenschaft bleibt.
   *(Ein echter Live-Abgleich per Plattform-API bräuchte weiterhin einen Server; das ist bewusst
   nicht gebaut.)*
2. **3MF zusätzlich zu STL.** Eigener ZIP-Reader plus natives `DecompressionStream` — keine
   Bibliothek. STEP bleibt außen vor, das bräuchte einen CAD-Kernel.
3. **Auftragsliste** oben links: mehrere Aufträge in `localStorage` statt einer JSON pro Auftrag.

Zweite Runde:

4. **Eigene Einkaufspreise als Standard.** „Als Standard sichern“ legt Jans Materialpreise in
   `localStorage` ab; neue Aufträge starten damit statt mit den Marktschätzungen. „Marktwerte
   laden“ holt die Schätzwerte zurück.
5. **Bauraum konfigurierbar + v1 wieder ladbar.** X/Y/Z frei einstellbar mit 90°-Rotationslogik
   in der Warnung; `applyState()` migriert v1-Stände (best-effort) und lehnt neuere Formate mit
   klarer Meldung ab.

### KI-Vorschlag für Druckeinstellungen — **am 04.09.2026 entfernt**

Gab es kurz: `POST /api/ai-suggest` füllte aus einer Freitext-Beschreibung Material, Farbe und
Druckeinstellungen vor. Wieder ausgebaut, weil es für Jan im Alltag keinen Nutzen hatte („war
nur nett"). Sauber zurückgebaut: Route, Handler, die Karte „Beschreib dein Vorhaben" in beiden
Seiten, die zugehörigen Tests und die nginx-Route. Die Palette-/Schema-Helfer im Server
(`buildSchema`, `systemPrompt`, `buildRequestBody`, `validPalette`, `clampInfill`) sind
geblieben — sie werden von `/api/scad` und `/api/model` weiterverwendet.

### Modell aus Beschreibung (OpenSCAD)

`POST /api/scad` — **nur im Heimnetz**, bewusst nicht auf der öffentlichen Seite. Dahinter
wird generierter Code auf dem Pi ausgeführt; das gehört nicht an einen offenen Endpunkt.

Claude schreibt ein parametrisches OpenSCAD-Skript, der Pi rendert es mit `openscad -o`
zu STL, der Client schiebt das Ergebnis durch dieselbe `loadFile()`-Kette wie eine abgelegte
Datei — Parser, Vorschau, Volumen und Kalkulation bleiben unverändert.

- **Zwei Wege in dieselbe Route.** Mit `description` fragt der Server die KI und rendert.
  Mit `scad` rendert er nur — kein API-Aufruf, kostet nichts. Das ist der Normalfall beim
  Nachjustieren: eine Zahl im Skript ändern und neu rendern, statt neu zu beschreiben.
  Deshalb verlangt der Prompt benannte Variablen mit Einheit ganz oben.
- **Sanitizer, nicht wegzukürzen.** `include`, `use`, `import`, `surface` und alles in
  spitzen Klammern werden abgelehnt, bevor OpenSCAD startet — sonst könnte ein generiertes
  Skript Dateien vom Pi lesen. Sechs Tests decken das ab.
- **Zeitlimit 20 s**, eigenes `mkdtemp`-Verzeichnis, das danach restlos verschwindet.
  Gemessen: eine Minkowski-Summe läuft zuverlässig ins Limit, ohne verwaisten Prozess.
- **Grenzen des Verfahrens:** taugt für Geometrie mit Maßen (Hülsen, Winkel, Halter,
  Platten). Für Figuren und organische Formen ist OpenSCAD das falsche Werkzeug — dafür
  bräuchte es einen Text-zu-3D-Dienst, bewusst nicht gebaut.
- Fehlende Maße erfindet das Modell und markiert sie im Skript mit
  `// angenommen, bitte prüfen`.
- OpenSCAD 2021.01 aus Debian, rendert headless ohne X-Server (geprüft). Zieht allerdings
  den Qt-Stack mit, 84 Pakete.

### Reduzierte Palette auf der öffentlichen Seite

`index.html` zeigt seit dem 04.09.2026 nur noch **PLA Basic** und **PETG Basic**, je in Weiß,
Grau und Schwarz — sechs Farbfelder statt rund 90. Alles, was ohne Rückfrage lieferbar ist.

Sonderwünsche laufen über die Notizen: unter der Farbauswahl steht ein Hinweis, dass Jan sich
meldet und klärt, was möglich ist. Bewusst kein zusätzliches Formularfeld — das Notizfeld gibt
es längst und geht mit der Mail raus.

**`backend.html` behält die volle Palette** (7 Linien, ~90 Farben). Jan muss mit dem
kalkulieren, was er tatsächlich einkauft; die öffentliche Liste ist eine Teilmenge davon, ein
Auftrag aus dem Frontend löst im Backend also immer sauber auf. Ein E2E-Test hält beides fest.

Nebenwirkung: Die Palette geht bei `/api/model` mit dem Request raus —
die KI schlägt damit automatisch nur noch aus diesen sechs Farben vor.

### Modell erzeugen (öffentlich) — `POST /api/model`

**Das Foto ist optional.** Ohne Bild wird allein aus der Beschreibung erzeugt; die Moderation
beurteilt dann nur den Text, die Bildkriterien entfallen. Mit Bild gilt zusätzlich alles
Folgende.

Der Kunde wählt ein Foto (Mediathek **oder** Kamera) und beschreibt, was daraus werden soll.
Der Server prüft erst das Bild, dann erzeugt er das Modell. In `index.html`.

- **Kein `capture`-Attribut** am `<input type="file" accept="image/*">`. `capture="environment"`
  würde auf dem Handy direkt die Kamera öffnen und die Mediathek-Auswahl **entfernen** — genau
  das Gegenteil des Gewünschten. Ohne das Attribut zeigt iOS/Android beide Optionen.
- **Das Bild wird nirgends gespeichert.** Es lebt nur in der einen Anfrage; weder Platte noch
  Backup. Steht so auch in der Datenschutzerklärung (`impressum.html`).
- **Verkleinern im Browser** auf 1568 px längste Kante, JPEG 0.85, per `FileReader` + Canvas.
  Spart Upload, Token und Wartezeit.
- **Moderation ist ein eigener API-Aufruf vor der Erzeugung**, nicht eine Nebenbedingung im
  Generierungs-Prompt. Sie **schlägt fail-closed zu**: scheitert die Prüfung selbst, wird
  abgelehnt. Ein Gatter, das bei eigenem Fehler durchwinkt, ist keines.
- **Regel: keine erkennbare Person im Bild** — eine Regel statt drei Grenzfällen (+18, Kinder,
  DSGVO-Biometrie). Statuen, Puppen und Zeichnungen sind ausdrücklich keine Personen.
  Kategorien: `person`, `sexuell`, `gewalt`, `hass`, `beschreibung`, `sonstiges`.
  Ablehnungen landen mit Kategorie im Journal, ohne den Inhalt zu protokollieren.
- **Limit: 5 Modelle je IP und Stunde**, 100 am Tag global. Ohne Login gibt es keinen „User" —
  das ist eine IP-Grenze und entsprechend umgehbar.
- **Höchstens 2 gleichzeitige OpenSCAD-Läufe** (`MAX_PARALLEL_SCAD`). Das Rate-Limit greift pro
  IP, viele IPs gleichzeitig würden den Pi sonst trotzdem plattmachen.
- **Bildprüfung serverseitig:** erlaubte Typen JPEG/PNG/GIF/WebP, entpackt ≤ 5 MB, und die
  Magic Bytes müssen zum angegebenen `media_type` passen.
- **Der Ablehnungstext kommt aus dem Code, nicht vom Modell** (`ablehnText`). Haiku formuliert
  sonst „lade ein anderes Foto hoch", auch wenn gar keines dabei war — die Kategorie liefert es
  zuverlässig, die Formulierung nicht. Zwei Prompt-Versuche haben das nicht behoben, eine
  Zuordnung im Code schon.
- nginx braucht für die Route `client_max_body_size 12m` — sonst antwortet es mit 413, bevor
  der Dienst die Anfrage überhaupt sieht.

**Grenze, die man dem Kunden nicht ansieht:** Ein Foto liefert *keine* Geometrie. OpenSCAD baut
aus Quadern und Zylindern; das Bild hilft dem Modell nur zu verstehen, welche Form gemeint ist.
Bei Winkeln, Halterungen und Platten funktioniert das, bei Figuren und Tieren nicht.

**Nebenbefund:** OpenSCAD exportiert headless nach STL, aber **PNG-Vorschauen brauchen OpenGL**
und scheitern auf dem Pi mit „Unable to open a connection to the X server".

### Impressumsangaben liegen nicht im Repo

`impressum.html` enthält im Repo nur **Platzhalter** für die Angaben nach § 5 TMG und den
Verantwortlichen nach § 18 Abs. 2 MStV. Die echten Werte stehen in
`~/.config/druckauftrag/impressum.html.frag` (`0600`, außerhalb des Repos) und werden von
`deploy/setup-ki-vorschlag.sh` beim Ausliefern eingesetzt. Fehlt das Fragment, **bricht der
Deploy ab** — eine Seite ohne Impressum darf nicht live gehen.

> **Die Historie ist damit nicht sauber.** Name und Anschrift stehen weiterhin in älteren
> Commits des öffentlichen Repos. Wer sie entfernen will, muss die Historie umschreiben
> (`git filter-repo`) und force-pushen; Klone und Caches Dritter erreicht das ohnehin nicht.

Nebenbefund vom 04.09.2026: Die **live ausgelieferte `impressum.html` war veraltet** (2066
Bytes gegen über 6000 im Repo) — die Datenschutzerklärung vom Juli war nie im öffentlichen
Webroot gelandet, weil nur `setup-backend-lokal.sh` sie kopierte. Das KI-Deploy-Skript
liefert sie jetzt mit aus.

### Mobile Reihenfolge und Bedienung

- Unter 940 px löst `.wrap > div{display:contents}` die beiden Spalten-Container auf, damit
  die Karten Geschwister werden und sich per `order` sortieren lassen — kein DOM-Umbau, die
  Desktop-Ansicht bleibt unberührt. Reihenfolge: Modelldatei, Modell erzeugen, Material,
  Druckeinstellungen, Kalkulation, Beschreib dein Vorhaben, Notizen, Kontakt.
- Der **Senden-Knopf sitzt jetzt in der Kontakt-Karte**, nicht mehr in der Kopfzeile: dort
  tippt der Kunde seine Adresse ein und findet den Knopf direkt darunter.
- **STL-Download:** Nach dem Erzeugen erscheint „STL herunterladen" (Blob plus `<a download>`,
  Objekt-URL wird nach dem Klick freigegeben). E2E-Test prüft den Dateinamen.

### Guthaben-Monitoring — `GET/POST /api/credit`

Anthropic liefert **kein Restguthaben per API** (nur Verbrauch/Kosten über die Admin-API).
Deshalb zählt der Server lokal mit: jeder erfolgreiche Anthropic-Aufruf bucht seine Kosten
(aus den `usage`-Token, Preis je Modellfamilie in USD, per `ANTHROPIC_EUR_RATE` in EUR) auf
`/var/backups/druckauftrag/credit.json` — `{start_eur, spent_eur}`.

- `GET /credit` → `{ok, rest_eur, start_eur, spent_eur, schwelle_eur}`. **HTTP 200** solange
  `rest >= Schwelle` (Default 1 €, per `CREDIT_WARN_EUR`), sonst **HTTP 402**.
- `POST /credit {"start_eur": N}` setzt das Startguthaben und nullt `spent` — **nach jedem
  Aufladen aufrufen**, sonst zählt es vom alten Startwert weiter.
- Unbekannte Modelle werden mit dem teuersten Preis gebucht (nie unterschätzen); Cache-Token
  zählen als Eingabe. Die Zahl ist eine **Schätzung** (Cache-Rabatte ignoriert, leicht
  konservativ), kein Kontostand auf den Cent.

**Kuma:** Der Container läuft mit `network_mode: host`, erreicht den Dienst also direkt unter
`http://127.0.0.1:8181/credit`. HTTP-Monitor mit Header `X-Backup-Secret: <Wert aus
index.html>`, akzeptierte Codes `200-299` → bei 402 meldet Kuma „down" und schickt die
Pushover-Default-Benachrichtigung. `/credit` ist **nicht** über nginx öffentlich (kein
`drucken.luetje.me/api/credit`) — nur lokal für Kuma.

### Weitere Kleinigkeiten (05.09.2026)
- **Rüsten & Nacharbeit** von 1,50 auf **0,50 €** (`pSetup`) — an drei Stellen: Defaults in
  `index.html`/`backend.html` und die Live-`calcbase.json` auf dem Pi, aus der die öffentliche
  Seite den Wert lädt.
- **Hilfe-Knopf** im Hero: `mailto:jan@luetje.me` mit Betreff. Button-Styling auf `a.btn`
  erweitert. Kein Backend nötig.

### Realistischere Vorschau + drei Varianten (05.09.2026)
- **Renderer** (`paintMesh`) hat jetzt echtes gerichtetes Licht (Lambert), ein
  Kunststoff-Glanzlicht (Blinn-Phong) und einen weichen Bodenschatten — statt der früheren
  flächenbasierten Pseudo-Schattierung. Zweiseitig (Normale immer zur Kamera), damit auch
  Meshes mit inkonsistenter Wicklung keine Löcher zeigen.
- `draw()`, `viewFromTris()`, `thumbFromBytes()` aus dem alten `draw()`/`buildView()`
  herausgezogen, damit Live-Vorschau und Thumbnails denselben Renderer nutzen.
- **Falle dabei:** beim Extrahieren hieß der Mesh-Parameter `v` wie der innere
  Schleifenzähler `for(let v…)` — die Kollision ließ `v[o]` zur Zahl werden, nichts wurde
  gezeichnet (Haupt-Viewer wie Thumbnails). Zähler auf `t` umbenannt.
- **Thumbnails** rendern in neutralem Grau auf einem Studio-Verlauf — Form zeigen, nicht
  Farbe (die wählt der Kunde separat); ein weißes Modell auf hellem Grund wäre sonst unsichtbar.

- **Backend nachgezogen:** `backend.html` hat denselben neuen Renderer bekommen (nur die
  realistische Vorschau, keine Varianten — die sind kundenseitig).
- **Regler-Schiene war unsichtbar:** das eigene Range-Styling stylte nur `::-webkit-`-Track
  (zu hell, kein Füllstand) und hatte keine `::-moz-`-Regeln. Jetzt gefüllter Teil bis zum
  Wert (Akzentfarbe per `--pct`, in `sliderFill()` gesetzt) + `::-moz-range-*`. In beiden Seiten.
- **Drei Varianten je Anfrage:** `POST /api/model` liefert jetzt ein `variants`-Array
  (`[{name, scad, reason, stl}]`) aus **einem** Anthropic-Aufruf (Schema: Array von 3), dann
  werden die Skripte **sequenziell** gerendert (hält die Parallelbremse ein; fehlerhafte
  Varianten werden übersprungen, mind. eine muss klappen). Der Client zeigt drei anklickbare
  Kacheln mit Thumbnail + Begründung; die erste wird automatisch geladen, ein Klick lädt eine
  andere in Vorschau + Kalkulation. Laufzeit real ~25–30 s (ein Modellaufruf + drei Renders).

### Mehrere Dateien pro Anfrage + Schutz vor doppelten Aufträgen (12.12.2026)

Kunden-Feedback: mehrere Dateien in einen Auftrag; außerdem kamen Aufträge doppelt an.

- **Mehrere Dateien (nur `index.html`):** Upload/Drop nimmt mehrere STL/3MF an und hängt an
  (`loadFiles` → `loadFile(f, true)`), `loadFile(f)` ohne zweites Argument ersetzt weiter
  (Varianten, Tests). Chip-Liste unter der Vorschau: Klick zeigt die Datei, × entfernt sie,
  „+ Weitere Datei". Kalkulation summiert alle Teile; **Stückzahl gilt je Datei** (Preis pro
  „Satz"). **Rüsten einmal pro Auftrag** (seit 13.12. auch nicht mehr je Stück — vorher war
  es in `net1` und wurde mit der Stückzahl multipliziert; index und backend gleich). Bauraum-/Wasserdicht-Warnungen je Datei.
  Grenzen: 10 Dateien, zusammen 24 MB STL (base64 ~32 MB < 35 MB nginx/Server, < 40 MB Resend).
  Mail: je Datei ein STL-Anhang (doppelte Namen → `teil-2.stl`), im Text eine Zeile je Datei;
  Stand hat `meshFiles` statt `meshFile`. Gespeicherter Stand: eine Datei weiter `mesh`
  (Backend-kompatibel), mehrere als `meshes` — **das Backend liest `meshes` nicht**, ist aber
  egal, weil der Mail-Stand ohnehin keine Geometrie enthält.
- **Doppelte Aufträge:** Ursache war nicht der Doppelklick während des Sendens (Knopf war da
  schon gesperrt), sondern erneutes Klicken nach dem nur 1,4 s sichtbaren „Gesendet ✓".
  Jetzt: Knopf bleibt nach Erfolg gesperrt + dauerhafte Bestätigung (`#mailOk`), bis sich an
  der Anfrage etwas ändert (`input`/`change`/`render()` → `unlockMail()`). Zusätzlich der
  Server (`orderFingerprint`/`isDuplicateOrder`): SHA-256 über Betreff, Text, Kunden-Mail und
  Modell-Anhänge (ohne Stand-JSON, der hat einen Zeitstempel); gleiche Anfrage innerhalb 24 h
  → `{ok:true, duplicate:true}` ohne Mail. Nur im Speicher — ein Dienst-Neustart vergisst die Liste.

- **„Farbe egal" (13.12.2026, nur `index.html`):** gestrichelter „?"-Kreis am Ende jeder
  Materiallinie. Setzt `color = {...erste Farbe der Linie, n:"Farbe egal", c:"#9AA0A6", any:true}`
  — Material und Preis bleiben fest, Vorschau grau. Mail/PDF: „Farbe: egal (nach Verfügbarkeit)".

## Offene Punkte

1. **Kein Live-Abgleich mit den Plattformen.** Der CSV-Import ersetzt das Abtippen, aber ein
   automatischer Statusabgleich (bezahlt, versendet) bräuchte weiterhin eBay/Etsy-API und Server.
2. **Kein STEP.** 3MF ist jetzt drin und deckt mit STL alle FDM-Slicer ab; STEP käme nur mit
   CAD-Kernel.
3. **Drucker-Profile.** Wer mehrere Drucker hat, stellt Bauraum/Leistung/€-pro-h bisher von Hand
   um — benannte Profile wären der nächste sinnvolle Ausbau.
4. **Kalkulationsbasis ist ein einziger geteilter Wert, nicht pro Drucker/Profil.** Hängt mit
   Punkt 3 zusammen — sobald es benannte Drucker-Profile gibt, müsste `/api/calcbase` das
   gewählte Profil mit übertragen, nicht nur einen einzelnen Wertesatz.
5. **`/api/calcbase` prüft nur `X-Backup-Secret`, kein Rate-Limit.** Wer den (nicht-geheimen)
   Header kennt, könnte die öffentlich erreichbare `POST`-Route theoretisch fluten oder mit
   Unsinnswerten überschreiben — niedriges Risiko (nur Kalkulationsbasis, kein Zugriff auf
   Aufträge/Kundendaten), aber kein Schutz dagegen eingebaut.
6. **Personen-Erkennung ist mit echten Fotos ungeprüft.** Der Moderations-Gate wurde live
   getestet: harmloses Bild → Modell, anstößige Beschreibung → Ablehnung mit Kategorie. Ob ein
   echtes Foto mit einer Person zuverlässig abgelehnt wird, hat noch niemand ausprobiert — das
   geht nur mit einem echten Bild.
7. **Datenschutzerklärung sollte vor echtem Live-Betrieb mit relevanten Bestellzahlen von
   jemand Fachkundigem gegengelesen werden** — insbesondere ob mit Resend ein
   Auftragsverarbeitungsvertrag (AVV) besteht bzw. abgeschlossen werden sollte. Die Formulierung
   in `impressum.html` ist ein guter-Glaube-Standardtext auf Basis der tatsächlichen
   Datenflüsse im Code, keine Rechtsberatung.
