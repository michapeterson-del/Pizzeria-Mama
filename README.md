# Pizzeria Mama – Online-Bestellsystem

Eine schlanke Bestell-Website für die Pizzeria Mama, aufgebaut nach dem
gleichen Prinzip wie das Picknick-Grill-Bestellsystem: Kunden stellen sich
online ihr Essen zusammen und bestellen zur Abholung. Der Inhaber sieht neue
Bestellungen im Admin-Bereich, bestätigt sie und gibt eine Abholzeit vor –
der Kunde sieht diese dann live auf seiner Status-Seite ("Du kannst dein
Essen um 18:30 Uhr abholen").

## Funktionen

- **Speisekarte** (`/`) – alle Gerichte aus der aktuellen Karte, nach
  Kategorien sortiert, mit Warenkorb und Bestellformular (Name,
  Telefonnummer, Wunsch-Abholzeit, Anmerkung). Pizzen und andere Gerichte
  mit zwei Größen (z. B. klein/groß) lassen sich direkt beim Hinzufügen
  zum Warenkorb auswählen.
- **Bestellstatus** (`/status.html`) – Kunden geben Bestellnummer + Code ein
  und sehen live: *"wartet auf Bestätigung"* → *"bestätigt, Abholung um
  HH:MM Uhr"* → *"fertig, bitte abholen"* → *"abgeholt"*. Die Seite aktualisiert
  sich automatisch alle paar Sekunden, solange die Bestellung offen ist.
- **Admin-Bereich** (`/admin`) – passwortgeschützt. Zeigt alle offenen
  Bestellungen mit Artikeln, Größen, Namen und Telefonnummer. Der Inhaber
  trägt eine Abholzeit ein und bestätigt die Bestellung, meldet sie später
  als "fertig" oder "abgeholt", oder storniert sie.

Bezahlt wird bar oder mit EC-Karte bei Abholung vor Ort – es ist keine
Online-Zahlung eingebaut.

## Lokal starten

```bash
npm install
cp .env.example .env
# .env öffnen und ADMIN_PASSWORD + SESSION_SECRET setzen
npm start
```

Danach:
- Speisekarte: http://localhost:3000
- Admin-Bereich: http://localhost:3000/admin/login.html

## Vor dem Livegang unbedingt noch ausfüllen

Adresse und Telefonnummer stehen aktuell als Platzhalter in
[`public/index.html`](public/index.html), [`public/status.html`](public/status.html)
und [`public/admin/index.html`](public/admin/index.html) sowie in den
Fehlermeldungen in [`server.js`](server.js) (z. B. bei stornierten
Bestellungen) – bitte durch die echten Kontaktdaten ersetzen. Fotos (Header-
Bild, "Beliebt"-Karten) können in `public/img/` ergänzt werden, siehe die
Hinweise in `public/img/BILDER-HIER-EINFUEGEN.txt`.

## Die Speisekarte anpassen

Alle Gerichte und Preise stehen in [`data/menu.json`](data/menu.json), genau
wie beim Picknick-Grill-System. Da viele Pizzen und Salate zwei Größen
(klein/groß) haben, stehen diese als zwei eigenständige Einträge mit
jeweils festem Preis in der Karte (z. B. `"Margherita mit Gouda-Käse klein"`
und `"Margherita mit Gouda-Käse groß"`) – kein Kunde kann sich also bei der
Größe vertun, jede Zeile hat einen eindeutigen Namen und Preis.

Jeder Artikel besteht aus `"name"` und `"price"`. Optional:

- `"sauceOptions"`: Array mit Soßen zur Auswahl (wie beim Picknick-Grill,
  z. B. `["Keine Soße", "Ketchup", "Mayo"]`) – aktuell nutzt kein Gericht
  der Pizzeria-Karte das, kann aber jederzeit ergänzt werden.
- `"popular": true` – erscheint oben in "Beliebte Gerichte".
- `"img": "dateiname.webp"` – Foto für die Beliebt-Karte, Datei in
  `public/img/` ablegen.

Einfach Einträge ändern, hinzufügen oder löschen – die Website übernimmt
das automatisch. Preise werden serverseitig aus dieser Datei berechnet,
Kunden können also keine falschen Preise übermitteln.

## Bestellungen (Daten)

Bestellungen werden in `data/orders.json` gespeichert (wird beim ersten
Start automatisch angelegt, ist nicht Teil von Git). Für den Betrieb auf
einem Server reicht das für ein Pizzeria-Bestellaufkommen problemlos aus.

## Deployment (online stellen)

Läuft über Coolify auf einem eigenen Server (Hetzner), nicht mehr über
Render/Vercel/Supabase/Cloudflare – ältere Hinweise zu diesen Diensten
gelten nicht mehr.

- Coolify ist per GitHub App mit diesem Repo verbunden und baut automatisch
  neu, sobald auf den dort eingestellten Branch gepusht wird. Andere
  Branches gehen nicht live.
- Build über Railpack/Nixpacks (Node ≥ 20); `npm start` startet den Server
  auf `process.env.PORT` (Standard 3000) – das ist bereits so in
  `server.js` eingebaut.
- Umgebungsvariablen (`ADMIN_PASSWORD`, `SESSION_SECRET`, `DATA_DIR`)
  werden in Coolify gepflegt, nicht im Code oder per `.env`-Datei.
- Bestellungen liegen dauerhaft in einem Coolify-Volume unter `/var/data`
  (siehe `DATA_DIR` in [`.env.example`](.env.example) bzw. in
  [`data/store.js`](data/store.js)).
- Läuft hinter einem Reverse-Proxy (Traefik) mit HTTPS; die App selbst
  spricht nur HTTP nach innen.

Für lokale Entwicklung reicht weiterhin `npm install` + eigene `.env`
(siehe oben unter "Lokal starten").

## Mögliche Erweiterungen (nicht enthalten)

- SMS/WhatsApp-Benachrichtigung an den Kunden, sobald die Bestellung
  bestätigt ist (aktuell muss der Kunde die Status-Seite offen halten oder
  später erneut aufrufen).
- Online-Bezahlung.
- Mehrere Mitarbeiter-Logins im Admin-Bereich.
