# ultimorefugio.github.io

Webseite zur App „What Next“ (GitHub Pages).

- `index.html`: Startseite (App-Kurzvorstellung, Links zu Datenschutz, Kontolöschung, Kontakt). Wird als Webseite im Play-Store-Eintrag angegeben.
- `.well-known/assetlinks.json`: Android App Links für Einladungslinks (Release- und Debug-App). Der Fingerabdruck des Play-App-Signaturschlüssels kommt vor dem Store-Launch dazu.
- `join.html` (= /join): Ersatzseite für Einladungslinks, falls sich die App nicht öffnet. Der Gruppenschlüssel steht nur im #-Teil und erreicht den Server nie.
- `.nojekyll`: sorgt dafür, dass GitHub Pages den Ordner `.well-known` ausliefert.
- `konto-loeschen.html`: Kontolöschung ohne App (Play-Pflicht), Google-Anmeldung per Firebase JS, ruft die Cloud Function `deleteAccount`.
- `datenschutz.html`: Datenschutzerklärung (Quelle: Entwurf in den Projektdateien, launch/datenschutz-entwurf.md).
