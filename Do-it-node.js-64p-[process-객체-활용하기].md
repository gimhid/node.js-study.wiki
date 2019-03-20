process 객체 = 프로그램을 실행했을때 만들어지는 프로세스 정보를 다루는 객체임

*process.argv : 프로세스를 실행할때 전달되는 파라미터 정보를 array형태로 담고 있음<br>
*process.env  : process.env는 컴퓨터 환경정보를 json 형태로 담고 있으며 원하는 데이터를 골라 출력하면 된다.<br>
*process.exit : 프로세스를 끝내는 메소드<br>
<pre>
console.log("argv 속성의 파라미터 수 : " + process.argv.length);        // argv = argument Vector (가변적인 갯수의 문자열을 의미) = agrv 속성은 배열객체임, process.argv 속성 파라미터의 수(2개) = 길이(index 0, index 1) 
console.dir(process.argv);
// 자바스크립트 파일을 실행하기 위해 사용한 node.exe파일의 이름이 첫번째 파라미터, 자바스크립트 파일의 패스가 두번째 파라미터가 됨. 아무 인자를 안넣고 파일을 실행해도 두 파라미터는 들어감
// 파일 실행할때 파라미터를 더 넣어주면 argv 속성에 그 파라미터가 추가된다.(index 2부터)
// 이 콘솔 실행한 결과인 node.exe, ch02_test2.js가 argv의 index 0, 1로 들어가게 된다. so 여기서 argv의 길이는 2가 된다.


if (process.argv.length > 2) {                                  // 만약 이 파일을 실항할때 전달되는 파라미터의 길이가 2보다 크면
    console.log('세 번째 파라미터의 값 : &s', process.argv[2]);    // 3번째 파라미터의 값을 콘솔에 출력 (argv는 배열객체이므로 argv[2] 사용 가능) 
}

process.argv.forEach(function(item,index) {                     // 속성에 들어있는 모든 값을 하나씩 출력하고 싶다면 forEach() 메소드 활용, forEach() 는 주어진 callback 을 배열에 있는 각 요소에 대해 오름차순으로 한 번씩 실행합니다.
    console.log(index + ' : ', item);                           // forEach() 메소드는 item 값과 index를 배열안에 함께 전달함 
});
</pre>