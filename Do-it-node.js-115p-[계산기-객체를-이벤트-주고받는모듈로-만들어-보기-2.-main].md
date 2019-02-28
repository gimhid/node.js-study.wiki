<pre>
"use strict"
var Calc = require('./calc3');                  // calc3 모듈 불러오면서 Calc 객체를 변수로 사용가능

var calc = new Calc();                          // 인스턴스 객체 만들기
calc.emit('stop');                              // emit 메소드를 호출하여 stop 이벤트를 전달

console.log(Calc.title + '에 stop 이벤트 전달함')
</pre>