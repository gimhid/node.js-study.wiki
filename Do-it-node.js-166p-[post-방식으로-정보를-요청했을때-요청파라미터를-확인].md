<pre>
// post 방식으로 정보를 요청했을때 요청파라미터를 확인

var express = require('express');
var http = require('http');
var path = require('path');

var bodyParser = require('body-parser');            // npm으로 설치해야 함
var static = require('serve-static'); 

// 익스프레스 객체 생성
var app = express();

// 기본속성 설정
app.set('port', process.env.PORT || 3000);



// body-parser를 사용해 applicatioon/x-www-form-urlencoded 파싱
app.use(bodyParser.urlencoded({extended:false}));   // bodyParser.urlencoded() 메소드를 호출하면서 미들웨어를 설정 
                                                    // 이를통해 applicaton/x-www-form-urlencoded 형식으로 전달된 요청 파라미터를 파싱할 수 있음. (일반적인 요청파라미터의 형식임)

// body-parser를 사용해 application/json 파싱
app.use(bodyParser.json());                         // 이를통해 json형식으로 전달된 요청파라미터를 파싱할 수 있음


// 위처럼 설정 하면 사용자 요청을 처리하는 미들웨어 안에서 요청객체의 body 객체 안에 요청파라미터가 들어감
// 그러면 다음 코드를 사용해 요청 파라미터를 참조할 수 있다. - var paramId = req.body.id;

app.use(static(path.join(__dirname, 'public')));    // 책에 잘못쓰여있음, 이게 맞음 (http://localhost:3000/login.html로 접근하려면
// app.use('/public', static(path.join(__dirname, 'public')));    // 이렇게 쓰면 http://localhost:3000/public/loging.html주소에서 public폴더에 있는 파일로 접근가능
                                                                  // '/public'은 접근을 설정할 경로임    


// 미들웨어에서 파라미터 확인
app.use(function(req, res, next) {
    console.log('첫번째 미들웨어에서 요청을 처리함');
    
    var paramId = req.body.id || req.query.id;      // 클라이언트에서 POST방식, GET방식으로 요청할 경우를 전부 고려해서 검사
    var paramPassword = req.body.password || req.query.password;
    
    res.writeHead('200', {'Content-Type' : 'text/html ; charset=utf8'});
    res.write('*h1*Express 서버에서 응답한 결과입니다*/h1*');
    res.write('*div**p*Param id : ' + paramId + '*/p**/div*');
    res.write('*div**p*Param password : ' + paramPassword + '*/p**/div*');
    res.end();
});

// 이제 웹서버가 클라이언트 요청을 기다리도록 파일을 실행해보자

http.createServer(app).listen(3000, function() {
    console.log('Express서버가 3000번 포트에서 시작됨.')
});
</pre>
