* FormData : HTML form 태그의 데이터를 동적으로 제어할 수 있는 기능, 주로 AJAX와 함께 사용됨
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
xhr.send(formData);                                                     // send메서드에 데이터를 넣어 폼데이터 객체 전송


