<pre>
// output.txt 파일의 내용을 읽어 들인 후 output2.txt 파일로 쓰는 코드

"use strict"

var fs = require('fs');

var infile = fs.createReadSream('./output.txt', {flags:'r'});        // 
var outfile = fs.createWriteStream('./output2.txt', {flags: 'w'});   // 

infile.on('data', function(data) {
    console.log('읽어들인 데이터', data);
    outfile.write(data);
});

infile.on('end', function() {
    console.log('파일 읽기 종료');
    outfile.end(function() {
        console.log('파일 쓰기 종료.');
    });
});

// 파일을 실행하면 새로운,output2.txt 파일이 만들어지며, 그 안에 output.txt 파일의 내용이 똑같이 들어있다. 

</pre>



