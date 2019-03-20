* 노드에 기본으로 http 모듈이 들어 있음<br>
* http 모듈을 로딩했을 때 반환되는 객체에는<br>
* createServer() 메소드가 정의되어 있다.<br>
* createServer() 메소드를 호출하면 서버 객체를 만들 수 있다.<br>
<pre>
var http = require('http');                           // http 모듈을 불러와 http 변수에 할당

var server = http.createServer();                     // createServer() 메소드를 호출하면
                                                      // 웹서버 객체가 생성됨 (server)

var port = 3000;                                      // 웹서버를 시작, 3000번 포트에서 클라이언트의 요청을 대기하겠다.
server.listen(port, function() {                      // server 객체에서 listen() 메소드를 호출하면 웹서버가 시작된다. (서버를 실행하여 대기)
    console.log('웹서버가 시작되었습니다. : %d', port); // listen() 메소드 첫번째 파라미터: port 전달, 두번째 파라미터: 콜백함수(웹서버가 시작되면 호출됨)
});

// 파일을 실행하면 콘솔창에 로그가 출력되면서 웹서버가 시작됨
// 서버를 중지하고 싶다면 콘솔창의 위쪽 탭에 있는 흰색 사각형을 누르면 된다.
</pre>
웹서버 = 웹브라우저 클라이언트에서 HTTP 프로토콜로 요청한 정보를 처리한 후 응답을 보내주는 역할<br>
6만개가 넘는 포트가 있음<br>

createServer() 메소드로 만든 서버객체에서 사용할 수 있는 대표적인 메소드 2 가지<br>
* 서버객체.listen (port, [hostname], [backlog], [callback])<br>
  - 서버를 실행하여 대기시킨다.<br>
* close([callback])<br>
  - 서버를 종료한다.<br>
 