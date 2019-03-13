<pre>
"use strict"
var fs = require('fs');


// 파일에서 데이터를 읽어들입니다..
fs.open('./output.txt', 'r', function(err,fd) {
    if(err) throw err;
    
    var buf = Buffer(10);                                                       // Buffer 객체는 바이너리 데이터를 읽고 쓰는데 사용, 새로운 버퍼 객체를 만들기 위해 new 연사자를 사용하며, 그 안에 들어갈 바이트(byte) 데이터의 크기만 지정하면 된다. 
                                                                                // write()메소드를 이용해 문자열을 버퍼에 쓰거나, 처음부터 문자열을 이용해 버퍼 객체를 만들 수 있다.
    console.log('버퍼 타입 : %s', Buffer.isBuffer(buf));                         
    
    fs.read(fd, buf, 0, buf.length, null, function(err, bytesRead, buffer) {
        if(err) throw err;
        
        var inStr = buffer.toString('utf8', 0, bytesRead);
        console.log('파일에서 읽은 데이터 : %s' , inStr);
        
        console.log(err, bytesRead, buffer);
        
        fs.close(fd, function() {
            console.log('output.txt 파일을 열고 읽기 완료.');
        });
    });
});


// 파일을 실행하면 파일에서 읽은 데이터가 콘솔창에 출력됩니다.
</pre>