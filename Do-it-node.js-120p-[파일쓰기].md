<pre>var fs = require('fs');

//파일에 데이터를 씁니다.
fs.writeFile('./output.text', 'Hello World!', function(err) {               // 1번 파라미터는 파일이름, 2번 파라미터는 파일에 쓸 내용, 3번 파라미터는 작업이 끝나면 호출될 콜백함수 
    if (err) {                                                              // 작업 중 오류가 발생하면 콜백함수로 오류객체가 전달됨, 정상적으로 처리되었으면 오류객체는 null
        console.log('Error : ' + err);
    }
    
    console.log('output.txt 파일에 데이터쓰기 완료');  // 파일을 실행하면 프로젝트 폴더안에 output.txt 파일이 생성되고 그 안에 Hello World 가 쓰여있음
});</pre>