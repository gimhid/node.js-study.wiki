스트림을 연결하는 방법은 웹서버에서 유용하다.
다음은 http 모듈을 사용해 사용자로부터 요청받았을때 파일의 내용을 읽어 응답으로 보내는 코드임
<pre>
"use strict"

var fs = require('fs');
var http = require('http');

var server = http.createServer(function(req, res) {
    var instream = fs.createReadStream('./output.txt');        // output.txt 파일에서 스트림을 만든 후 객체에 할당
    instream.pipe(res);                                        // 클라이언트로 데이터를 보낼 수 있는 스트림(res)와 연결해줌, res도 웹서버의 스트림 객체임, 데이터를 쓰기 위해 웹서버에서 클라이언트쪽에 만들었음
});
server.listen(7001, '127,0,0,1');
</pre>
