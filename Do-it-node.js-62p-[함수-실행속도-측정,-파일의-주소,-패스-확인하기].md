<pre>
var result = 0;
console.time('duration_sum'); // 시간 측정 시작지점 설정 (문자열로 이름을 붙여 구별) 

for (var i = 1 ; i <= 1000 ; i++) { // 실행속도를 측정할 코드
    result += i;
}

console.timeEnd('duration_sum'); // 시간 측정 종료지점 설정 (문자열로 구별)
console.log('1부터 1000까지 더한 결과물 : &d', result);

console.log('현재 실행한 파일의 이름 확인 : %s', __filename);
console.log('현재 실행한 파일의 패스 : %s', __dirname);


// 여기서 __filename , __dirname 은 전역변수
</pre>