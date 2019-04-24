<pre>
var http = require('http');
http.createServer(function (req, res) {
 res.writeHead(200, {'Content-Type': 'text/plain'});
 res.end('Hello World\n');
}).listen(1337, '127.0.0.1');
console.log('Server running at http://127.0.0.1:1337/');
</pre>
* req와 res 인자는 주어진 HTTP의 요청과 응답에 대한 정보를 모두 갖고 있다. 뿐만 아니라, req와 res는 스트림으로 사용될 수도 있다
* 앞의 인자(req)는 요청, 뒤의 인자(res)는 응답이라는 것이 중요