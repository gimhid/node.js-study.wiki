<pre>
"use strict"

// 버퍼 객체를 만드는 두 가지 방법 유의

// 버퍼 객체를 크기만 지정하여 만든 후 문자열을 씁니다.
var output = '안녕!';
var buffer1 = new Buffer(10);                                       // 빈 버퍼 객체를 만들고 그 크기만 지정
var len = buffer1.write(output, 'utf8');                            // buffer.write() 메소드를 이용해서 문자열을 넣음 - 여분의 공간은 그대로 버퍼에 남아있음  
console.log('첫 번째 버퍼의 문자열 : %s', buffer1.toString());         // 버퍼 객체를 string으로 바꿔서 출력 (buffer은 본래 바이너리 형태여서 출력하려면 바꿔주는듯)

// 버퍼 객체를 문자열을 이용해 만듭니다.
var buffer2 = new Buffer('안녕 2!', 'utf8');                         // 버퍼 객체를 만들면서 문자열을 넣음
console.log('두 번째 버퍼의 문자열 : %s', buffer2.toString());

// 버퍼 객체에 들어 있는 문자열 데이터를 문자열 변수로 만듭니다.
var byteLen = Buffer.byteLength(output);                            // output 버퍼 객체의 바이트길이를 byteLen변수에 저장
var str1 = buffer1.toString('utf8', 0, byteLen);                    // buffer1의 내용을 문자열로 변환 (index 0부터 끝까지)
var str2 = buffer2.toString('utf8');                                // buffer2의 내용을 문자열로 변환 (?)

// 첫 번째 버퍼 객체의 문자열을 두 번째 버퍼 객체로 복사합니다.
buffer1.copy(buffer2, 0, 0, len);                                   // buffer1의 문자열을 buffer2로 복사, (index 0부터, buffer2에 복사할 지점=0, buffer1 가져올 시작지점=0, buffer1 가져올 종료지점=len(길이만큼))
console.log('두 번째 버퍼에 복사한 후의 문자열 : %s', buffer2.toString('utf8')); // 안녕!2!를 반환

// 두 개의 버퍼를 붙여줍니다.
var buffer3 = Buffer.concat([buffer1, buffer2]);                    // buffer1과 buffer2를 합쳐서 새로운 버퍼를 만들때 -> Buffer.concat([]) - 소괄호안에 array 
console.log('두 개의 버퍼를 붙인 후의 문자열 : %s', buffer3.toString('utf8'));
</pre>