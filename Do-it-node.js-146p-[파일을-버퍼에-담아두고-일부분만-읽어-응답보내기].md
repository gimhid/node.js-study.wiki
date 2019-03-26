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
    var filelength = 0;                                         // 파일의 길이를 저장할 변수
    var curlength = 0;                                          // 출력한 데이터 길이를 저장할 변수

    fs.stat(filename, function(err, stats) {                    // fs.stat() -> 파일에 대한 정보를 담고 있는 객체, 사용법 -> fs.stat(path, callback), path에는 정보를 살펴 볼 파일의 경로가 들어감 
        filelength = stats.size;                                // fs.stat() 호출되서 파일을 읽으면 stats객체가 콜백함수에 전달되는 듯, stats 객체는 여러가지 속성을 가지고 있다. 이 중에 size(total file size in bytes)가 들어있음
    });

    res.writsHead(200, {'content-Type' : 'image/png'});

    infile.on('readable', function() {                          // readable 이벤트가 전달되면 콜백함수 실행 (읽기 가능한 스트림)
                                                                // readable 이벤트는 stream의 한 이벤트로, 호출되면 stream.read()로 데이터를 읽는 타이밍이나 한번에 얼마나 읽을지를 제어할 수 있다. 만약 데이터를 읽을 수 없다면 readable이벤트는 다시 이벤트 루프에 던져지고 나중에 다시 걸리게 될 것이다.          
        var chunk;
        while (null !== (chunk = infile.read())) {              // chunk에 파일 데이터를 한 덩어리씩 읽어들인다. 끝까지 읽으면 null을 반환하고  while문 종료
             console.log('읽어들인 데이터 크기 : %d 바이트' , chunk.length);
             curlength += chunk.length;                         // 출력한 데이터 총 길이 = chunk에 읽어들인 데이터 길이 총합
             res.write(chunk, 'utf8', function(err) {           // chunk에 불러들일때마다 chunk를 중간 버퍼(res)에 출력 (브라우저에 출력하는 것이 아님)
                 console.log('파일 부분 쓰기 완료 : %d, 파일 크기 : %d, curlength, filelength);
                 if (curlength >= filelength) {                 // (res)버퍼로 출력한 데이터의 총합이 파일의 데이터 크기와 같아지면
                     res.end();                                 // res.end()를 호출하고 버퍼에 있던 모든 내용들이 클라이언트로 출력됨
                 }
             });    
         }
    });
});
</pre>