# Mazaya Gießen – Website

Statische Website für das Restaurant Mazaya, Bahnhofstraße 92, Gießen.
Kein Build-Schritt, kein Framework: einfach die Dateien auf GitHub Pages veröffentlichen.

## Veröffentlichen (GitHub Pages)

1. Neues Repository anlegen (z.B. `mazaya`) und **alle Dateien aus diesem Ordner** hochladen, so wie sie sind (inkl. der Ordner `img/` und `fonts/`).
2. Repository → **Settings → Pages** → Source: *Deploy from a branch* → Branch `main`, Ordner `/ (root)` → **Save**.
3. Nach 1–2 Minuten ist die Seite erreichbar, mit Domain unter https://mazaya-giessen.de

### Domain mazaya-giessen.de

Die Datei `CNAME` enthält bereits `mazaya-giessen.de`.

Beim Domain-Anbieter diese DNS-Einträge setzen (alte A-/AAAA-Einträge für `@` vorher löschen):

| Typ | Name | Wert |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| AAAA | @ | 2606:50c0:8000::153 |
| AAAA | @ | 2606:50c0:8001::153 |
| AAAA | @ | 2606:50c0:8002::153 |
| AAAA | @ | 2606:50c0:8003::153 |
| CNAME | www | `<github-benutzername>.github.io` |

Dann in GitHub: Settings → Pages → Custom domain `mazaya-giessen.de` → Save. Sobald der Haken grün ist: **Enforce HTTPS** aktivieren.
Empfohlen: Domain vorher unter GitHub → Settings (Profil) → Pages → *Add a domain* verifizieren.

## Inhalte ändern

Alles in `index.html`, ganz unten im `<script>` unter **„Inhalte hier pflegen“**:

| Was | Wo |
|---|---|
| Telefon / WhatsApp | `WHATSAPP_NR`, `TELEFON_ANZEIGE`, `TELEFON_LINK` |
| Öffnungszeiten | `HOURS` und `OPEN` / `CLOSE` |
| Speisekarte & Preise | `MENU` |
| Festtags-Design | `FEST` (`auto`, `ramadan`, `eid-fitr`, `eid-adha`, `neujahr`, `aus`) |

Fotos liegen in `img/`. Neue Fotos mit **gleichem Dateinamen** hochladen, dann werden sie automatisch übernommen.

## Vor dem Livegang

- [ ] `impressum.html` + `datenschutz.html`: Angaben sind vorläufig (Inhaber; E-Mail mazayagiessen@gmail.com ist echt). W-IdNr. / USt-IdNr. ergänzen, sobald vorhanden
- [ ] Preise für Pizza Mexico und Pizza Tonno ergänzen
- [ ] Preis Falafel Bowl klären (Karte: 8,90 € und 8,50 €)

## Technik

- Schriften (Cormorant Garamond, Reem Kufi, DM Sans) liegen lokal in `fonts/` – keine Verbindung zu Google Fonts (DSGVO).
- Keine Cookies, kein Tracking.
- Intro-Animation läuft einmal pro Besuch; bei „Bewegung reduzieren“ im Betriebssystem wird sie übersprungen.

## Festtags-Design

Läuft automatisch nach dem islamischen Kalender (Umm al-Qura):
Ramadan (ganzer Monat, mit Iftar-Zeit für Gießen), Eid al-Fitr (1.–3. Schawwal), Eid al-Adha (10.–13. Dhu l-Hiddscha), islamisches Neujahr (1.–2. Muharram).
Vorschau jederzeit: `https://mazaya-giessen.de/?fest=ramadan` (auch `eid-fitr`, `eid-adha`, `neujahr`).
Weicht der Beginn in Deutschland wegen der Mondsichtung um einen Tag ab, kurz `FEST` fest einstellen.
