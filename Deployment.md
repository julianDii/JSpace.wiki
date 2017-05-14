## Deployment

1. Cors - Wird benötigt um den FE und den BE Server gleichzeitig über den Browser anzusprechen. Siehe dazu https://de.wikipedia.org/wiki/Cross-Origin_Resource_Sharing. Cors Browser Plug-in für chrome installieren.
[CORS link](https://chrome.google.com/webstore/detail/allow-control-allow-origi/nlfbmbojpeacfghkpbjhddihlkkiljbi)



1. The FE Development server und BE server must be started separately. Open two consoles one in the folder Server the other in the folder Jspace. In the Server, folder install esprima and express via npm (//npm install esprima //, // npm install express //).
Now you should be able to run the server from inside of the Server folder. Just type // node server.js //. In the console should be a message "JSpace server started on port 3000!".
In the second console install the ace editor via npm // npm i -S ng2-ace-editor // from inside the Jspace folder. Then you can start the development server with the command // ng serve //. There should be some green text in the console.

1. Now open chrome and open http://localhost:4200/.