var.js, func.js, index.js 파일에 각각 변수정의, 함수정의,  모듈 불러오기를 할 경우

## module.exports 를 쓸 경우
* var.js
<pre>
const odd = '홀수입니다.';
const even = '짝수입니다.';

module.exports = {odd, even};
</pre>

* func.js
<pre>
const {odd, even} = require('./var');

function checkOddOrEven(num) {
    if (num % 2) {return odd;}            // 홀수면 odd를 리턴
    return even;}

module.exports = checkOddOrEven;
</pre>

*index.js
<pre>
const {odd, even} = require('./var');
const checkNumber = require('./func');   // func.js의 checkOddOrEven 함수를 불러와서 checkNumber 변수에 할당

function checkStringOddOrEven(str) {
    if (str.length % 2) {return odd;}    // str을 2로 나눈 나머지가 true면 odd를 리턴 (return 이하는 실행x)
    return even;}

console.log(checkNumber(10));            // 짝수입니다.
console.log(checkStringOddOrEven('hello'));  // 홀수입니다.
</pre>

## exports를 쓸 경우
*var.js
<pre>
exports.odd = '홀수입니다.';
exports.even = '짝수입니다.';

// exports 객체에는 반드시 속성명과 속성값을 대입해줘야 한다.
</pre>
* module.exports : 한번에 대입
* exports : 각각의 변수를 객체에 하나씩 넣음
* module.exports와 exports는 같은 객체를 참조함 (한쪽에 넣으면 다른쪽에도 들어감)
* 만약 exports 객체에 다른 값을 대입하면 객체간의 참조관계가 끊겨 모듈로서 기능하지 않는다.
* 가급적 module.exports와 exports를 동시에 사용하지 않는 것이 좋다.