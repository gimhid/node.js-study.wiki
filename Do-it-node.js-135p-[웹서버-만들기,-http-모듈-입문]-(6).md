이런식으로도 createServer() 메소드 부분에 응답코드를 작성하여 request 이벤트를 처리할 수 있다
<pre>

var server = http.createServer(function(req, res) {
    console.log('클라이언트 요청이 들어왔습니다.');

    res.writeHead(200, {'Content-Type': 'text/html; charset = utf-8'});
    res.write(

</pre>
이런 방법도 request 이벤트를 처리하는 콜백함수를 통해 응답을 보내는 것과 동일함