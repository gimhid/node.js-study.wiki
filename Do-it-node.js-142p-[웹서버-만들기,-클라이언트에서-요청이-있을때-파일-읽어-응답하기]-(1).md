먼저 적당한 이미지 파일을 인터넷에서 다운로드 한 후, house.png 라는 이름으로 저장

<pre>
var http = require('http');
var fs = require('fs');                                     // 파일을 다루어야 하기 때문에 fs모듈을 읽어들인다. 

var port = 3000;
server.listen(port, function() {                           
    console.log('서버가 시작되었습니다. : %d', port);         
});

server.on('connection', function(socket) {                      // 연결이 만들어져 콜백함수가 호출될 때 socket 객체가 파라미터로 전달된다. socket 객체는 tcp소켓임, 클라이언트 연결정보를 담고 있다.
    var addr = socket.address();                            
    console.log('클라이언트가 접속했습니다. : %s, %d', addr.address, addr.port); 
});

server.on('request', function(req, res) {                       // request 이벤트가 발생하면 function 실행
    console.log('클라이언트 요청이 들어왔습니다.');                // log를 띄운 후 

    var filename = 'house.png'                                  // 'house.png'을 filename 객체에 할당
    fs.readfile(filename, function(err, data) {                 // house.png 파일을 읽어들인다. fs.readfile 메소드는 파일을 모두 읽으면 콜백 function()안의 data 파라미터로 파일내용을 전달한다. 
        res.writeHead(200, {'content-Type': 'image/png'});      // 정상처리 되었고 응답할 콘텐트 타입은 이미지 데이터임을 표시
        res.write(data)                                         // data 파일을 클라이언트로 전송
        res.end();
    });
});

</pre>
