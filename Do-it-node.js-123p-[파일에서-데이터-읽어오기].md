<pre>
"use strict"
var fs = require('fs');


// 파일에서 데이터를 읽어들입니다..
fs.open('./output.txt', 'r', function(err,fd) {
    if(err) throw err;
    
    var buf = Buffer(10);                                                       // Buffer 객체는 바이너리 데이터를 읽고 쓰는데 사용, 새로운 버퍼 객체를 만들기 위해 new 연사자를 사용하며, 그 안에 들어갈 바이트(byte) 데이터의 크기만 지정하면 된다. / 내 생각 : 앞의 파일에서 write()메소드로 버퍼파일에 안녕! 넣었으니까 여기서는 데이터 크기만 지정하는듯
                                                                                // write()메소드를 이용해 문자열을 버퍼에 쓰거나, 처음부터 문자열을 이용해 버퍼 객체를 만들 수 있다. 앞의 파일에 데이터 쓰는 부분에서는 write()메소드를 이용해서 문자열을 버퍼에 써넣었음 
    console.log('버퍼 타입 : %s', Buffer.isBuffer(buf));                         // 내 생각 : 앞의 파일에서 만든 버퍼 객체가 버퍼객체 맞는지 확인 (true를 반환)
    
    fs.read(fd, buf, 0, buf.length, null, function(err, bytesRead, buffer) {    // 내 생각 : fd파일로 구분해서, buf 객체를 대상으로, 0지점부터 기입, 길이만큼 읽어라, 파일에서 읽기 시작할 위치(null=현재 파일위치), 다 되면 콜백
        if(err) throw err;
        
        var inStr = buffer.toString('utf8', 0, bytesRead);                      // 내 생각 : buffer 객체를 utf8로, 0지점부터, 맨끝지점까지(bytesRead = null = 쓰기 시작지점 = 맨끝지점)
        console.log('파일에서 읽은 데이터 : %s' , inStr);                          // 안녕! 반환
        
        console.log(err, bytesRead, buffer);                                    // null 8 반환
        
        fs.close(fd, function() {
            console.log('output.txt 파일을 열고 읽기 완료.');
        });
    });
});


// 파일을 실행하면 파일에서 읽은 데이터가 콘솔창에 출력됩니다.</pre>