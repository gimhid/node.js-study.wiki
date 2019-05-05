<pre>
/*

// 라우터 미들웨어 사용하기

// use() 메서드만을 사용하면 로그인 뿐 아니마 다른 어떤 요청이 들어와도 모두 use()메서드로 설정한 미들웨어를 전부 거치게 되기때문에 요청 url을 일일이 확인해야 하는 번거로움이 있다.
// 요청 url을 일일이 확인해야 하는 문제를 해결하기 위해 라우터 미들웨어가 사용됨
// 라우터 미들웨어는 익스프레스에 포함되어있음, 사용자가 요청한 기능이 무엇인지 요청패스를 기준으로 구별함
// 라우터 미들웨어를 사용하려면 
// 1.익스프레스 객체에서 라우터 객체를 참조, 
// 2.라우팅 함수를 등록 
// 3.app객체에 설정함

var router = epress.Router();               // 1.라우터 객체 참조
router.route('/process/login').get(...);    // 2.라우터 함수 등록 (요청패스로 접근시 ... 부분에 실행될 함수를 등록)
router.route('/process/login').post(...);   
app.use('/', router);                       // 3.라우터 객체를 app 객체에 등록


- 요청패스를 라우터 객체에 등록할 때 사용하는 메소드 (라우터 미들웨어를 사용하면 app객체에 추가되는 메소드)

get(callback) : GET 방식으로 특정 패스 요청이 발생했을때 사용할 콜백함수 지정
post(callback) : POST 방식으로 특정 패스 요청이 발생했을때 사용할 콜백함수 지정
put(callback) : PUT 방식으로 특정 패스 요청이 발생했을때 사용할 콜백함수 지정
delete(callback) : DELETE 방식으로 특정 패스 요청이 발생했을때 사용할 콜백함수 지정
all(callback) : 모든 요청 방식을 처리하며 특정 패스 요청이 발생했을때 사용할 콜백함수 지정                                                      

*/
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


router.route('/process/login').post(function (req, res) {
    console.log('/process/login 처리함');
    
    var paramId = req.body.id || req.query.id;      // 클라이언트에서 POST방식, GET방식으로 요청할 경우를 전부 고려해서 검사
    var paramPassword = req.body.password || req.query.password;
    
    res.writeHead('200', {'Content-Type' : 'text/html ; charset=utf8'});
    res.write('*h1*Express 서버에서 응답한 결과입니다*/h1*');
    res.write('*div**p*Param id : ' + paramId + '*/p**/div*');
    res.write('*div**p*Param password : ' + paramPassword + '*/p**/div*');
    res.write("*br**br**a href = '/login2.html'*로그인 페이지로 돌아가기*/a*");
    res.end();
});


app.use('/', router);

// 이제 웹서버가 클라이언트 요청을 기다리도록 파일을 실행해보자

http.createServer(app).listen(3000, function() {
    console.log('Express서버가 3000번 포트에서 시작됨.')
});


// login2.html파일에서 form태그를 설정, *form method='post', action='/process/login'*  => post방식에 /process/login 패스로 요청하도록 설정
// 이후 http://localhost:3000/login2으로 들어가서 아이디와 패스워드를 입력해주면? => localhost:3000/process/login 주소로 응답화면이 뜬다.

// 원리
// login2.html 파일을 통해 클라이언트가 요청하는 패스=/process/login, 데이터를 서버로 보내는 방식=post
// app.use()로 라우터를 등록하면 app객체에서 get(), post() 메소드를 사용할 수 있다.
// router.route('/process/login').post(callback); 으로 요청패스 라우팅 등록
// 이후, 클라이언트에서 /process/login 패스로 요청이 들어오면 이 라우팅 정보에 따라 callback이 실행됨

</pre>
