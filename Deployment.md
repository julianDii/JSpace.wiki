## Deployment

1. Cors - Is necessary to communicate simultaneously with the FE and BE server. For further information, click this [link](https://de.wikipedia.org/wiki/Cross-Origin_Resource_Sharing).
Next you should install install the [CORS](https://chrome.google.com/webstore/detail/allow-control-allow-origi/nlfbmbojpeacfghkpbjhddihlkkiljbi) browser plug-in for chrome.

2. The FE Development server und BE server must be started separately. Open two consoles, one in the folder server the other in the folder JSpace.
In the server folder install esprima and express via npm (`npm install esprima`, `npm install express`).
Now you should be able to run the server from inside of the server folder. Just type `node server.js`.
In the console should be a message "JSpace server started on port 3000!".
In the second console install the ace editor via npm `npm i -S ng2-ace-editor` from inside the Jspace folder. Then you can start the development server with the command `ng serve`. There should be some green text in the console.

3. Now open chrome on http://localhost:4200/.