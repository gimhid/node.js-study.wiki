<pre>
"use strict"

var fs = require('fs');

fs.mkdir('./docs', 0666, function(err) {                     //  현 위치에 docs 폴더를 생성(mkdir)
    if(err) throw err;
    console.log('새로운 docs 폴더를 만들었습니다.');
    
    fs.rmdir('./docs', function(err) {                       //  현 위치에 있는 docs 폴더를 삭제(rmdir)
        if(err) throw err;
        console.log('docs 폴더를 삭제했습니다.');
    });
});