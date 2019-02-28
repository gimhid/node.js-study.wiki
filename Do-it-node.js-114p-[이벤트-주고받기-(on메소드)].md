<pre>
"use strict"
//process객체 : node.js에서 언제든 사용가능한 객체, EventEmitter를 기본으로 상속받음 (on, emit 메소드 사용가능)
//on(a,b) 메소드 : 지정한 이벤트의 리스너를 추가한다 a는 이벤트 b는 리스너함수 , 리스너 함수는 객체로 전달된 이벤트를 받아 처리함

process.on('exit', function() {                     // process객체에서 on()메소드를 호출하면서 이벤트이름을 exit로 지음 -> 프로세스가 언제 끝나는지 알 수 있다.
    console.log('exit 이벤트 발생함');                // exit 이벤트가 발생하면 뒤에 있는 함수가 호출됨
});

setTimeout(function(){                              // setTimeout -> 2000밀리세컨 후에 앞에 파라미터 실행
    console.log('2초 후에 시스템 종료 시도함.')
    process.exit();                                 // exit 이벤트 발생, 리스너 함수가 호출됨
    }, 2000);


</pre>