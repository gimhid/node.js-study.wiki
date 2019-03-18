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
        
        var inStr = buffer.toString('utf8', 0, bytesRead);                      // 내 생각 : buffer 객체를 utf8로, 0지점부터, 맨끝지점까지(bytesRead = 읽은 byte 수 = 8 = 맨끝지점)
        console.log('파일에서 읽은 데이터 : %s' , inStr);                         // 안녕! 반환
        
        console.log(err, bytesRead, buffer);                                    // error는 null / bytesRead는 8 반환, buffer는 바이너리데이터를 가지고 있으므로, 로그 안뜨는듯
        
        fs.close(fd, function() {
            console.log('output.txt 파일을 열고 읽기 완료.');
        });
    });
});


// 파일을 실행하면 파일에서 읽은 데이터가 콘솔창에 출력됩니다.
/*read() 메서드를 통해 데이터를 출력합니다. 데이터를 출력할 대상이 누구인지 알아야 하기 때문에 파일 디스크립터 객체인 fd를 첫번째 인자로 넘기며 이때 데이터는 버퍼객체에 담아 넘기게 됩니다.
이후 0과 buf.length를 넘겨주는데 버퍼의 0번째 주소에서부터 버퍼의 끝까지의 공간에 데이터를 담아서 읽겠다는 의미입니다.
파일로부터 데이터 입력이 완료됐을때의 콜백 함수를 넘겨받는데 에러가 발생했을 때 에러객체가 err에 담겨오게 되며, bytesRead는 읽어온 데이터가 몇바이트인지 값이 담겨있으며 buffer에는 실제 읽어온 데이터를 담고 있는 버퍼객체 입니다. (fs.read메소드에서 buffer객체가 반환됨)*/
</pre>