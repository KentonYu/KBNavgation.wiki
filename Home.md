```javascript
       var http    = require('http');
       var express = require('express');
       var socket  = require('socket.io');
       var app     = express(); //express实例
       var server  = http.createServer(app);
       server.listen(3700, function( ){
       console.log('监听端口3700');
       });
       var io      = socket.listen(server);
```