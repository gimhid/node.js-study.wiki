# 함수호출하는 방법 4가지
* 함수가 저장된 변수 뒤에 ()를 붙여서 호출 
<pre>
var add_history = add (10, 10, function(result) {~~~~})
add_history();
</pre>
* 메서드일 경우, 메서드 뒤에 ()를 붙여서 호출
<pre>
res.on(~~)
</pre>

* 함수의 참조를 저장한(함수를 저장한) 변수앞에 new 키워드를 추가하면 함수가 생성자로 동작 [생성자 호출]
<pre>
var aaaa = new hamsu();
</pre>
* call, apply 활용<br><br><br><br>

<pre>
var sayHello = function() {
   text("Halllllllo!", random(200), random(200));
};
</pre>
함수를 선언하기만 해서는 아무 일도 일어나지 않습니다. <br>
함수 안의 코드가 실행되기 위해서는 함수를 "호출" 해야 하는데, 함수 이름 뒤에 소괄호를 붙여줍니다. <br>

<pre>
sayHello();
</pre>
이렇게 하고 나면 필요할 때, 원하는 만큼 함수를 호출할 수 있습니다.
<pre>
sayHello();
sayHello();
sayHello();
</pre>