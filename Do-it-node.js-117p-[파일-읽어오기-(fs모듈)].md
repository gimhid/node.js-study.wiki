동기식IO로 읽어오기
<pre>
// fs = 파일시스템 모듈임, 기능이 많음, 파일읽기와 쓰기 메소드가 가장 많이 사용됨 readFile() readFileSync() writeFile() writeFileSync()
var fs = require('fs');

// 파일을 동기식 IO로 읽어들입니다.
var data = fs.readFileSync('./package.json', 'utf8');               // 해당 프로젝트 폴더안에 있는 package.json파일을 읽어옴 

// 읽어들인 데이터를 출력합니다.
console.log(data);
</pre>

비동기식IO로 읽어오기
<pre>
// fs = 파일시스템 모듈임, 기능이 많음, 파일읽기와 쓰기 메소드가 가장 많이 사용됨 readFile() readFileSync() writeFile() writeFileSync()
var fs = require('fs');

// 파일을 비동기식 IO로 읽어들입니다.
fs.readFile('./package.json', 'utf8', function(err, data) {              // 3번째 파라미터 함수는 package.json 파일을 읽어들이는 작업이 끝났을때 호출됨, 즉 콜백함수
                                                                        // function에서 err과 data를 전달받아서 오류가 발생했는지 확인 
                                                                        // 오류가 발생하면 err에 오류 데이터들어가고, 아니면 err값은 null이 됨
    console.log(data);                                                  // 읽어 들인 데이터를 출력합니다. 
})

console.log('프로젝트 폴더 안의 package.json 파이를 읽도록 요청했습니다.');    // readFile() 메소드가 먼저 실행되었지만 이 부분이 먼저 실행되었음
</pre>
