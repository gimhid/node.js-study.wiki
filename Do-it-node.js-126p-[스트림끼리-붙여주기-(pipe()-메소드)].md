<pre>
"use strict"

// pipe()메소드는 두 개의 스트림을 붙여주는 역할을 한다. ReadStream타입의 객체와 WriteStream타입의 객체를 붙여주면
// 스트림 간에 알아서 데이터를 전달한다. 다음은 앞의 코드를 pipe()메소드를 활용하여 바꾼것

var fs = require('fs');

var inname = './output.txt';
var outname = './output2.txt';

fs.exists(outname, function(exists) {                               // fs.exist() -> 파일이 존재하는지 확인합니다. 확인한 후 콜백함수 실행
    if(exists) {                                                    // 만약 존재한다면                                          
        fs.unlink(outname, function(err) {                          // 기존에 만들어 놓은 output2.txt 파일이 있으면 파일이 중복될 수 있음, 같은 이름 파일을 다시 만들기 전에 이전 파일을 삭제하도록 unlink() 메소드 사용 
           if(err) throw err;
           console.log('기존 파일 [' + outname + '] 삭제함.');
        });
    }

    var infile = fs.createReadStream(inname, {flags : 'r'});        // ReadeStream을 만들어 객체이 할당
    var outfile = fs.createWriteStream(outname, {flags : 'w'});     // WriteStream을 만들어 객체에 할당, 이때 outname 파일 생성

    infile.pipe(outfile);                                           // infile과 outfile을 연결함 (스트림 연결)
    console.log ('파일 복사 [' + inname + ' ] -> [' + outname + ']');
});

// 파일을 실행해보면 두 개의 스트림 객체를 연결하기만 했어도 파일 내용이 복사되었음을 알 수 있음.