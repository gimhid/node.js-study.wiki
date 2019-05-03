<pre>
/* 
* use()메서드에 코드를 직접 넣어 미들웨어를 만들어 사용하는 것이 번거로울 수 있음
* 익스프레스에서는 다양한 미들웨어를 제공
*/

// static 미들웨어 : 특정 폴더의 파일들을 클라이언트가 특정 패스로 접근할 수 있게 만들어줌 (npm으로 설치가 필요한 외장모듈임)

// 예를들어 [public]폴더 안에 있는 모든 파일을 웹서버가 루트 패스로 접근할 수 있게 만들고 싶다면

var static = require('serve-static');
...
app.use('/public', static(path.join(__dirname, 'public'))); // public 폴더 안에 있는 파일들을 클라이언트에서 바로 접근할 수 있게됨
                                                            // 첫번째 파라미터=요청패스, 두번째 파라미터=static()함수로 특정폴더를 지정
                                                            // 이를 통해 요청패스와 특정폴더가 서로 연결됨 (매핑) 
                                                            // 클라이언트가 /public 요청패스로 public폴더에 접근가능
/*
ExpressExample/public/index.html        =>  http://localhost:3000/public/index.html 
ExpressExample/public/images/house.png  =>  http://localhost:3000/public/house.png
ExpressExample/public/js/main.js        =>  http://localhost:3000/public/main.js
ExpressExample/public/css/style.css     =>  http://localhost:3000/public/style.css
*/


// 만약 ExpressExample 프로젝트 안의 [public/images] 폴더에 들어있는 house.png 이미지 파일을 브라우저에서 보기 위해서는 app.js 파일 안에서 다음과 같이 응답을 보내면 된다.
res.end("*img src ='public/image/house.png' width='50%'*");


// [public] 폴더 안에 있는 파일을 사이트의 /public 패스로 접근하도록 만들고 싶다면 static()메소드를 호출 할때 다음과 같이 패스를 지정
app.use('/public', static(path.join(__dirname, 'public')));
</pre>