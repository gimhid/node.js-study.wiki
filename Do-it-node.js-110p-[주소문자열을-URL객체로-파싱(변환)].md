<pre>
"use strict"
// url모듈 설명 참고 : https://blog.naver.com/pjok1122/221522864528

//정리하면 url주소를 url.parse로 객체속성으로 분류하고 객체에 할당 * var ~~ = url.parse(~~~~)
// -> 파싱된 것에서 query부분을 querystring.parse로 다시 분류하여 객체에 할당 * var ~~ = querystring.parse(~~~~)

// url.parse() : 주소 문자열을 [URL객체]로 변환
// url.format() : URL객체를 [주소 문자열]로 변환


//가장 먼저 require()메소드를 이용해서 url모듈을 로드
var url = require('url');

//주소 문자열을 url 객체로 만들기, 각각의 문자열들은 그에 해당하는 url 객체의 속성으로 들어간다
var curURL = url.parse('https://search.naver.com/search.naver?sm=top_hty&fbm=0&ie=utf8&query=steve+jobs');

//URL 객체를 주소 문자열로 만들기
var curStr = url.format(curURL);                    
console.log('주소 문자열 : %s', curStr);
console.dir(curURL);



//분류된 url 객체 중 query속성에는 여러개의 요청 파라미터가 포함된다. 웹서버에서는 query 속성안에 있는 문자열을 다시 각각의 파라미터로 구분해야한다.   
//요청 파라미터 구분하기

//먼저 querystring 모듈을 로드
var querystring = require('querystring');
var param = querystring.parse(curURL.query); // 파싱된 curURL 객체의 속성들 중 query속성에 있는 문자열만 파싱하여 다시 분류
                                             // query : sm=top_hty&fbm=0&ie=utf8&query=steve+jobs
console.dir(param);
console.log('요청 파라미터 중 query의 값 : %s', param.query);
console.log('원본 요청 파라미터 : %s', querystring.stringify(param)); //두번 파싱한 결과물을 다시 합쳐서 문자열로 변환

</pre>