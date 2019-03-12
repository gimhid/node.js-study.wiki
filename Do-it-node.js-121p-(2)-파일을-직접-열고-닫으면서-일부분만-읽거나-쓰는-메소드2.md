<pre>
var fs = require('fs');
// 파일에 데이터를 씁니다.

fs.open('./output.txt', 'w', function(err, fd) {                                      // 1번째 파라미터: 파일이름 전달, 2번째 파라미터: 읽기맘 하는 모드, 3번째 파라미터: 앞의 작업이 완료되면 콜백함수 호출
    if(err) throw err; // err이 있으며 err을 출력하고 이후 명령문은 무시

    var buf = new Buffer('안녕\n');
    fs.write(fd, buf, 0, buf.length, null, funcion(err, written, buffer) {
        if(err) throw err;

        console.log(err, written, buffer);

        fs.close(fd, function() {
        console.log('파일 열고 데이터 쓰고 파일 닫기 완료.');
     });
  });
});

</pre>