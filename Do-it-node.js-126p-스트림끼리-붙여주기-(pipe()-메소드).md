<pre>
"use strict"

// pipe()메소드는 두 개의 스트림을 붙여주는 역할을 한다. ReadStream타입의 객체와 WriteStream타입의 객체를 붙여주면
// 스트림 간에 알아서 데이터를 전달한다. 다음은 앞의 코드를 pipe()메소드를 활용하여 바꾼것

var fs = require('fs');

var inname = './output.txt';
var outname = './output2.txt';

fs.exists(outname, function(exists) {
    if(exists) { 
        fs.unlink(outname, function(err) {
           if(err) throw err;
           console.log('기존 파일 [' + outname + '] 삭제함.');
        });
    }

    var infile = fs.createReadStream(inname, {flags : 'r'});
    var outfile = fs.createWriteStream(outname, {flags : 'w'});

    infile.pipe(outfile);
    console.log ('파일 복사 [' + inname + ' ] -> [' + outname + ']');
});
