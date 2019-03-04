<pre>
"use strict"
var Calc = require('./calc3');                  // calc3 모듈 불러옴, 이제 모듈에 있던 Calc 객체(함수)를 변수로 사용가능

var calc = new Calc();                          // 인스턴스 객체 만들기
calc.emit('stop');                              // emit 메소드를 호출하여 stop 이벤트를 전달

console.log(Calc.title + '에 stop 이벤트 전달함')
</pre>