# Schäferei Nesges – Updates der Bestell-App

Hier liegen die Setups der Bestell-App für den Windows-PC im Büro der Schäferei Nesges. Die App sucht alle sechs Stunden nach einer neuen Version und bietet sie im Büro an; installiert wird erst nach einem Klick auf „Jetzt installieren“.

## Ablauf

1. Jede Änderung, die nach grünen Tests in das Repository der App kommt, bekommt eine neue Version.
2. Der Workflow „Bauen“ baut daraus auf einem frischen Windows von GitHub das Setup und prüft es: stille Installation, Dienst, Anmeldung, Route über die Testkarte, Update über den Knopf im Büro, Rückkehr nach einem defekten Update, Ablehnung eines ausgetauschten Setups und Deinstallation. Nur wenn alles grün ist, landet das Setup in einem Entwurf.
3. Der Hersteller signiert das Manifest (`manifest.json`, Version, Adresse, Größe und SHA-256 des Setups) mit seinem Ed25519-Schlüssel außerhalb von GitHub und veröffentlicht erst dann.

Die App nimmt nur ein Manifest an, dessen Signatur zu einem der fest eingebauten Schlüssel passt, und nie eine ältere oder gleiche Version. Startet die neue Version nicht, kehrt der PC selbst zur vorigen zurück, mit der Datenbank von vor dem Update.

## Von Hand installieren

Das Setup des neuesten Release herunterladen und als Administrator ausführen. Vorher `.\schaeferei.cmd sicherung` im Programmordner `C:\Program Files\Schaeferei` ausführen.
