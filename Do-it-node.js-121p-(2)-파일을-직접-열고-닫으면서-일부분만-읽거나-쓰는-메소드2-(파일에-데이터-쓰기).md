<pre>
var fs = require('fs');

// 파일열고-쓰고-닫고 과정 (호출순서 : open-write-close)

fs.open('./output.txt', 'w', function(err, fd) {                                     // 1번째 파라미터: 파일이름 전달, 2번째 파라미터: 읽기맘 하는 모드, 3번째 파라미터: 앞의 작업이 완료되면 콜백함수 호출
    if(err) throw err;                                                               // err이 있으며 err을 출력하고 이후 명령문은 무시

    var buf = new Buffer('안녕!\n');                                                 // 콜백함수 안에서 버퍼객체를 하나 만들고 '안녕!' 이라는 글자를 넣음. 데이터는 필요한 만큼 Buffer객체 안에 쓴다. 
    fs.write(fd, buf, 0, buf.length, null, function(err, written, buffer) {         // 파일이 열리면 fd객체를 전달받음, 이 fd 객체로 파일을 구별함
        if(err) throw err;

        console.log(err, written, buffer);                                          // written부분에 어느위치에 데이터를 쓸지 설정한 부분이 들어감 (여기서는 null), buffer에는 buf의 길이가 들어감(여기서는 8)

        fs.close(fd, function() {
        console.log('파일 열고 데이터 쓰고 파일 닫기 완료.');
     });
  });
});

// 코드를 실행하면 파일이 만들어지는데 파일에 쓴 내용이 콘솔창에 표시된다. 

</pre>