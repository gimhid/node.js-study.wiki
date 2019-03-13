<pre>
var fs = require('fs');

// 파일열고-쓰고-닫고 과정 (호출순서 : open-write-close)
// 파일 경로 쓸때 자꾸 맨앞에 ./로 안쓰고 /로 씀 조심    
// 함수안에 함수안에 함수가 있는 형태 (각각의 함수를 콜백함수로 파라미터에 넣어 open -> write -> close 순서로 호출되고 있음)
fs.open('./output.txt', 'w', function(err, fd) {                                     // 1번째 파라미터: 파일이름 전달, 2번째 파라미터: 읽기맘 하는 모드, 3번째 파라미터: 앞의 작업이 완료되면 콜백함수 호출
    if(err) throw err;                                                               // err이 있으며 err을 출력하고 이후의 함수는 실행하지 않는다.

    var buf = new Buffer('안녕!\n');                                                 // 콜백함수 안에서 버퍼객체를 하나 만들고 '안녕!' 이라는 글자를 넣음. 데이터는 필요한 만큼 Buffer객체 안에 쓴다. 
/* write 메소드를 이용해서 파일에 내용을 쓴다. buf 객체에 필요한 만큼 데이터를 쓴다. (양식 : fs.write(fd, buffer, offset, length, position, 콜백함수)
            buffer객체는 바이너리 데이터를 읽고 쓰는데 활용, 지정된 파일에 기록, offset에 버퍼의 부분을 결정해 기입, length에 바이트 수를 지정, position에 이 데이터를 기록할 파일 시작부분(false면 시작부분) 오프셋 설정
            콜백함수는 3개 인자 - err, 얼마나 많은 바이트가 쓰였는지, buffer
            자세한 설명은 https://nodejs.org/api/fs.html#fs_fs_write_fd_buffer_offset_length_position_callback */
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