Node Server is created with http module. Module is just a javascript library which has functions and functions are executed on the triggering of event.

var http = require('http'); 
http.createServer(function (req, res) {
    res.writeHead(200, {'Content-Type': 'text/html'});
    res.end('Hello World!');
}).listen(8080); 

CreateServer function is executed when user request for a page.


