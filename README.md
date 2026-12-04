# Bahnkultur Historic RhB

Portal zur historischen Bahnkultur: öffentliche Veranstaltungen (Fahrten und Anlässe) historischer Eisenbahnen und Vereine in Graubünden und der ganzen Schweiz mit Direktlinks zur Buchung, News der Stiftung Bahnkultur RhB und der Mitglieder von Historic RhB, Karte der Strecken. (Repository-Name: nostalgiefahrplan)

Pilotbetrieb unter https://fahrplan.belimmo.ch (für Suchmaschinen gesperrt). Geplanter definitiver Betrieb unter www.bahnkultur-rhb.ch.

## Aufbau

- `index.html`: die Webseite (Liste, Kalender, Veranstalter-Verzeichnis)
- `data/fahrten.json`: alle Daten. Nur diese Datei wird bei Aktualisierungen geändert.
- `impressum.html`: Impressum und Datenschutz
- `robots.txt`: sperrt die Pilotseite für Suchmaschinen
- `CNAME`: Domain für GitHub Pages
- `vendor/leaflet`: Kartenbibliothek Leaflet 1.9.4 (BSD-Lizenz), lokal eingebunden
- Karte: swisstopo Landeskarte grau, Ersatz OpenStreetMap

## Datenformat `data/fahrten.json`

- `stand`: Datum der letzten Prüfung (JJJJ-MM-TT)
- `veranstalter`: Kürzel → `n` Name, `k` Kanton(e), `w` Website, `p` übliches Angebot, `hr` true = gehört zu Historic RhB (rot hervorgehoben), `geo` Liste von [Breite, Länge] der wichtigsten Stationen für die schematische Karte
- `fahrten`: Liste der Veranstaltungen (Fahrten und andere Anlässe; auf der Webseite unter «Veranstaltungen»)
  - `art` optional: `anlass` für Veranstaltungen ohne Fahrt (z. B. Tag der offenen Tür, Ausstellung, Vortrag, Museumstag, öffentlicher Werkstattbesuch, Fest); fehlt das Feld, ist es eine Fahrt. Bei `anlass` steht in `r` der Ort, `tr` entfällt.
  - `id` feste Kennung für die Detailseite (#fahrt-id); einmal vergeben nie ändern, da Links geteilt werden
  - `o` Kürzel des Veranstalters, `t` Titel, `r` Strecke
  - `d` Liste von Daten oder `rg` [von, bis] mit `wd` (Wochentage) für Saisonbetrieb
  - `h` Abfahrtszeit, `tr` Dampf / Elektro / Diesel, `th` Themen (Advent, Kulinarik, Familie, Zahnrad, Bergstrecke)
  - `x` Beschreibung (eigene Worte, keine kopierten Texte), `pr` Preis
  - `b` Link zur Buchung oder Info
  - `s` Quelle: `v` Veranstalter, `d` Drittquelle (Tourismusportal)
  - `st` Status: `voll` ausgebucht, `zug` Billette im Zug, `anm` Anmeldung nötig

## Datenformat `data/news.json`

- `stand`: Datum der letzten Prüfung
- `quellen`: Kürzel → `n` Name, `w` Website bzw. News-Seite. `stiftung` = Stiftung Bahnkultur RhB (wird hervorgehoben)
- `news`: Liste von Meldungen
  - `q` Liste der Absender-Kürzel, `t` Titel, `x` Zusammenfassung in eigenen Worten (höchstens zwei Sätze), `u` Link zur Meldung, `a` Datum der Aufnahme in die Liste (JJJJ-MM-TT; bei jeder neuen Meldung setzen)
  - `d` Datum (JJJJ-MM-TT, optional), `dl` abweichende Datumsanzeige (optional)
  - `s` Quelle: `v` Absender selbst, `d` Drittquelle

Eigene News der Stiftung: Eintrag mit `"q":["stiftung"]` ergänzen; er erscheint hervorgehoben im News-Bereich und auf der Startseite.

## Mehrsprachigkeit

- Oberfläche: `js/i18n.js` mit Deutsch, Französisch, Italienisch und Englisch.
- Inhalte: Fahrten, Veranstalter und News haben ein Feld `i18n` mit Übersetzungen je Sprache (`fr`, `it`, `en`) für `t`, `x`, `r`, `pr` (Fahrten), `p` (Veranstalter) bzw. `t`, `x` (News). Fehlt eine Übersetzung, erscheint der deutsche Text.
- Die gewählte Sprache wird im Browser gespeichert; beim ersten Besuch gilt die Browsersprache.

## Aktualisierung

Täglich prüft eine geplante Aufgabe die Websites der Veranstalter, passt `data/fahrten.json` an und eröffnet einen Pull Request. Nach Durchsicht und Merge ist die Änderung innert Minuten online.

Regeln für Aktualisierungen (Veranstaltungen und News):
1. Öffentliche Fahrten und öffentliche Anlässe der Veranstalter aufnehmen, besonders der Mitglieder von Historic RhB. Nur Veranstaltungen aufnehmen, deren Datum aus einer Quelle stammt; nichts aus Regelmässigkeiten hochrechnen.
2. Angaben der Veranstalter-Website gehen vor Tourismusportalen. Widersprüche im Pull Request nennen.
3. Beschreibungen in eigenen Worten, höchstens zwei Sätze.
4. Vergangene Fahrten werden nie gelöscht. Sie bleiben in der Datei und sind über den Kalender jederzeit abrufbar (Archiv); die Fahrtenliste zeigt nur kommende Fahrten.
5. `stand` auf das Prüfdatum setzen.
6. News: keine Texte oder Bilder übernehmen, nur eigene Zusammenfassung mit Link. Meldungen 12 Monate nach ihrer Aufnahme (`a`) entfernen; die Webseite blendet sie ab dann ohnehin aus. Bei Meldungen ohne Datum kein Datum erfinden.
8. Neue oder geänderte Einträge erhalten Übersetzungen in `i18n` (fr, it, en).
7. News der Stiftung (`stiftung`) nie automatisch erfassen oder ändern; sie kommen nur vom Stiftungsrat.

## Umzug auf bahnkultur-rhb.ch

1. `CNAME` auf `www.bahnkultur-rhb.ch` ändern und DNS beim Registrar setzen.
2. `robots.txt` und die `noindex`-Zeilen entfernen.
3. Impressum auf die Stiftung umstellen.
4. Auf belimmo.ch eine dauerhafte Weiterleitung (301) einrichten.


## Fahrzeuge und Organisationen

- `data/fahrzeuge.json`: ein Eintrag pro Fahrzeug: `id` (URL `#fz-<id>`), `nr` (offizielle Bezeichnung), `n` (Name, optional), `kat` (Bauart fürs Schema: dampf, stange, kroko, dg, dg6, tw, schnee, wagen, salon, gep), `bj`, `b` (betreuende Organisation, Schlüssel aus organisationen.json), `mit` (weitere Beteiligte), `st` (betr, ausst, rest), `col` (Farbe des Schemas, leer = neutral), `m` (Suchbegriffe, um Fahrten zuzuordnen), `p` + `i18n`.
- Die Schemabilder werden aus `kat` und der Achsformel in `nr` (z. B. 4/5) gezeichnet.
- `data/organisationen.json`: `k` (URL `#org-<k>`), `typ` (stiftung, dach, mitglied, rhb), `rf`, `g`, `s`, `w`, `lg` (Pfad zum Logo, z. B. `img/logos/club1889.png`; leer = Kürzel `ab` im Kreis), `nq` (Absender-Schlüssel in news.json), `op` (Veranstalter-Schlüssel in fahrten.json), `p`, `kz` (Kurztext, optional) + `i18n`.
- Logos der Mitglieder: Datei in `img/logos/` ablegen und `lg` setzen.
- Fahrzeugbilder: `img/fz/<id>-600.jpg` und `-1200.jpg`, im Eintrag `img: "img/fz/<id>"` und `imgc` (Urheber, erscheint als «Zeichnung: © …»). Ohne `img` wird das Schema gezeichnet. U. Finke hat der Verwendung seiner Zeichnungen auf dieser Webseite zugestimmt (Vermerk «© U. Finke» beibehalten).
- Weitere Felder: `b` = Eigentümer (Schlüssel aus organisationen.json), `auf` = Liste der Organisationen, die das Fahrzeug aufgearbeitet haben (Anzeige mit dem Zusatz «mit der Hauptwerkstätte der RhB»), `trs` = Link zur ausführlichen Beschreibung auf the-rolling-stocks.com (wird eingebettet geöffnet), `zu` = Zugehörigkeit (hrhb / bma), `st` = Zustand (betr, regel, abg, ausst, nb), `stx` = Standort zum Zustand, `bem` = Vermerk statt Name, `rel` = verknüpfte Fahrzeuge, `gr` = Rubrik(en).

- Beschreibungen (`p`): höchstens 1000 Anschläge pro Sprache (inkl. Leerzeichen).
- Bildnachweis `imgc`: wird als «Zeichnung: © …» und auf der Karte als «© …» angezeigt. Abweichender Bildnachweis als ganzer Text in `imgcap`, z. B. Ge 4/4 II 626: «Foto Gaudenz Domenig, Skizze Claude».

## Mitgliederbereich

- Der Inhalt liegt nur verschlüsselt im Repository: `data/mitglieder.enc.json` (AES-256-GCM, Schlüssel per PBKDF2-SHA256 mit 310 000 Iterationen). Entschlüsselt wird im Browser mit dem Passwort; ohne Passwort ist der Inhalt nicht lesbar.
- Klartext (JSON mit `intro` und `fahrten`) liegt ausserhalb des Repositorys. Nach jeder Änderung neu verschlüsseln: `python3 tools/encrypt_members.py <klartext.json> <passwort>`.
- Passwort wechseln = mit neuem Passwort neu verschlüsseln. Das alte Passwort funktioniert danach nicht mehr.
- Grenzen: ein gemeinsames Passwort für alle; keine persönlichen Konten, keine Sperre nach Fehlversuchen. Wer das Passwort weitergibt, gibt den Zugang weiter. Für persönliche Logins braucht es später einen Server oder einen Dienst (z. B. das Login des RhB-Shops).
- Die wöchentliche Aktualisierung kennt das Passwort nicht und ändert den Mitgliederbereich nicht.
