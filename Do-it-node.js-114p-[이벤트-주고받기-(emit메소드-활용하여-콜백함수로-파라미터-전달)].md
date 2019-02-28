<pre>
"use strict"
//process객체 : node.js에서 언제든 사용가능한 객체, EventEmitter를 기본으로 상속받음 (on, emit 메소드 사용가능)
//emit(a,b) 메소드 : a 이벤트가 발생하면, b를 process.on 콜백함수의 파라미터로 전달함

process.on('tick', function(count) {                     // process객체에서 on()메소드를 호출하면서 이벤트이름을 tick으로 등록 -> tick 프로세스가 언제 끝나는지 알 수 있다.
    console.log('tick 이벤트 발생함 : %s', count);         // tick 이벤트가 발생하면 뒤에 있는 function(count)가 콜백함수로 호출됨, tick 이벤트는 아래의 process.emit에서 정의.실행
});

setTimeout(function(){                                   // setTimeout -> 2000밀리세컨 후에 앞에 파라미터 실행
    console.log('2초 후에 tick 이벤트 전달 시도함.')
    process.emit('tick', '2');                           // process.emit 메소드를 호출하면서 tick 이벤트를 프로세스로 전달, 위에 process.on 메소드에서는 tick 이벤트를 등록하였음 
    }, 2000);                                            // tick 이벤트가 발생하면 그 뒤에 나오는 process.on 메소드에서 정했던 콜백함수가 실행됨
                                                         // 즉, process.emit 메소드에서 tick 이벤트가 발생되면, 2가 process.on 메소드의 콜백함수 파라미터로 들어가게 됨!!!!!!!!! 

</pre>