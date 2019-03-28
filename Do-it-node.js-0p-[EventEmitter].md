* node.js에는 Event라는 내장 모듈이 있어 사용자 자신의 이벤트를 생성, 실행 및 수신 할 수 있다.
* 모든 이벤트 속성 및 메서드는 EventEmitter객체의 인스턴스임. 
* 이벤트를 처리하는 함수 -> 이벤트핸들러
* EventEmitter객체를 사용하여 이벤트 핸들러를 이벤트에 할당 할 수 있다. 
* 아래의 예제에서는 scream이벤트가 발생했을 때 실행될 함수를 만들었습니다. 이벤트를 발생시키려면 emit()메소드를 사용합니다.
<pre>
var events = require('events');
var eventEmitter = new events.EventEmitter();      // 새로운 EventEmitter의 인스턴스를 생성

var myEventHandler = function () {                 // Create an event handler:
  console.log('I hear a scream!');
}
eventEmitter.on('scream', myEventHandler);         // Assign the event handler to an event:
eventEmitter.emit('scream');                       // Fire the 'scream' event:

/* node.js 발생하는 require 등의 이벤트도 전부 이렇게 내부적으로 발생하는 듯 */
</pre>