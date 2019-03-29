## const, let
* var: 함수 스코프, if문의 블록과 상관없이 접근 
* const, let: 블록 스코프, 블록 밖에서 변수에 접근할 수 없음
* const는 상수 (한번 대입하면 다른값 대입 불가), 기본적으로는 변수선언시 const를 사용할것, 변수 선언시 반드시 값을 대입해야 한다. 
<pre>
if (true) {
    var x = 3;
}
console.log(x);  // 3

if (true) {
    const y = 3;
}
console.log(y);  // Uncaught ReferenceError y is not defined
                 // if블록 밖에서 if블록안의 변수에 접근할 수 없다.  

const a = 0;
const a = 1;     // Error

let b = 0;
let b = 1;       // 1

const c;         // Error
</pre>

