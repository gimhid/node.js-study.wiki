<pre>
var result = 0;
console.time('duration_sum'); // 시간 측정 시작 지점

for (var i = 1 ; i <= 1000 ; i++) {
    result += i;
}

console.timeEnd('duration_sum'); // 시간 측정 종료 지점
console.log('1부터 1000까지 더한 결과물 : &d', result);

console.log('현재 실행한 파일의 이름 확인 : %s', __filename);
console.log('현재 실행한 파일의 패스 : %s', __dirname);

</pre>