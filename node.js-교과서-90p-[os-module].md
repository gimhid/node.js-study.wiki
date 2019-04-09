* os 모듈은 주로 컴퓨터 내부자원에 빈번하게 접근하는 경우 사용, 일반적인 웹서비스에서는 사용빈도가 높지 않으나
운영체제별로 다른 서비스를 제공하고 싶을때 유용
<pre>
'use strict'

const os = require('os');

console.log('운영체제 정보--------------------------------------');
console.log('os.arch()', os.arch());                // 프로세서 아키텍처 정보 (arm, ia32 등의 값일 수도 있다.) (process.platform과 동일)
console.log('os.platform():', os.platform());       // 운영체제 플랫폼 종류(process.platform과 동일)
console.log('os.type():', os.type());               // 운영체제의 종류
console.log('os.uptime():', os.uptime());           // 운영체제 부팅 후 흐른 시간(초) / process.uptime() 은 노드의 실행시간
console.log('os.hostname():', os.hostname());       // 컴퓨터 이름
console.log('os.release():', os.release());         // 운영체제 버전

console.log('경로---------------------------------------------');
console.log('os.homedir():', os.homedir());         // 홈 디렉터리의 경로
console.log('os.tmpdir():', os.tmpdir());           // 임시파일 저장경로

console.log('cpu 정보-----------------------------------------');
console.log('os.cpus():', os.cpus());               // 컴퓨터의 코어 정보를 보여줌
console.log('os.cpus().length:', os.cpus().length); // 코어의 개수가 숫자로 나옴 (노드는 싱글스레드라 코어를 하나만 사용)

console.log('메모리 정보---------------------------------------');
console.log('os.freemem():', os.freemem());         // 사용가능한 메모리 용량
console.log('os.totalmem():', os.totalmem());       // 전체 메모리 용량

console.log('os.constants:', os.constants);         // 에러, 신호 관련 정보 (에러 발생시 EADDRINUSE, ECONNRESET 등 코드 보여줌)
</pre>