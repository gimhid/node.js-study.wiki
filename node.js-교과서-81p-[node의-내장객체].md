## global
* 브라우저 js의 window와 같은 전역 객체임
* global은 생략 가능, require도 global.require에서 global이 생략된 것 (console.객체도)
* node에는 DOM이나 BOM이 없어 window와 document 객체를 사용할 수 없다(에러 발생) 
* 전역객체라는 점을 이용하여 간단한 데이터를 파일끼리 공유할 때 사용하기도 한다. (유지보수 힘드니까 가급적 쓰지말것)<br> 

globalA.js
<pre>
module.exports = function() {global.message;}; // global A.js 모듈의 함수는 global.message의 값을 반환
</pre>
globalB.js
<pre>
const A = require('./globalA.js');             // A는 global A.js의 익명함수를 참조 (global.message의 값을 반환)
global.message = '안녕하세요';                  // global.message에 문자열을 할당
console.log(A());                              // A를 실행한 값을 콘솔에 띄움           

// 콘솔에 node globalB 치면 안녕하세요 뜸

</pre>

1. console
* 보통 디버깅을 위해 사용 (변수에 값이 제대로 들어가 있는지 확인, 에러내용을 콘솔에 표시, 코드 실행시간 측정 등)
* console.js
<pre>
</pre>
2. 타이머
* setTimeout(콜백함수, 밀리초) : 주어진 시간 경과 후 콜백함수 실행
* setInterval(콜백함수, 밀리초) : 주어진 시간마다 콜백함수를 반복실행
* setImmediate(콜백함수) : 콜백함수를 즉시 실행
* 각 타이머 함수들은 모두 아이디를 반환한다. 아이디를 사용하여 타이머를 취소할 수 있다.
* clearTimeout(아이디) : setTimeout을 취소한다. 
* clearInterval(아이디) : setInterval을 취소한다. 
* clearImmediate(아이디) : setImmediate을 취소한다. 

<pre>
const timeout = setTimeout(() => {
    console.log('1.5초 후 실행');}, 1500);

const interval = setInterval(() => {console.log('1초마다 실행');}, 1000);
const timeout2 = setTimeout(() => {console.log('실행되지 않습니다.'); }, 3000);
setTimeout(() => {
    clearTimeout(timeout2);
    clearInterval(interval); }, 2500);

const immediate = setImmeditate(() => {console.log('즉시 실행);});
const immediate2 = setImmediate(() => { console.log('실행되지 않습니다.');});

clearImmediate(immediate2);                  // 바로 취소했으므로, immediate2는 실행되지 않음

// setImmediate(콜백)과 setTimeout(콜백, 0)은 둘다 이벤트 루프를 거친 뒤 즉시 실행된다.
// 상황에 따라 실행되는 순서가 달라질 수 있다.
// 파일시스템접근, 네트워킹 같은 I/O 작업의 콜백함수 안에서 타이머를 호출할 경우는 setImmediate가 먼저 실행된다.
// setTimeout(콜백, 0)은 쓰지 않는 것을 권장 
</pre>







 




