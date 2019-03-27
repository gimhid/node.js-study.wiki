## 콜백함수

<pre>

// 함수 정의
// 1. add()함수에 익명의 함수를 파라미터로 전달해서 비동기화 처리하는 방법
function add(a, b, callback) {
    var result = a + b;
    callback(result);

// 2. add()함수 내부에 함수를 생성하여 결과값을 리턴받는 방법
    var count = 0;
    var history = function () {
        count++;                                                    // count++가 윗윗줄의 var count = 0에 원래 영향 못미쳐야 하지만, 클로져로 인해 변경가능 (콜백?)
        return count + ' : ' + a+ ' + ' + b + ' = ' + result;     
    };
    return history;
}

// 함수를 add_history변수에 할당, 이때 함수에 파라미터를 전달하고 함수호출 (뒤에 ();를 붙여서)
// 파라미터가 정의된 순간, 위에서 대기하고 있던 callback(result)가 실행된다.
// callback함수 밑의 라인도 실행되어 history가 반환된다.
var add_history = add (10, 10, function(result) {
    console.log('파라미터로 전달된 콜백함수 호출됨');
    console.log('더하기 (10, 10의) 결과 : %d', result);
});

// add_history에는 add함수의 return값인 history함수가 할당되었음

// add_history를 호출한다. add_history가 참조하고 있는 history함수가 호출된다.                                                      
console.log('결과값으로 받은 함수 실행 결과 : ' + add_history()); 
console.log('결과값으로 받은 함수 실행 결과 : ' + add_history());
console.log('결과값으로 받은 함수 실행 결과 : ' + add_history());
</pre>