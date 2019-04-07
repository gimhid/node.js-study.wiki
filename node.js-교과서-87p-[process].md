<pre>
'use strict'

// process 객체는 현재 실행되고 있는 노드 프로세스에 대한 정보를 담고 있다.

console.log(process.version);               // 설치된 노드의 버전
console.log(process.arch);                  // 프로세서 아키텍처 정보 (arm, ia32 등의 값일 수도 있다.)
console.log(process.platform);              // 운영체제 플랫폼 정보
console.log(process.pid);                   // 현재 프로세스의 아이디(프로세스를 여러개 가질 때 구분할 수 있다.)
console.log(process.uptime());              // 프로세스 시작 후 흐른 시간(초)
console.log(process.execPath);              // 노드의 경로
console.log(process.cwd());                 // 현재 프로세스가 실행되는 위치
console.log(process.cpuUsage());            // 현재 CPU 사용량


/*
v11.10.0
x64
win32
9048
0.102
C:\Program Files\nodejs\node.exe
C:\Users\soonn\Desktop\Node.js 교과서
{ user: 62000, system: 62000 }
*/

// 특별히 중요한 객체들

console.log(process.env);                   // 시스템의 환경 변수
// process.env는 서비스의 중요한 키를 저장하는 공간으로도 사용된다.
// 서버나 DB에 비밀번호, 각종 API의 키를 코드에 직접 입력하는 것은 위험하다. 코드 유출시, 비밀번호도 같이 유출될 수 있음
// 따라서 중요한 비밀번호는 다음과 같이 process.env 속성으로 대체한다.

const secretId = process.env.SECRET_ID;
const secretCode = process.env.SECRET_CODE;

// 이제 process.env에 직접 SECRET_ID와 SECRET_CODE를 넣어주면 된다.
// 넣는 방법은 dotenv를 사용


console.log(process.nextTick());         // 이벤트 루프가 다른 콜백함수들보다 이 콜백 함수를 우선으로 처리한다.  

setImmediate(() => {                                    
    console.log('immediate');
});

process.nextTick(() => {                                // 가장먼저 실행
    console.log('nextTick');
});

setTimeout(() => {
    console.log('timeout')
}, 0);

Promise.resolve().then(() => console.log('promise'));   // resolve된 Promise도 다른 콜백들보다 우선시 됨

// process.nextTick과 Promise를 마이크로태스크라고 구분지어 부른다.




console.log(process.exit);               // 실행중인 노드 프로세스를 종료한다.
                                         // 서버에는 쓸일이 없으나 독립적인 프로그램에서 수동으로 노드를 멈추게 하기 위해 사용

// setInterval로 반복되는 코드 멈춰보기

let i = 1;
setInterval(() => { if (i===5){
                        console.log('종료!');
                        process.exit();
                        }                    
                   cosole.log(i);
                   i += 1; }, 1000);        //  1 2 3 4 종료!

// process.exit 메서드는 인자로 코드번호를 줄 수 있다.
// 0 = 정상종료 / 1 = 비정상종료(에러발생 등)

</pre>