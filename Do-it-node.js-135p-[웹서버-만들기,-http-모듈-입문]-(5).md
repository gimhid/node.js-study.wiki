* 때에 따라서 이런 방법을 쓰기도 한다.
<pre>
var http = require('http');

var server = http.createServer(function(req, res) {                        // 별도의 request 이벤트를 설정하지 않고 서버 호출 부분에서 응답을 보내는 코드를 바로 입력할 수도 있다.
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
    res.end();                                                              // 응답을 모두 보냈다는 의미, end() 메소드가 호출될 때 클라이언트로 응답을 전송한다.      
});

var port = 3000;                                                            // 서버 호출 부분에서 응답코드 입력시, 포트지정 및 listen메소드 호출을 뒤에서 해준다.
server.listen(port, function() {
    console.log('웹서버가 시작되었습니다. : %d', port);
});




server.on('close', function() {
    console.log('서버가 종료됩니다.');
});


// http://localhost:3000/으로 들어가볼것
</pre>