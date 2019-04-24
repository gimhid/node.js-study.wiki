*GET과 POST 둘다 데이터를 받아오는 방법임
<pre>
"use strict"

var http = require('http');

var opts = {
    host : 'www.google.com',
    port : 80,
    method : 'post',
    path : '/',
    headers : {}                                             // post방식은 헤더를 지정해줘야 한다.
};

var resData = '';
var req = http.request(opts, function(res) {                 // POST방식은 request메소드를 이용해서 데이터를 요청
    res.on('data', function(chunk) {                         // 응답처리
        resData += chunk;
    });
});

opts.headers['Content-Type'] = 'application/x-www-form-urlencoded';
req.data = "q=actor";                                        // 사이트에 요청할 때 필요한 설정(여기에서는 "q=actor") 등은 요청(req) 객체의 data 속성을 이용해 설정한다. 

opts.headers['Content-Length'] = req.data.length;

req.on('error', function(err) {
    console.log('오류 발생 : ' + err.message);
});

req.write(req.data);                                         // write() 메소드를 이용해 req.data에 저장된 요청 데이터를 쓴 다음에 end() 메소드로 전송한다.
req.end();
</pre>