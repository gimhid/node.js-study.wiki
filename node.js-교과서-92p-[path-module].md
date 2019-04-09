<pre>
'use strict'

// path 모듈 
// 전반적으로 전부다 중요
// - 폴더와 파일의 경로를 조작하기 위한 모듈
// - 운영체제별로 경로 구분자가 다르기 때문에 필요함
// - 운영체제는 Windows타입과 POSIX타입으로 구분됨
//  * Windows타입 : 원화표시로 구분
//  * POSIX타입   : / 로 구분
//  * POSIX타입은 유닉스 기반 운영체제들로, macOS와 리눅스가 해당

 



// path.js -----------------------------------------------

const path = require('path');

const string = __filename;                                  // 현재파일의 경로와 파일명, 확장자를 string 파일에 할당   
console.log(string);
console.log('path.sep:', path.sep);                         // 경로 구분자를 반환 (windows = 원화표시, posix는 /)
console.log('path.delimiter:', path.delimiter);             // 환경변수 구분자 windows는 ;, posix는 :
                                                            // process.env.PATH를 입력하면 여러 개의 경로가 이 구분자로 구분되어 있음

console.log('-------------------------------------------');
console.log('path.dirname():', path.dirname(string));       // 파일이 위치한 폴더 경로(파일명 바로 위까지) - path.dirname(경로)   
console.log('path.extname():', path.extname(string));       // 파일의 확장자 - path.extname(경로)
console.log('path.basename():', path.basename(string));     // 확장자를 포함한 파일의 이름, 파일의 이름만 표시하고 싶다면 두번째 인자로 파일의 확장자를 넣어주면 됨 - path.basename(경로, 확장자)
console.log('path.basename():', path.basename(string, path.extname(string)));

console.log('-------------------------------------------');
console.log('path.parse():', path.parse(string));           // 파일의 경로를 root, dir, base, ext, name으로 분리하여 객체로 반환
console.log('path.format():', path.format({dir: 'C:\\Users\\soonn\\Desktop\\Node.js 교과서', name:'path module', ext:'.js'})); // /를 두개씩 써줘서 혼동 방지
                                                            // path.parse()한 객체를 파일경로로 합침 - path.format(객체)

console.log('--------------------------------------------');
console.log('path.isAbsolute():', path.isAbsolute('C:\\')); // 파일의 경로가 절대경로인지 상대경로인지 true나 false로 반환 - path.isAbsolute(경로)
console.log('path.isAbsolute():', path.isAbsolute('.\home'));
// 절대경로 : 루트폴더(windows의 C:\ 등)나 노드 프로세스가 실행되는 위치가 기준이 된다. 
// 상대경로 : 현재파일이 기준 (현재파일과 같은 경로면 .  상위경로면 ..)
// 예   시 : C:\users\zeroch\path.js  => 저기서 C:\를 가리키고 싶다면 절대경로는 그냥 C:\를 입력하면 됨, 상대경로로는 ..\..을 해줘야 두번 상위로 올라가서 가리킴


console.log('-------------------------------------------');
console.log('path.relative():', path.relative('C:\\Users\\soonn\\Desktop\\Node.js 교과서', 'C:\\'));
                                                            // 경로를 두개 넣으면 첫번째 경로에서 두번째 경로로 가는 방법을 알려줌
console.log('path.join():', path.join(__dirname, '..'));                                       // 여러 인자를 넣으면 하나의 경로로 합쳐줌, 상대경로인 ..(부모디렉터리)와 .(현위치)도 알아서 처리해줌 - path.relative(경로, ...)
                              // C:\Users\soonn\Desktop (알아서 합쳐 한 경로 위로 올려줌)
console.log('path.resolve():', path.resolve(__dirname, '..', 'users', '/soonn'));                                   // path.join()과 비슷하나 차이점 있음 - path.resolve(경로, ...)

// path.join()과 path.resolve()

// path.join()은 /를 만나면 상대경로로 처리
// path.join('/a', '/b' , 'c');   =>   /a/b/c/

// path.resolve()는 /를 만나면 절대경로로 인식해서 무시 (대체로 맨 윗 경로는 무시하는듯)
// path.resolve('/a', '/b', 'c'); =>   /b/c


// Window에서 POSIX 스타일 path를 사용할 때가 있고 그 반대도 있다.
// 이 경우
// windows에서는 path.posix.sep나 path.posix.join()같이 사용
// POSIX에서는 path.win32.sep나 path.win32.join()을 사용
</pre>