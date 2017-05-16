## Story/Aufbau

Wir bewegen uns in einer Galaxy welches aus JavaScript besteht. Die Rakete des Spielers stürzt auf einem unbekannten Planeten ab und wir sind gefordert einzelteile für die Reparatur im laufe des Spiels zu besorgen. Dabei interagieren wir mit unserem treuen Boardcomputer der uns mit Tipps und Tricks zur Seite steht.
Da wir ohne Sauerstoff nicht herumwandern können, wird dieser Faktor eine bedeutendere Rolle in unserem Spiel spielen.
Durch Kniffe und Rätsel werden wir dem Spieler die grundlegende Semantik und die Syntax der Programmiersprache JavaScript näherbringen.

## Projektziel bis zum 24.05.2017
- Drei funktionierende Aufgaben mit Storyverknüpfung
   + Aufgabe 1:
Teste ob das Eingegebene auch tatsächlich der Konvention aus der JSON-Datei entspricht. Es dürfen nur Strings eingegeben werden, da unser “Boardcomputer” nach einem Namen fragt.
   + Aufgabe 2:
In dieser Aufgabe soll einer Variablen, welches “oxygen” heißen muss, ein Wert, welches nicht größer als 100 sein darf, zugewiesen werden. Dazu überprüfen wir wieder anhand einer JSON-Datei ob alle Konventionen wie z.B. das Keyword “var” oder das Semikolon am Ende gesetzt wurden.
   + Aufgabe 3:
Wir möchten unser “oxygen”-Wert aus der vorherigen Aufgabe verdoppeln. Dazu prüfen wir wie vorher nach den geforderten Konventionen. Beispiel für ein mögliche Lösung wäre:
`oxygen = oxygen * 2;`
oder
`oxygen = 2 * oxygen;`

- Einbindung von “Ace”
- Mögliche falsche Antworten konzipieren
- Fertiges Konzept
- Festlegung der Zeilgruppe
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
- Serverkommunikationsprobleme
- hoher Zeitaufwand für die Sichtung von libraries und tools

## Projektziel bis zum 07.06.2017

## Deployment

1. Cors - Is necessary to communicate simultaneously with the FE and BE server. For further information, click this [link](https://de.wikipedia.org/wiki/Cross-Origin_Resource_Sharing).
Next you should install install the [CORS](https://chrome.google.com/webstore/detail/allow-control-allow-origi/nlfbmbojpeacfghkpbjhddihlkkiljbi) browser plug-in for chrome.

2. The FE Development server und BE server must be started separately. Open two consoles, one in the folder server the other in the folder JSpace.
In the server folder install esprima and express via npm (`npm install esprima`, `npm install express`).
Now you should be able to run the server from inside of the server folder. Just type `node server.js`.
In the console should be a message "JSpace server started on port 3000!".
In the second console install the ace editor via npm `npm i -S ng2-ace-editor` from inside the Jspace folder. Then you can start the development server with the command `ng serve`. There should be some green text in the console.

3. Now open chrome on http://localhost:4200/.