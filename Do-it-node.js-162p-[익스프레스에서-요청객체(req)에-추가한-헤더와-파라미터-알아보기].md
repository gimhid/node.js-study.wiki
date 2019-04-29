<pre>
/* 
익스프레스에서 추가로 사요할 수 있는 요청객체(req)의 속성들은 다음과 같다.

    * query : 클라이언트에서 GET 방식으로 전송한 요청 파라미터를 확인 (ex: req.query.name)
    * body : 클라이언트에서 POST 방식으로 전송한 요청 파라미터를 확인 (ex: req.body.name)
    * header(name) : 헤더를 확인(요청헤더)
*/

/* 
클라이언트에서는 요청 파라미터를 함께 보낼 수 있다.

이때 GET 방식으로 요청했다면 요청 파라미터들은 요청객채(req)의 query객체 안에 들어간다.
예를 들어 http://localhost:3000/?name=mike 와 같은 주소로 접속한 경우
요청 파라미터는 name,이고 그 값은 var paramName = req.query.name; 코드로 확인할 수 있다.
요청 파라미터는 query string이다.
클라이언트에서 서버로 요청할 때 문자열로 데이터를 전달하는 것
요청 파라미터를 서버쪽에서도 사용해야 하므로, req객체의 query객체 안에 넣어두게 된다.
클라이언트가 요청할때 전달되는 헤더 값들은 header() 메소드로 확인한다.
*/


// 클라이언트가 http://localhost:3000/?name=mike 주소로 접속하여 
// 요청했을때 User-Agent 헤더와 요청 파라미터 중 name의 값을 확인하는 코드

var express = require('express');
var http = require('http');

var app = express();

app.use(function (req, res, next) {                                           // use() 메소드를 사용해서 미들웨어를 등록 
    console.log('첫번째 미들웨어에서 요청을 처리함');
    
    var userAgent = req.header('User-Agent');                                 // => Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/74.0.3729.108 Safari/537.36
    var paramName = req.query.name;                                           // => mike
    
    res.writeHead('200', {'Content-Type' : 'text/html;charset=utf8'});
    res.write('*h1*Express 서버에서 응답한 결과입니다.*/h1*');
    res.write('*div**p*User-Agent : ' + userAgent + '*/p**/div*');
    res.write('*div**p*Param name : ' + paramName + '*/p**/div*');    
    res.end();
});

// 이후 http://localhost:3000/?name=mike 로 접속하면?


http.createServer(app).listen(3000, function() {
    console.log('Express서버가 3000번 포트에서 시작됨.')
});
</pre>


