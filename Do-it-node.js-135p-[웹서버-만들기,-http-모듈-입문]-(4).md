res 객체를 사용해서 응답을 보낼때 사용하는 주요 메소드
* writeHead(statusCode[, statusMessage][, headers])                        // 응답으로 보낼 헤더를 만든다.<br>
* write(chunk[encoding][, callback])                                       // 응답 본문(body) 데이터를 만든다. 여러번 호출 가능<br>
* end([data][, encoding][, callback])                                      // 클라이언트로 응답을 전송.<br> 
                                                                           // 파라미터에 데이터가 들어있다면 이 데이터를 포함시켜 응답을 전송한다.<br>
                                                                           // 클라이언트의 요청이 있을 때 한번은 호출되어야 응답을 보내며, 콜백함수가 지정되면 응답이 전송된 후 콜백함수가 호출됨<br>                         
<pre>
var http = require('http');

var server = http.create.Server();

var port = 3000;
server.listen(port, function() {
    console.log('웹서버가 시작되었습니다. : %d', port);
});

server.on('request', function(req, res) {                                   // res객체의 writeHead(), write(), end() 메소드를 사용하면 클라이언트로 응답을 보낼 수 있다. 
    console.log('클라이언트 요청이 들어왔습니다.');

    res.writehead(200, {'content-type' : 'text/html; charset = utf-8'});   // 상태값 200: 정상처리 되었다. / 지금부터 응답할 메시지 본문은 html 문서임, utf-8로 인코딩 된 
    res.write('<!DOCTYPE html>');
    res.write('<html>');
    res.write('    <head>');
    res.write('        <title>응답 페이지</title>');
    res.write('    </head>');
    res.write('    <body>');
    res.write('        <1>노드제이에스로부터의 응답 페이지<1>');
    res.write('    </body>');
    res.write('</html>');
    res.end();                                                             // 응답을 모두 보냈다는 의미, end() 메소드가 호출될 때 클라이언트로 응답을 전송한다. 
});


server.on('close', function() {
    console.log('서버가 종료됩니다.');
});
</pre>
// http://localhost:3000/으로 들어가볼것