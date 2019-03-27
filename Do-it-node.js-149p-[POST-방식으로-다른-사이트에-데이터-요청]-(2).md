<pre>
"use strict"

var http = require('http');

var opts = {
    host : 'www.google.com',
    port : 80,
    method : 'post',
    path : '/',
    headers : {}
};

var resData = '';
var req = http.request(opts, function(res) {
    res.on('data', function(chunk) {                         // 응답처리
        resData += chunk;
    });
});

opts.headers['Content-Type'] = 'application/x-www-form-urlencoded';
req.data = "q=actor";
opts.headers['Content-Length'] = req.data.length;

req.on('error', function(err) {
    console.log('오류 발생 : ' + err.message);
});

req.write(req.data);                                         // 요청 전송
req.end();
</pre>