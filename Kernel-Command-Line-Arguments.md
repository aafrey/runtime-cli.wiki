There is currently no officially supported process for passing environment variables into a runtime instance. A work-a-round does exist that allows the passing of Kernel Command Line arguments instead.
 ```
 runtime run --append <your env args> initrd
 ```
 To access this variable in your code, use the following:
 ```
 const wholeString = __SYSCALL.getCommandLine();
 const arrayOfArguments = wholestring.split(' ');
 var argument = arrayOfArguments[i]; // where i is the index of your argument in the array
 ```
Here is a simple example of passing in a port number using the runtimejs/example-web-server.
The command...
```
runtime run --append 9000 initrd
```

...and the corresponding server code...
```
 'use strict';

const runtime = require('runtimejs');
const eshttp = require('eshttp');

const commandLineArgs = __SYSCALL.getCommandLine();
const arrayOfArguments = commandLineArgs.split(' ');

const server = new eshttp.HttpServer();
const response = new eshttp.HttpResponse(200, { 'server': 'runtimejs' }, 'Hello World!');

// Kernel Command Line arguments are passed in as strings
// so if you need an int, you need to parseInt()
var port = parseInt(arrayOfArguments[1]);

server.onrequest = request => {
  request.respondWith(response);
};

server.listen(port);
console.log(`listening to port: ${port}`);
```


