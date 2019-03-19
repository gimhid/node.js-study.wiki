## 방법 1. exports 활용<br>
 - 속성을 추가할 수 있어 여러개의 변수나 함수를 각각의 속성으로 추가할 수 있다.<br>

*part모듈
<pre>
exports.add = function (a, b) {
    return a + b;
} 
</pre>

*main모듈
<pre>
var part모듈 = require('part모듈');
part모듈.add(a, b);
</pre><br>
## 방법 2. module.exports 활용<br>
 - 하나의 변수나 함수 또는 객체를 직접 할당 (보통 그대로 할당)<br><br>
*part모듈
<pre>
var calc = {};
calc.add = function(a, b) {
    return a + b;
};

module.exports = calc;                            // 이제 calc 객체가 가진 속성과 메서드를 main모듈에서 사용가능
</pre>

*main 모듈
<pre>
var part모듈 = require('part모듈');
part모듈.add(a, b);
</pre>