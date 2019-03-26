# 함수 호출 방법 중 유의
* 변수이름 = 함수이름 (arg1, arg2, ..., argn);    // 함수 호출, 리턴값을 변수에 할당받음
* 함수이름 (arg1, arg2, ..., argn);              // 함수 호출, 리턴값을 받지 않음
<pre>
"use strict"

// 콜백함수 설정 방법(2) ----- 함수 안에서 값을 반환할때 새로운 함수를 만들어 반환 


function add(a, b, callback) {
    var result = a + b;                                             // a와 b의 합을 result 변수에 할당한다
    callback(result);                                               // result를 callback함수에 파라미터로 넣어 실행한다. ()소괄호 있으므로 실행됨


    var history = function () {                                     // add()함수 안에서 새로운 익명함수를 리터럴방식으로 만듬 
        return a+ ' + ' + b + ' = ' + result;                       // history가 호출되면 a + b = result를 리턴
    };
    return history;                                                 // history 함수를 반환, 다만 함수가 호출되지는 않았음 ()소괄호 없으므로
    
}

var add_history = add (10, 10, function(result)     {               // add()함수에 파라미터를 넣어서 호출하고 리턴값 받음, return값인 history를 add_history 변수에 할당함
    console.log('파라미터로 전달된 콜백함수 호출됨');
    console.log('더하기 (10, 10의) 결과 : %d', result);               // 파라미터가 정해지고 변수에 할당되었으므로, 7번 라인에서 callback함수가 실행이 됨, 그리고 history함수를 반환
});                                           


// 이 시점에서 add_history 는 function history임


console.log(add_history);                                           // add_history = history
console.log('결과값으로 받은 함수 실행 결과 : ' + add_history());       // add_history함수 호출됨 -> history호출됨 -> history 호출시 리턴값  a+ ' + ' + b + ' = ' + result;
console.log(typeof(add_history));
</pre>