<pre>
'use strict'
var util = require('util');                             // util 모듈 불러오기
var EventEmitter = require('events').EventEmitter;      // EventEmitter는 events 모듈안에 정의되어 있음, 모듈을 불러와서
                                                        // 모듈안의 EventEmitter 메소드를 참조하여 EventEmitter객체에 할당함 (밑에서 inherits메소드를 통해 Calc가 on, emit메소드를 사용가능하게 해줌)
var Calc = function() {
    var self = this;    
    this.on('stop', function() {                        // stop 이벤트가 전달되면 콜백함수 실행
        console.log('Calc에 stop event 전달됨.');
    });
};

// 함수 등 객체가 on, emit 등의 이벤트 처리를 하게 하기 위해서는 EventEmitter를 상속받아야 한다. 
util.inherits(Calc, EventEmitter);                      // Calc 객체가 on, emit 등 이벤트처리를 할 수 있도록 EventEmitter를 상속하게 해줌  (inherits도 util 모듈에 포함)

Calc.prototype.add = function (a, b) {                  // 인스턴스 객체에서도 계산기능을 쓸수 있게 프로토타입에 메소드 설정
    return a + b;
}

module.exports = Calc;                                  // 모듈을 불러들이는 쪽에서 Calc 객체를 참조할 수 있도록 Calc 객체를 지정 (모듈파일명 calc3)
module.exports.title = 'calculator';                    // 추가적으로 title 속성을 만들어서 calculator로 이름 지어줌

</pre>