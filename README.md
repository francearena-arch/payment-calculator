# Payment Vergleichsrechner

Der Rechner vergleicht Nexi-Angebote untereinander oder mit einer Wettbewerbsofferte. Die Anwendung berechnet die Ergebnisse im Browser und speichert keine Eingaben. Beim Drucken kann der Nutzer über den Browser selbst eine PDF-Datei erstellen.

## Lokal starten

Mit Node.js 22 oder neuer `npm run build` ausführen und den Ordner `dist` über einen lokalen HTTP-Server bereitstellen. Der Build benötigt keine npm-Pakete.

## Berechnungsannahmen

Prozentuale Gebühren richten sich nach dem Umsatzmix. Fixgebühren je Zahlung verwenden die separat eingegebenen Transaktionszahlen oder ersatzweise den Umsatzmix. IC++ verwendet die eingegebenen Interchange- und Scheme-Fees. TWINT wird separat berücksichtigt. Der Rechner verteilt einmalige Kosten auf den gewählten Zeitraum. Das Monatsminimum wird in der Jahresrechnung für die Kartengebühren ohne TWINT verwendet. Rückerstattungen, Chargebacks, Steuern und kartenspezifische Minima sind nicht vollständig modelliert.

## Deployment auf Netlify

In Netlify das GitHub-Repository verbinden. `netlify.toml` legt Node.js 22, `npm run build` und `dist` als Veröffentlichungsordner fest. Der Build und die App benötigen keine Umgebungsvariablen, Datenbank oder Netlify Functions.

Bestehende Daten und Auth-Konten aus früheren Deployments verbleiben im bisherigen Dienst und unterliegen dessen Aufbewahrungsregeln.
