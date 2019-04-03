* 노드는 코드를 모듈로 만들 수 있다는 점에서 브라우저의 자바스크립트와 차이가 있다. 
* 모듈 사용시, require() 안에 불러올 모듈의 경로를 적어준다. (파일 경로에서 js나 json같은 확장자는 생략할 수 있다.)
* require, module 객체는 노드의 내장객체로, 따로 선언할 필요없이 바로 사용 가능

* 모둘 사용방법 1 (index.js / module1.js / module2.js 파일이 있을시)
<pre>
// 파일명 module1.js

const odd = '홀수입니다.';
const even = '짝수입니다.';

module.exports = {odd, even};                       // module.exports에 변수들을 담은 객체를 대입함 
                                                    // 이제 이 파일은 변수들을 모아둔 모듈임
</pre>

<pre>
// 파일명 module2.js

const {odd, even} = require('./module1');

function checkOddOrEven(num) {
    if (num % 2) {                                  // 홀수면
        return odd;
    } return even; }

module.exports = checkOddOrEven;

</pre>

<pre>
// 파일명 index

const {odd, even} = require('./module1');
const checkNumber = require('./module2');  // 모듈을 불러오되 값을 할당할 변수 이름을 다르게 지정

function checkStringOddOrEven(str) {
    if (str.length % 2) {
        return odd;
    } return even; }
                                          // 모듈로부터 값을 불러올 때 변수 이름을 다르게 지정할 수 있다. 
console.log(checkNumber(10));             // module2의 checkOddOrEven이 checkNumber이라는 이름으로 사용됨
console.log(checkStringOrEven('hello'));
</pre>
<br>
* 모둘 사용방법 2
<pre>

// 자바스크립트 자체 모듈 시스템 문법임,  (ES2015 모듈 스타일) 
// module2를 이 문법으로 지정할 경우

import { odd, even } from './module1';

function checkOddOrEven(num) {
    if (num % 2) {
        return odd;
    } return even; }

export default checkOddOrEven; 

// require가 import from로, module.exports가 export default로 바뀜
// 이 경우, 파일의 확장자를 mjs로 지정해야함
// 실행시, node -- exprimental-modules [파일명] 처럼 특정 옵션을 붙여주어야 함 
</pre>
