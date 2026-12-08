# Truhenblick – Hinweise für Claude

Gefriertruhen-Verwaltung als PWA. Die Startseite zeigt die Truhe **von oben** (Hängekörbe, Ebenen, Fächer
als Kacheln), darin die Artikel als farbige Chips mit Ampel für die Haltbarkeit. Offline-first: Alle Daten
liegen im Browser (IndexedDB); ein optionaler eigener Server gleicht zwischen Geräten ab.

Die README ist die ausführliche Dokumentation für Menschen (Installation, HTTPS, Home Assistant, Stand der
Prüfungen). Diese Datei fasst zusammen, was man zum Weiterentwickeln wissen muss.

Stand: Version 0.5.1 (Dezember 2026).

## Sprache und Stil

- **Alles auf Deutsch:** Oberfläche, Kommentare, Bezeichner, Commit-Nachrichten, README, Antworten.
  Bezeichner ohne Umlaute (`haltbarBis`, `geaendertAm`, `ueberfaellig`), Texte mit Umlauten und
  deutschen Anführungszeichen („…“).
- Fachbegriffe im Code: `Bereich` (Korb/Ebene/Fach), `Artikel`, `Truhe`, `Sitzung`, `Erreichbarkeit`.
- Kommentare erklären das *Warum*, nicht das *Was*. Bestehenden Stil der Datei übernehmen.
- Keine unnötigen Abhängigkeiten. Neue Pakete nur mit gutem Grund.
- Barrierefreiheit zählt (Lighthouse Accessibility 100): Status nie nur über Farbe, Knöpfe mit Text oder
  `aria-label`, Mindest-Tippfläche 44 px.

## Technik

| Teil | Technik |
| --- | --- |
| App (`src/`) | Vite, React 19, TypeScript (strict, `erasableSyntaxOnly`, `noUncheckedIndexedAccess`), Tailwind 4, Dexie (IndexedDB), vite-plugin-pwa (Workbox) |
| Gemeinsam (`shared/`) | Typen, Prüfungen, Konfliktregel, Datum/Haltbarkeit, Konfiguration (Kategorien, Einheiten, Ampel), Übersicht für Home Assistant – von App **und** Server genutzt |
| Server (`server/`) | Node ≥ 22.18 (direkt `.ts` per Type Stripping, kein Build), Hono, better-sqlite3 |
| Webserver | Caddy (im Docker-Image und im Proxmox-Container) |
| Installation (`install/`) | Bash: Proxmox-LXC-Skript, Einrichtung im Container, Update-Skript |

Imports mit Dateiendung (`./foo.ts`). Hash-Routing (`#/liste`, `#/bereich/:id` …) in `src/hooks/useRoute.ts`.

## Befehle

```bash
npm install && npm run dev        # App auf http://localhost:5173, /api wird an :3000 weitergereicht
cd server && npm install && npm start   # Sync-Backend auf :3000

npm test                          # App-Tests (Vitest)
npm run typecheck                 # bzw. npx tsc --noEmit
cd server && npm test             # Server-Tests (node --test)
cd server && npx tsc --noEmit
npm run build                     # Produktions-Build nach dist/
npm run test:install              # Proxmox-Skript mit nachgebildeten Befehlen (Bash, dauert ~5 Min.)
```

Vor jedem Commit: Typprüfung (App und Server), beide Testsuiten und `npm run build` grün.

## Datenmodell und Abgleich

- Tabellen in IndexedDB: `bereiche`, `artikel`, `meta`. Lokales Feld `dirty: 0|1` = noch nicht übertragen.
- Löschen ist weich (`geloeschtAm`), damit Löschungen alle Geräte erreichen.
- Konflikte: Die spätere Änderung gewinnt (`geaendertAm`, ganzer Datensatz); bei Gleichstand gewinnt die
  Löschung (`shared/sync.ts`). Zeitstempel über `zeitstempelNach()` streng steigend.
- Server: SQLite mit Schemaversion (`PRAGMA user_version`, derzeit 4) und Migrationen in
  `server/src/speicher.ts`. Alte Datenbanken müssen immer weiter funktionieren – Migrationen nie ändern,
  nur neue anhängen, und mit einem Test absichern.

## Server und Sicherheit

- **Truhe = Zugangscode.** `POST /api/truhen` legt eine Truhe an und liefert ihren Code (Form
  `k7m2-9xqp-4hrt-w3vn-8dzj`); der Code ist der Bearer-Token. Auf dem Server liegen nur SHA-256-Prüfsummen.
- **Betreiber** = Geräte der zuerst angelegten Truhe: nur sie dürfen den Server aktualisieren, Adresse und
  Erreichbarkeit einstellen und das Passwort setzen.
- **Anmeldung (optional):** Passwort (scrypt) für den ganzen Server; Geräte bekommen eine Sitzung
  (Kopfzeile `X-Truhenblick-Sitzung`, 90 Tage gleitend). Ohne Sitzung antwortet der Server nur auf
  `/api/health`, `/api/anmelden`, `/api/uebersicht` (Lese-Schlüssel für Home Assistant) und
  `/api/zertifikat` (nur für Caddy). Notausgang: `node server/src/index.ts --anmeldung-aus`.
- **Sperren:** Fehlversuche je Adresse; hinter einem Reverse Proxy (Erreichbarkeit „proxy“) wird die
  Geräteadresse aus der X-Forwarded-For-Kette bestimmt (`server/src/adresse.ts`).
- **Caddy enthält keine Adresse.** Port 80 antwortet unter jedem Namen; Port 443 holt per On-Demand-TLS nur
  für die in der App eingestellte Adresse ein Zertifikat (Rückfrage an `/api/zertifikat`). Früher stand in
  der Anleitung, `:80` durch den Hostnamen zu ersetzen – das führte hinter Nginx Proxy Manager in eine
  Umleitungsschleife. Nicht wieder einführen.
- Über `http://` (außer localhost) gibt es keinen Service Worker → kein Offline-Betrieb, keine Installation.
  Die App weist darauf hin, statt zur Installation aufzufordern.

## Versionen, Updates, Installation

- Version steht in `package.json` **und** `server/package.json` (und in beiden `package-lock.json`):
  immer gemeinsam erhöhen.
- In-App-Update des Servers: Backend legt eine Anfragedatei an, eine systemd-.path-Unit startet
  `truhenblick-update` als root. `install/container-setup.sh` läuft bei jedem Update erneut und muss
  idempotent bleiben (vorhandene Einstellungen in `/etc/truhenblick/` erhalten).
- Änderungen an `install/` immer mit `bash -n` und `npm run test:install` prüfen; das Skript läuft auf
  echten Proxmox-Hosts und Debian 12 (Caddy 2.6.2!) – Caddy-Syntax muss mit 2.6 funktionieren.
- Docker: `Dockerfile` (App + Caddy), `server/Dockerfile` (Backend), `docker-compose.yml` (Profil `sync`),
  `docker-compose.https.yml` (Port 443).

## Arbeitsweise im Repo

- Auf `main` arbeiten, kleine thematische Commits, regelmäßig pushen; **kein Force-Push** (zwei Leute
  arbeiten daran – vor dem Arbeiten `git pull`).
- Commit-Nachrichten auf Deutsch: kurze Betreffzeile mit Version in Klammern bei Releases, darunter
  Stichpunkte mit dem *Warum*.
- Nach jedem Release den Abschnitt **„Stand der Prüfungen“** in der README ehrlich nachziehen: was wie
  geprüft wurde und was **nicht**.
- Neue Funktionen bekommen Tests (App: Vitest mit `fake-indexeddb`; Server: `node --test` gegen SQLite
  `:memory:`). Oberflächenänderungen möglichst im Browser gegen den Produktions-Build prüfen
  (`npm run build && npm run preview`, Port 4173).
- Keine Zugangsdaten, Codes, Passwörter oder private Adressen ins Repo.

## Fallstricke (Windows/Git Bash)

- Lange Hilfsskripte nicht per Heredoc im Bash-Tool anlegen – sie wurden abgeschnitten. Stattdessen mit dem
  Write-Tool eine Datei schreiben und ausführen. Für Ersetzungen `indexOf`/`slice` statt `String.replace`
  (das wertet `$'` im Ersatztext aus).
- Git Bash wandelt Pfade wie `/config` in Argumenten um (`docker exec … /config` → `C:/Program Files/Git/config`):
  `MSYS_NO_PATHCONV=1` setzen.
- `.gitattributes` erzwingt LF – Shell-Skripte dürfen kein CRLF enthalten.

## Wo was liegt

```
src/components/   Truhengrafik, Chips, Listenzeile, Suche, Filter, Navigation, Hinweise
src/pages/        Truhe, Liste, Bald verbrauchen, Einstellungen (+ Server, Home Assistant, Aktualisierung), Einrichtung, Anmeldung
src/db/           Dexie-Schema, Schreiboperationen, Backup
src/sync/         Sync-Client, automatischer Abgleich, Anmeldestatus
src/logic/        Vorschläge, Suche, Truhenstruktur, App-Version, Home-Assistant-Konfiguration
shared/           siehe oben; shared/config/ = fachliche Stellschrauben
server/src/       app.ts (alle Endpunkte), speicher.ts (SQLite), adresse.ts, passwort.ts, update.ts, konfig.ts
install/          proxmox-lxc.sh, container-setup.sh, truhenblick-update, truhenblick-anmeldung-aus, test/
docker/, deploy/  Caddyfile fürs Image, Beispiel für einen vorgeschalteten Proxy
```
