<pre>
/* 
* 익스프레스에서 사용할 수 있는 모듈은 http 모듈의 객체들과 동일하다.
* 다만 다음의 메소드를 추가로 사용할 수 있다.
    send([body]) : 클라이언트에 응답 데이터를 보낸다. (HTML문자열,  Buffer객체, JSON객체, JSON배열 등을 전달가능)
    status(code) : HTTP 상태코드를 반환 (상태코드는 end(), send()를 호출해야 전송가능)
    sendStatus(statusCode) : HTTP 상태코드를 반환,  상태코드는 상태 메시지와 함께 전송된다.
    redirect([status], path) : 웹페이지 경로를 강제로 이동시킨다.
    render(view, [,locals][,callbak]) : 뷰 엔진을 사용해 문서를 만든 후 전송한다.
*/

var express = require('express');
var http = require('http');

var app = express();

app.use(function (req, res, next) {                                           // use() 메소드를 사용해서 미들웨어를 등록 
    console.log('첫번째 미들웨어에서 요청을 처리함');
    res.send({
        name : '소녀시대', 
        age : 20});                                   // 응답데이터로 JSON 객체를 클라이언트에 보냄
});


http.createServer(app).listen(3000, function() {
    console.log('Express서버가 3000번 포트에서 시작됨.')
});
</pre>