# FormData
* HTML form 태그의 데이터를 동적으로 제어할 수 있는 기능
* 주로 AJAX와 함께 사용됨
<pre>
var formData = new FormData();                 // 먼저 FormData 생성자로 formData 객체를 만듬
formData.append('name', 'zerocho');            // 키 'name'에 값 'zerocho'를 추가
formData.append('item', 'orange');
fonrData.append('item', 'melon');
formData.has('item');                          // formData.has : 주어진 키에 해당하는 값이 있는지 여부 반환
formData.has('money);
formData.get('item');                          // formData.get : 주어진 키에 해당하는 값 [하나]를 가져옴
formData.getAll('item');                       // formData.getAll : 주어진 키에 해당하는 [모든 값]을 가져옴
formData.append('test', ['hi', 'zero']);
formData.get('test');                          // hi, zero
formData.delete('test');                       // formData.delete : 키를 제거
formData.get('test');
formData.set('item', 'apple');                 // formData.set : 현재 키의 값을 수정
formData.getAll('item');


// 이제 AJAX로 폼데이터를 서버로 보내줌
var xhr = new XMLHttpRequest();
var formData = new FormData();
formData.append('name', 'zerocho');
formData.append('birth', 1994);
xhr.onreadystatechange = function() {
    if (xhr.readyState = xhr.DONE) {
        if (xhr.status === 200 || xhr.status === 201) {
            console.log(xhr.responseText);
        }else{
            console.error(xhr.responseText);}
    }
};

xhr.open('POST', 'http://www,zerocho.com/api/post/formdata');
xhr.send(formData);                                          // send메서드에 데이터를 넣어 폼데이터 객체 전송
</pre>
# encodeURIComponent, decodeURIComponent
* AJAX 요청을 보낼 때 'http://localhost:8003/search/노드' 처럼 주소에 한글이 들어가는 경우가 있음
* 서버가 한글주소를 이해하지 못할 경우, encodeURIComponent 메서드를 사용
* encodeURIComponent 메서드는 window 객체의 메서드임
* 한글주소 부분을 encodeURIComponent 메서드로 감싸주면된다.

<pre>
var xhr = new XMLHttpRequest();
xhr.onreadystatechange = function() {                     // 요청에 대한 콜백
    if (xhr.readyState === xhr.DONE) {                    // 요청이 완료되면
        if (xhr.status === 200 || xhr.status === 201) {   // 응답코드가 200이거나 201이면
            console.log(xhr.responseText)                 // 서버에서 보내주는 값
        }else{
            console.error(xhr.responseText);
        }
    }
};

xhr.open('GET', 'https://www.zerocho.com/api/search/' + encodeURIComponent('노드'));  // 한글주소 인코딩 후 전송 (노드가 '%EB%85%B8%EB%93%9C'로 변환됨)
xhr.send();                                               // 요청 전송

// 이후 받는 쪽에서는 decodeURIComponent를 사용하면 된다. 
// decodeURIComponent('%EB%85%B8%EB%93%9C')               // = 노드

</pre>




