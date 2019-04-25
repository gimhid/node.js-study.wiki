<pre>
/* 미들웨어는 기본적으로 요청객체 req 응답객체 res를 파라미터로 전달받아 사용할 수 있다.
   그리고 req 객체의 속성으로 여기서의 app객체도 들어있다.(즉 req.app 코드를 통해 app 객체를 참조할 수도 있음)
*/
var express = require('express');
var http = require('http');

var app = express();

app.use(function (req, res, next) {                                           // use() 메소드를 사용해서 미들웨어를 등록 
    console.log('첫번째 미들웨어에서 요청을 처리함');
    req.user = 'mike';                                                        // request의 uesr키에 : mike라는 값을 넣음 (예를 들면 요청객체에서 사용자정보를 설정한 것임 )
    next();                                                                   // 다음 미들웨어로 순서를 넘김
});

app.use('/', function(req, res, next) {                                       // 두번째 미들웨어에서 req.user를 활용, 사용자정보를 사용하여 응답함  

    console.log('두번째 미들웨어에서 요청을 처리함');
    res.writeHead('200', {'Content-Type' : 'text/html; charset=utf8'});       // 여기서는 미들웨어를 하나만 설정하였으므로 하나만 호출되며, 바로 클라이언트로 응답을 보냄, writeHead() h 대문자 유의
    res.end('*h1*Express 서버에서 ' + req.user + ' 가 응답한 결과입니다.*/h1*');  // 미들웨어함수 안에서 end()메소드 호출하여 응답을 보내면 처리과정 종결 (문자열과 객체 사이에 + 안빼먹기)
});

http.createServer(app).listen(3000, function() {
    console.log('Express서버가 3000번 포트에서 시작됨.')
});
</pre>
