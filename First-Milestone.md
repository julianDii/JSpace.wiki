## Story/Aufbau

Wir bewegen uns in einer Galaxie eines alternativen Universums dessen Gesetze auf JavaScript beruhen. Das Raumschiff des Spielers stürzt auf einem unbekannten Planeten ab und wir sind gefordert einzelteile für die Reparatur im laufe des Spiels zu besorgen. Dabei interagieren wir mit unserem treuen Bordcomputer der uns mit Tipps und Tricks zur Seite steht.
Da wir ohne Sauerstoff nicht herumwandern können, wird dieser Faktor eine bedeutendere Rolle in unserem Spiel spielen.
Durch Kniffe und Rätsel werden wir dem Spieler die grundlegende Semantik und die Syntax der Programmiersprache JavaScript näherbringen.

## Projektziel bis zum 17.05.2017
- Drei funktionierende Aufgaben mit Storyverknüpfung
   + Aufgabe 1:
Der User wird aufgefordert seinen Namen einzugeben.
Wir prüfen ob dieser ein, für JS gültiger, Identifier ist.
   + Aufgabe 2:
In dieser Aufgabe soll einer Variablen ein Wert zugewiesen werden. Dabei wird von uns geprüft ob die nötigen Bestandteile wie Keywords, Operator, Identifier und Value richtig verwendet wurden.
   + Aufgabe 3:
Mit der Variablen aus der vorigen Aufgabe soll nun eine einfache Berechnung ausgeführt werden. Genauer soll der Wert verdoppelt werden. Die drei akzeptierten Antworten sind:
`oxygen = oxygen * 2;`
oder
`oxygen = 2 * oxygen;`
oder
`oxygen *= 2;`

- Einbindung von “Ace”
- Mögliche falsche Antworten konzipieren
- Fertiges Konzept
- Festlegung der Zielgruppe
- Testen der boolean Validierung
- Pseudovalidierung des Codes
- Aufgaben im Output anzeigen
- Codes aus Input entnehmen
- Antworten im Output Anzeigen
- Nach Clean Code programmieren
- Festlegung der Sprache
- Erstellung eines Zeitplans
	
## Probleme
- boolean Validierung teilweise ungenau
- Server-Kommunikations-Probleme
- Hoher Zeitaufwand für die Sichtung von libraries und tools

## Projektziel bis zum 30.05.2017
- Testevalutation (welche Probleme und Fehler treten am meisten auf?)
- Weitere Recherche über Lösungsansätze von bereits bekannten Tutorialseiten wie Codecademy
- Weitere Ideen für möglichen Feedback zu falschen Antworten des Users
- Einigung auf Features
- Bug-Beseitigung
- Evtl. UI-Anpassung
- Unit Tests
- Session Storage(Name, Spielstand)
- Weitere Aufgaben


## Deployment

1. Cors - Is necessary to communicate simultaneously with the FE and BE server. For further information, click this [link](https://de.wikipedia.org/wiki/Cross-Origin_Resource_Sharing).
Next you should install install the [CORS](https://chrome.google.com/webstore/detail/allow-control-allow-origi/nlfbmbojpeacfghkpbjhddihlkkiljbi) browser plug-in for chrome.

2. The FE Development server und BE server must be started separately. Open two consoles, one in the folder server the other in the folder JSpace.
In the server folder install esprima and express via npm (`npm install esprima`, `npm install express`).
Now you should be able to run the server from inside of the server folder. Just type `node server.js`.
In the console should be a message "JSpace server started on port 3000!".
In the second console install the ace editor via npm `npm i -S ng2-ace-editor` from inside the Jspace folder. Then you can start the development server with the command `ng serve`. There should be some green text in the console.

3. Now open chrome on http://localhost:4200/.