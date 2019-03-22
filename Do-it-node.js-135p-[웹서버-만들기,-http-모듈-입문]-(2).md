pc나 서버기계에 IP 주소가 여러게 있는 경우,<br>
특정 IP를 지정하면서 서버를 실행해야 할 때도 있다.<br>
이 경우, listen() 메소드를 호출하면서 IP를 직접 지정한다.<br>
다음 코드를 사용하여 IP와 함께 백로그를 지정할 수 있다. (백로그: 동시 접속 연결 수를 담은 정보)
<pre>
var http = require('http');
var server = http.createServer();

var host = '192,168,219,105'; // 웹서버를 시작하여 192,168,0,50 IP와 3000번 포트에서 대기하도록 설정한다. (IP는 내 pc가 인터넷에 연결될때의 IP로 바꾸어 지정해야함 - ipconfig /all)
var port = 3000;
server.listen(port, host, '50000', function() {
    console.log('웹서버가 시작되었습니다. : %s, %d, host, port);
});
</pre>


