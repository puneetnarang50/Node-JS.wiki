Steps To install Node Js At LocalBox:
1) Download Node.js from the link : https://nodejs.org/

Node Server is created with http module. Module is just a javascript library which has functions and functions are executed on the triggering of event.

For e.g: 
Create a Node.js file named "myfirst.js", and add the following code:
var http = require('http'); 
http.createServer(function (req, res) {
    res.writeHead(200, {'Content-Type': 'text/html'});
    res.end('Hello World!');
}).listen(8080); 

The code tells the computer to write "Hello World!" if anyone (e.g. a web browser) tries to access your computer on port 8080

Note*: Node.js files must be initiated in the "Command Line Interface" program of your computer. like:
Start your command line interface, write node myfirst.js and hit enter.

Command Line Interface:
Location Path Where file is saved>node myfirst.js

Now, your computer works as a server!



