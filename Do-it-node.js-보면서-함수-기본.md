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