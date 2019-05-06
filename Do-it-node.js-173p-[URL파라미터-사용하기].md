<pre>
// 클라이언트에서 서버로 요청할때 URL뒤에 ? 기호를 붙이면 요청 파라미터(querystring)를 추가하여 보낼 수 있다.
// 클라이언트에서 서버로 데이터를 전달할때 위 방식이 아닌 URL 파라미터를 사용하기도 한다.
// URL 파라미터는 요청 파라미터와 달리 URL주소의 일부로 들어간다.

var express = require('express');
var http = require('http');
var path = require('path');
var bodyParser = require('body-parser');            // npm으로 설치해야 함
var static = require('serve-static');               // npm으로 설치해야 함
var app = express();                                   
var router = express.Router();

// 기본속성 설정
app.set('port', process.env.PORT || 3000);

// body-parser를 사용해 applicatioon/x-www-form-urlencoded 파싱
app.use(bodyParser.urlencoded({extended:false}));   // bodyParser.urlencoded() 메소드를 호출하면서 미들웨어를 설정 
                                                    // 이를통해 applicaton/x-www-form-urlencoded 형식으로 전달된 요청 파라미터를 파싱할 수 있음. (일반으로 전달되는 요청파라미터의 형식임)

// body-parser를 사용해 application/json 파싱
app.use(bodyParser.json());                         // 이를통해 json형식으로 전달된 요청파라미터를 파싱할 수 있음


// 위처럼 설정 하면 사용자 요청을 처리하는 미들웨어 안에서 요청객체의 body 객체 안에 요청파라미터가 들어감
// 그러면 다음 코드를 사용해 요청 파라미터를 참조할 수 있다. - var paramId = req.body.id;


app.use(static(path.join(__dirname, 'public')));                  // 책에 잘못쓰여짐, 이렇게 써야 http://localhost:3000 주소에서 바로 public폴더에 있는 파일들로 접근가능
// app.use('/public', static(path.join(__dirname, 'public')));    // 이렇게 쓰면 http://localhost:3000/public/loging.html주소에서 public폴더에 있는 파일로 접근가능
                                                                  // '/public'은 접근을 설정할 경로임    


router.route('/process/login/:name').post(function (req, res) {   // app.post메소드를 호출,   '/process/login/ 뒤에 오는 값을 파라미터로 처리하겠다는 의미
    console.log('/process/login/:name 처리함');
    
    var paramName = req.params.name;                              // /process/login/ 뒤에 오는 값은 req.params 객체안에 들어감
                                                                  // 따라서 클라이언트측에서 :name으로 표시된 부분에 넣어 전달된 값은 req.params.name 속성으로 접근할 수 있다. (이를 Token이라 부름)
    var paramId = req.body.id || req.query.id;                    
    var paramPassword = req.body.password || req.query.password;
    
    res.writeHead('200', {'Content-Type' : 'text/html ; charset=utf8'});
    res.write('*h1*Express 서버에서 응답한 결과입니다*/h1*');
    res.write('*div**p*Param name : ' + paramName + '*/p**/div*');
    res.write('*div**p*Param id : ' + paramId + '*/p**/div*');
    res.write('*div**p*Param password : ' + paramPassword + '*/p**/div*');
    res.write("*br**br**a href = '/login3.html'*로그인 페이지로 돌아가기*/a*");
    res.end();
});


app.use('/', router);

// 이제 웹서버가 클라이언트 요청을 기다리도록 파일을 실행해보자

http.createServer(app).listen(3000, function() {
    console.log('Express서버가 3000번 포트에서 시작됨.')
});

// login3.html파일에서 form태그를 설정, *form method='post', action='/process/login/mike'*  => post방식에 /process/login/mike 패스로 요청하도록 설정
// 이후 html파일에서 로그인하면 mike라는 문자열이 URL파라미터로 전달된다. (즉 mike와 :name이 서로 매칭도어 처리된다.)
// 이후 http://localhost:3000/login3으로 들어가서 아이디와 패스워드를 입력해주면? => localhost:3000/process/login/mike 주소로 응답화면이 뜬다.

// 원리
// login3.html 파일을 통해 클라이언트가 요청하는 패스(/process/login/mike)와 데이터를 서버로 보내는 방식(post) 설정
// app.use()로 라우터를 등록하면 app객체에서 get(), post() 메소드를 사용할 수 있다.
// router.route('/process/login').post(callback); 으로 요청패스 라우팅 등록
// 이후, 클라이언트에서 /process/login/mike 패스로 요청이 들어오면 이 라우팅 정보에 따라 callback이 실행됨
</pre>
