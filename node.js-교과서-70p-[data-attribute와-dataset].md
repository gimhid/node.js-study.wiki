* 노드를 웹 서버로 사용하는 경우, 클라이언트(프론트엔드)와 빈번하게 데이터를 주고받게 됨
* 이때 서버에서 보내준 데이터를 프론트엔드 어디에 넣어야 할지가 관건
* 보안(비밀번호 등) 데이터는 내려보내지 않는다.
* 보안과 관련 없는 데이터 들은 자유롭게 프론트엔드로 보내도 된다.
## data attribute
* 데이터는 자바스크립트 변수에 저장해도 된다.
* 다만 HTML5에도 HTML과 관련된 데이터를 저장하는 공식적인 방법이 있다. -> data attribute
* 자주 사용하므로 기억해둘것
<pre>
ul
li data-id='1' data-user-job="programmer'>Zero</li
li data-id='2' data-user-job="designer">Nero</li
li data-id='3' data-user-job="programmer">Hero</li
li data-id='4' data-user-job="ceo">Kero</li
/ul>

script>
console.log(document.querySelector('li').dataset);            // dataset 속성을 통해 첫번째 li 태그의 data attribute에 접근하고 있음
/script>

// 위와같이 HTML 태그의 속성으로 data-로 시작하는 것들을 넣어준다. 
// 이것들이 data attribute임
// data-id와 data-user-job 주었음
// 화면에 나타나지는 않지만 웹 애플리케이션 구동에 필요한 데이터들임, 나중에 이 데이터들을 사용해 서버에 요청을 보냄
</pre>
* data attribute의 장점은 자바스크립트로 쉽게 접근할 수 있다는 점임
* 단 data attribute 이름이 조금씩 변경되었음. (data- 접두어는 사라지고 -뒤에 위치한 글자는 대문자가 됨)
* data-id = id / data-user-job = userJob
* dataset에 데이터를 넣어도 HTML 태그에 반영됨
* dataset.monthSalary = 10000;을 넣으면 data-month-salary='10000'이라는 속성이 생김




