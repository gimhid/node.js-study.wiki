<pre>
var http = require('http');

var server = http.createServer();

server.addListener('request', function (request, response) {  
    console.log('requested...');
    response.writeHead(200, {'Content-Type' : 'text/plain'});
    response.write('Hello nodejs');
    response.end();
});

server.addListener('connection', function(socket){  
    console.log('connected...');
});

server.listen(8888);  
</pre>
* 비동기 Callback 호출 위의 예제에서 onRequest() 함수를 이벤트 리스너로 등록하였다.
* 이 함수는 'request' 이벤트에 대한 Callback 역할을 한다. 
* **서버가 요청을 받으면(사실은 서버가 요청을 받을때 마다 request이벤트가 발생) callback함수로 request, response객체가 전달**
* **클라이언트가 Http 요청을 보내면 Http Server에 'request' 타입 이벤트가 발생하고 이 이벤트는 비동기로 처리가 됩니다.**
* **처리가 완료되면 onRequest() 함수가 호출되는 것입니다.**

