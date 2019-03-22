* 웹브라우저가 웹서버에 접속한 후 데이터를 요청하면 그때마다 적절한 이벤트가 발생<br>
* 상황에 맞추어 콜백함수를 각각 등록하면 된다.<br>
* 서버객체에서 사용할 수 있는 주요 이베트들<br>
 *connection  :  클라이언트가 접속하여 연결이 만들어질때 발생하는 이벤트<Br>
 *request  :  클라이언트가 요청할때 발생하는 이벤트<br>
 *close  :  서버를 종료할때 발생하는 이벤트<br>
* connection 이벤트와 request 이벤트가 가장 자주 사용된다.

<pre>
/*
* 웹브라우저가 웹서버에 접속한 후 데이터를 요청하면 그때마다 적절한 이벤트가 발생
* 이벤트 상황에 맞추어 콜백함수를 각각 등록하면 된다.
* 서버객체에서 사용할 수 있는 주요 이벤트들
  *connection  :  클라이언트가 접속하여 연결이 만들어질때 발생하는 이벤트, 연결을 맺은 직후 발생됨, 이벤트 발생시에는 콜백함수의 인자로 socket 객체가 넘어오게 된다.
  *request  :  클라이언트가 요청할때 발생하는 이벤트 (콜백함수로 request와 response 객체가 넘어온다.)
  *close  :  서버를 종료할때 발생하는 이벤트
* connection 이벤트와 request 이벤트가 가장 자주 사용된다.
*/

var http = require('http');

var server = http.createServer();                           // 웹서버 객체를 만든다.

var port = 3000;
server.listen(port, function() {                            // server.listen = (port, ~~)로 잘못씀
    console.log('서버가 시작되었습니다. : %d', port);          // port 3000에서 서버가 실행되어 대기
});


/* 클라이언트 연결 이벤트 처리 설정 (connection) */              // 이후 클라이언트(주로 웹브라우저)가 웹서버(localhost : 3000)에 연결되면 connection 이벤트가 발생한다.
server.on('connection', function(socket) {                  // 연결이 만들어져 콜백함수가 호출될 때 socket 객체가 파라미터로 전달된다. socket 객체는 tcp소켓임, 클라이언트 연결정보를 담고 있다.
    var addr = socket.address();                            // address() 메소드를 호출하여 클라이언트의 IP주소와 클라이언트 프로그램의 포트정보를 확인
    console.log('클라이언트가 접속했습니다. : %s, %d', addr.address, addr.port);
});


/* 클라이언트 요청 이벤트 처리 설정 (request) */                 // 이후 클라이언트가 특정 패스로 요청을 하면 request 이벤트가 발생한다. (가장 많이 사용되는 이벤트)
server.on('request', function(req, res) {                   // request 이벤트가 발생하면 콜백함수로 request와 response 객체가 넘어온다.
    console.log('클라이언트의 요청이 들어왔습니다.');            // request 객체 = http요청 파라미터, 클라이언트의 정보, http 요청헤더, 요청 본문 등을 담음 / response 객체 = 메세지 헤더, 상태코드,응답메시지, 응답본문(실질적인 데이터) 등을 조작
    console.dir(req);                                       // 콜백메소드를 전달되는 요청객체 (req)를 console.dir()메소드로 화면에 출력하면 어떤 정보가 들어있는지 확인할 수 있다.
});


/* 서버 종료 이벤트 처리 */
server.on('close', function() {
    console.log('서버가 종료됩니다.');
});


// 파일 실행한 이후, 웹브라우저를 연 다음, 주소창에 http://localhost:3000/ 을 입력해서 사이트를 열어보면 브라우저에는 반응이 없지만 콘솔창에 결과가 출력됨

</pre>


