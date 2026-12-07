# Testpflanze 🌱

Gemeinsame Pflanze für ein Duo. Login mit Raumcode und Benutzername, kein Server nötig:
die Seite liegt auf GitHub Pages, die Daten in einer kostenlosen Firebase Realtime Database.

## 1. Firebase einrichten (ca. 5 Minuten)
1. Auf https://console.firebase.google.com ein Projekt anlegen (Google Analytics kann aus bleiben).
2. Links "Build" → "Realtime Database" → "Datenbank erstellen". Standort frei wählbar, Modus "Testmodus" oder "Gesperrt" ist egal.
3. Reiter "Regeln": den Inhalt von `database.rules.json` einfügen und "Veröffentlichen".
4. Oben im Reiter "Daten" steht die Adresse, z. B. `https://mein-projekt-default-rtdb.europe-west1.firebasedatabase.app`.
5. Diese Adresse in `config.js` bei `databaseURL` eintragen.

## 2. Auf GitHub Pages
1. `index.html`, `config.js`, `database.rules.json` und `README.md` ins Repository hochladen (ins Hauptverzeichnis).
2. Repository → Settings → Pages → Branch `main`, Ordner `/ (root)` → Save.
3. Nach ca. 1 Minute ist die Seite unter `https://<benutzername>.github.io/Testpflanze/` erreichbar.

## Benutzung
Beide öffnen die Seite und geben denselben Raumcode (z. B. `anna-ben`) und jeweils ihren eigenen Namen ein.
Die ersten zwei Namen in einem Raum belegen die Plätze, eine dritte Person wird abgewiesen.
Der Raumcode ist zugleich das "Passwort": wer ihn kennt, kann den Raum betreten (und die Datenbank ist technisch offen). Für eine private Pflanze reicht das.

## Kontakt-Mechanik und Auswertung
- Jede Person legt auf ihrem Gerät privat ein Kontakt-Ziel und optional eine Erinnerung fest (⚙️). Das wird nur im Browser gespeichert.
- Ein Kontakt findet ausserhalb der App statt. Danach giesst die Person die Pflanze und wählt die Kontaktart. Es kommt ein Blatt dazu, die andere Person sieht "Name hat an dich gedacht".
- Der Zustand der Pflanze (blühend, zufrieden, durstig, welk) richtet sich nach dem eigenen Ziel und dem letzten eigenen Kontakt.
- Die IOS-Skala (Aron et al., 1992) wird beim ersten Mal und danach alle 7 Tage abgefragt.
- Für die Auswertung liegen in der Firebase-Datenbank unter `rooms/<Raumcode>/`: `contacts/` (Kontakte mit Art und Zeit), `ios/` (Antworten 1–7 mit Zeit) und `last/` (letzter Kontakt). Slot `a` ist die zuerst angemeldete Person, `b` die zweite, die Namen stehen unter `users/`.
