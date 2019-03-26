스트림에서 파일을 읽을때<br>
버퍼의 크기를 정하면 파일을 버퍼 크기만큼씩 읽어서 응답할 수 있다.<br>
그다음 마지막에 end()메소드를 호출하여 응답으로 전송할 수 있다. 
<pre>
var http = require('http');
var fs = require('fs');                                         // 파일을 다루어야 하기 때문에 fs모듈을 읽어들인다.  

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
    var infile = fs.createReadStream(filename, {flags: 'r'} );  // 입력스트림을 infile 객체에 저장
    var filelength = 0;
    var curlength = 0;

    fs.stat(filename, function(err, stats) {
        filelength = stats.size;
    });
    res.writsHead(200, {'content-Type' : 'image/png'});

    
    infile.pipe(res);                                           // infile.pipe 메소드를 호출하여 res에 연결
});

server.on('close', function() {
    console.log('서버가 종료됩니다.');
});
</pre>