# GvB Apps – Seite pflegen

Dateien: `index.html`, Ordner `bilder/` (Logos) und Ordner `AppPath/` (die APK-Dateien).

## APK bereitstellen / aktualisieren
Lege diese Dateien in den Ordner `AppPath` (Schreibweise exakt, GitHub unterscheidet Groß/Klein):
- `NAS-Schubser.apk`
- `QRcreator.apk`
- `VideoSplitter.apk`

Größe und Datum der Datei zeigt die Seite automatisch an. Fehlt eine APK, steht am Knopf automatisch „Bald verfügbar“.
Eine neue Version einfach über die alte Datei hochladen (gleicher Name).

## Texte oder neue App ändern
In `index.html` ganz unten im Script-Bereich `const APPS = [ … ]`:
einen Block `{ … }` kopieren, Name, Text und Dateipfad ändern. Das Icon ist ein Bild im Ordner `bilder/`, z. B. `icon: "bilder/icon-nas.png"` (quadratisch, am besten PNG mit transparenten Ecken).

## Android-App von WhatsUp? einschalten
Im Script `const WHATSUP = { apk: "" };` ändern in `apk: "AppPath/WhatsUp.apk"`.
Der graue Knopf „bald verfügbar“ wird dann zum Download-Knopf.

## Vorstellungsvideo für WhatsUp? (YouTube)
Im Script `const WHATSUP = { apk: "", video: "" };` bei `video` den YouTube-Link eintragen, z. B.
`video: "https://youtu.be/abc123XYZ_-"` (oder nur die Video-ID `"abc123XYZ_-"`).
Sobald dort etwas steht, erscheint im Hauptbereich der Knopf „Vorstellungsvideo ansehen“. Leer = Knopf unsichtbar.
Das Video öffnet sich in einem neuen Tab bei YouTube; beim Aufruf der Seite wird nichts von YouTube geladen.

## Größenlimit
Per GitHub-Weboberfläche sind Dateien bis 25 MB möglich, per Skript/Git bis 100 MB.
Größere APKs besser über „Releases“ im Repository bereitstellen und dort verlinken.
