# 2pointmedia.ch – eigene Webseite

Gleiches Setup wie bei fast-recruiting: GitHub-Repo → Cloudflare Worker.

## Was wo liegt
- Jeder Push auf `main` wird von Cloudflare automatisch neu veröffentlicht.
- `public/` – die Webseite (Startseite, Impressum, Datenschutz, 404-Seite, Schriften)
- `css/site.css`, `js/site.js` – gemeinsames Design und Script der Unterseiten (Formular, Rechner, Videos, Handy-Menü)
- `src/worker.js` – nimmt das Anfrage-Formular entgegen und schickt dir jede Anfrage per E-Mail
- `wrangler.jsonc` – Einstellungen für Cloudflare

## Online stellen (einmalig)
1. Repo auf GitHub (erledigt: `2pointmedia`). Wichtig: `wrangler.jsonc`, `public/` und `src/` müssen direkt im
   Hauptverzeichnis des Repos liegen – nicht in einem Unterordner und nicht als ZIP. Sonst findet Cloudflare nichts.
2. Cloudflare → Workers & Pages → Erstellen → «Mit GitHub verbinden» → Repo wählen → Bereitstellen.
3. Formular aktivieren: Konto bei resend.com anlegen, Domain 2pointmedia.ch dort bestätigen, API-Schlüssel kopieren.
   In Cloudflare beim Worker unter Einstellungen → Variablen und Geheimnisse:
   - `RESEND_API_KEY` (als Geheimnis) = dein Resend-Schlüssel
   - `LEAD_FROM` = `2Point Media Webseite <anfrage@2pointmedia.ch>`
   - optional `LEAD_WEBHOOK` = Adresse deines Lead-Backends (z. B. das von fast-recruiting)
   Solange das fehlt, öffnet das Formular beim Besucher eine vorbereitete E-Mail – es geht also keine Anfrage verloren.
4. Testen über die workers.dev-Adresse. Wenn alles passt: unter «Domains» 2pointmedia.ch und www.2pointmedia.ch verbinden
   und bei Onepage die Domain entfernen.

## Noch zu erledigen
- Bilder: Die Startseite holt keine Bilder mehr vom Onepage-Server. Standbilder, Kundenlogos und Personenfotos liegen
  in `public/img/` (hero, reel, logos, people). Nur noch das Vorschaubild für geteilte Links (og:image) und das Logo in den
  strukturierten Daten zeigen auf onecdn.io – vor dem Kündigen von Onepage ersetzen.
- Fehlt noch: Logo Re-Forest GmbH (weiss oder transparent, SVG oder PNG) für die Logoleiste.
- Logo: aktuell ein Text-Logo. Für das echte Logo die SVG-Datei in `public/img/` legen.
- Impressum: Sitz bleibt St. Jakob-Strasse 200, Basel (Handelsregister wird von Benjamin angepasst).
- Freigaben: Fenster Nauer ist jetzt mit Namen und Zahlen drin (Fallstudie auf /social-recruiting: 241 Bewerbungen auf 7 Stellen,
  gezählt aus dem Bewerbermanagement, Stand Nov. 2026). Die ältere anonyme Zahl «100 Bewerbungen / 80 qualifiziert, Fensterbauer
  Region Basel» steht noch auf Startseite und Referenzen – prüfen, ob sie noch stimmt, oder durch die neue ersetzen.
- Kundenstimmen-Videos Fenster Nauer und Tunc: fertigen Schnitt auf Vimeo/YouTube hochladen und den Link in `public/js/site.js`
  bei `VIDEOS.nauer` bzw. `VIDEOS.tunc` eintragen. Solange der Link leer ist, bleibt das Video unsichtbar.
- Google-Bewertungen: stehen im Einstieg der Startseite (5,0 bei 12 Bewertungen, Stand Dez. 2026). Bei neuen Bewertungen die Zahl in `index.html` anpassen.
- Preisrahmen («ab CHF …») und Vertragsbedingungen (Laufzeit, Videos gehören dem Kunden) wären starke Vertrauens-Elemente.
- Meta-Pixel: Das Formular meldet bereits ein «Lead»-Ereignis, sobald ein Pixel eingebaut ist (dann Datenschutz ergänzen).
- Die alte Adresse /kontaktanfrage wird automatisch auf das neue Formular weitergeleitet.
