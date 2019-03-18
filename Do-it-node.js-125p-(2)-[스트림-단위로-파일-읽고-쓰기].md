<pre>
// output.txt 파일의 내용을 읽어 들인 후 output2.txt 파일로 쓰는 코드
// 스트림을 통해 파일의 전체가 로드될 때까지 기다릴 필요 없이 파일의 일부를 받을때마다 write 등의 처리를 할 수 있다.  

"use strict"

var fs = require('fs');

var infile = fs.createReadSream('./output.txt', {flags:'r'});        // 입력스트림 객체 = EventEmitter를 만듬 (호출시 output.txt에서 내용을 하나의 덩어리(chunk) 읽어들임) 
var outfile = fs.createWriteStream('./output2.txt', {flags: 'w'});   // 출력스트림 객체 = EventEmitter를 만듬 (호출시 output.txt에서 내용을 하나의 덩어리(chunk) 써넣음) 

infile.on('data', function(data) {                                   // 입력스트림으로 데이터를 입력받음
    console.log('읽어들인 데이터', data);                             // 데이터 입력받는 작업이 끝나면
    outfile.write(data);                                             // 출력스트림으로 데이터를 출력함
});

infile.on('end', function() {                                        // 기다리다가 데이터 읽기가 완료되면 end 이벤트 발생함, 이후 콜백함수 실행됨  
    console.log('파일 읽기 종료');                                    
    outfile.end(function() {                                         // end 이벤트를 받아서 함수실행
        console.log('파일 쓰기 종료.');
    });
});

// 파일을 실행하면 새로운,output2.txt 파일이 만들어지며, 그 안에 output.txt 파일의 내용이 똑같이 들어있다. 
// data, end, error은 EventEmitter인 읽기스트림에서 가지고 있는 이벤트이다.
// data 이벤트는 파일의 일부를 리턴, end 이벤트는 data읽기가 완료되었을때 호출(발생), error 이벤트는 data를 읽는 도중 에러가 발생했을때 호출됨(발생) 

</pre>



