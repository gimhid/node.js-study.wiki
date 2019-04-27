<pre>
/* 
* redirect() 메소드는 다른페이지로 이동시킬때 사용, 예를 들어 로그인 안한 사용자를 로그인 화면으로 이동시킴
*/

var express = require('express');
var http = require('http');

var app = express();

app.use(function (req, res, next) {                                           // use() 메소드를 사용해서 미들웨어를 등록 
    console.log('첫번째 미들웨어에서 요청을 처리함');
    res.redirect('http://google.co.kr');
});


http.createServer(app).listen(3000, function() {
    console.log('Express서버가 3000번 포트에서 시작됨.')
});




</pre>