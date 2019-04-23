<pre>
/*
객체에서도 필요한 데이터만 뽑아서 변수로 할당할 수 있다.
    let obj = {
        name: 'godori',
        address: 'Guldari',
        age: 17
    }

    // 객체의 키 이름 값으로 새로운 변수 만들기
    let {name, age} = obj;

    // 다른 변수 이름으로 객체의 값을 할당 받기
    let {name:myName, age:myAge} = obj;

    console.log(name, age, myName, myAge); // godori, 17, godori, 17
*/

// 쿠키를 통해 나인지 식별하게 하는 방법

/*

먼저 html 파일로 로그인 파일을 같은 폴더안에 생성해준다.

const http = require('http');
const fs = require('fs');
const url = require('url');
const qs = require('querystring');

// 쿠키는 mycookie=test;year=1994처럼 문자열형식으로 오므로 
// 이를 { mycookis : 'test', year : '1994' }와 같이 객체로 바꾸는 함수이다.

출처: https://backback.tistory.com/326 [Back Ground]
const parseCookies = (cookie = '') => cookie
    .split(';')                                                                 // split은 리턴값을 배열로 반환 ["mycookie=test", "year=1994"]
    .map(v => v.split('='))                                                     // 화살표함수는 매개변수가 하나일시 소괄호 생략 가능 [["mycookie", "test"], ["year", "1994"]]
    .map(([k, ...vs]) => [k, vs.join('=')])                                     // 바디부분의 표현식이 하나라면 중괄호, return도 생략가능 (중괄호를 생략하면 리턴도 생략해야한다.)
    .reduce((acc, [k, v]) => { 
        acc[k.trim()] = decodeURLComponent(v);
        return acc; }, {});


// 주소가 ./login으로 시작할 경우와 /로 시작할 경우의 2가지 경우에 대해서 

http.createServer((req, res) => {
                  const cookies = parseCookies(req.headers.cookie);
                  if (req.url.startsWith('./login')) {                          // 주소가 /login으로 시작할 경우, url과 querystring 모듈로 각각 주소와 주소에 딸려오는 query를 분석

// url주소를 url.parse로 객체속성으로 분류하고 객체에 할당 * var ~~ = url.parse(~~~~)
// -> 파싱된 것에서 query부분을 querystring.parse로 다시 분류하여 객체에 할당 * var ~~ = querystring.parse(~~~~)

                      const {query} = url.parse(req.url);                      
                      const {name} = qs.parse(query);                           // url의 쿼리부분을 자바스크립트 객체로 분해
                      const expires = new Date();
                      expires.setMinutes(expires.getMinutes() + 5);             // 쿠키의 만료시간은 5분뒤로 설정
                      res.writeHead(302, {                                      // 302응답코드 + 리다이렉트주소 + 쿠키를 헤더에 집어넣는다. 브라우저는 
                          Location:'/',                                         // 이 응답코드를 보고 페이지를 해당주소로 리다이렉트한다.
                          'Set-Cookie' : 'name = ${encodeURLComponent(name)}; Expires = ${expires.toGMTString()}; HttpOnly; path=/',// 헤더에 한글설정이 안되므로 name변수를 encodeURLCompnent 메서드로 인코딩함
                      });
                      res.end();
                  }else if (cookies.name) {                                     // 주소가 /로 시작할 경우 등 /login으로 시작하는 이외의 경우, 쿠키가 있는지 먼저 확인
                      res.writeHead(200, {'Content-Type':'text/html:charset = utf-8'}); // 아래라인의 한글 인코딩 문제 해결을 위해 Content-Type를 설정하여 인코딩 명시
                      res.end('${cookies.name}님 안녕하세요');                    // 쿠키가 있다면 로그인한 상태로 간주하여 인사말을 보냄
                  }else{                                                        // 쿠키가 없다면 로그인 할 수 있는 페이지를 보내줌 (server4.html)
                      fs.readFile('./server4.html', (err, data) => {
                          if (err) {
                              throw err;
                          }res.end(data);   
                      });
                  }                    
}).listen(8083, () => {
    console.log('8083번 포트에서 서버 대기중입니다.');
});

</pre>
