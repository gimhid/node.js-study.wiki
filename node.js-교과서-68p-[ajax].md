* ajax는 비동기적 웹서비스를 개발하기 위한 기법
* 페이지 이동 없이 서버에 요청을 보내고 응답을 받는 기술
* ajax 요청은 주로 jQuery나 axios 같은 라이브러리를 이용, 다만 여기서는 자바스크립트 기본 방식으로 요청을 보내봄
1. xhr 객체 생성
2. xhr.open 메서드에 요청 메서드와 요청 주소를 넣고
3. xhr.send 메서드로 보낸다.

<pre>
// 자바스크립트가 기본으로 제공하는 방식으로 요청보내기

var xhr = new XMLHttpRequest();                         // 먼저 XMLHttpRequest 생성자로 xhr 객체를 생성

                                                        // xhr.onreadystatechange는 이벤트 리스너로 요청한 후 서버로부터 응답이 올때 응답을 받을 수 있다.    
xhr.onreadystatechange = function() {                   // 요청에 대한 콜백
    if (xhr.readtyState === xhr.DONE) {                 // 요청이 완료되면
        if (xhr.status === 200 || xhr.status === 201) { // 응답코드가 200이나 201이면 
            console.log(xhr.responseText);              // 서버에서 보내주는 값 (xhr.responseText에 내용이 담겨있음)
        }else{
            console.error(xhr.responseText);            // 에러를 띄움
            }
    }
};
xhr.open('GET', 'https://www.zerocho.com/api/get');     // 요청 메서드와 요청 주소를 넣고
xhr.send();                                             // send()메서드로 요청전송


// onreadystatechange 대신 onload와 onerror로 성공과 실패를 구별해도 된다.
var xhr = new XMLHttpRequest();
xhr.onload = function() {
    if (xhr.status === 200 || xhr.status === 201) {
        console.log(xhr.response.Text);
    }
};
xhr.onerror = function() {
    console.error(xhr.responseText);
};
xhr.open('GET', 'https://www.zerocho.com/api/get');
xhr.send();


// 서버로 데이터를 같이 보내는 POST 요청의 경우 -> JSON 데이터를 보냄
var xhr = new XMLHttpRequest();
var data = {name:'zerocho', birth:1994};
xhr.onreadystatechange = function() {                           // xhr.onreadystatechange는 이벤트 리스너로 요청한 후 서버로부터 응답이 올때 응답을 받을 수 있다.
    if (xhr.readyState === xhr.DONE) {                          // 요청이 완료되면
        if(xhr.status === 200 || xhr.status === 201) {
            console.log(xhr.responseText);
        }else{
            console.error(xhr.responseText);
        }
    }
};
xhr.open('POST', 'https://www.zerocho.com/api/post/json');
xhr.setRequestHeader('content-Type', 'applicaton/json');        // 콘텐츠 타입을 json으로  /  헤더를 통해 서버로 보내는 콘텐츠가 json형식임을 알 수 있다. 
xhr.send(JSON.stringify(data));                                 // 데이터를 동보해 전송
                                                                // xhr.send 메서드에 데이터를 넣어 보낸다.


</pre>