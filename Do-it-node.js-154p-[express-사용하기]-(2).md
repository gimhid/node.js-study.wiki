<pre>
// Express 기본 모듈 불러오기
var express = require('express')
, http = require('http');


// Express 객체 생성
var app = express();                        // express함수를 호출하여 반환된 객체 (express 서버 객체) 를 app변수에 저장

// 기본포트를 Express 객체에 속성으로 설정
app.set('port', process.env.PORT || 3000);  // app 변수에 정의된 함수를 호출
                                            // porcess.env 객체에 (1)PORT속성이 있으면 그 속성을 사용 (2)없으면 3000번 포트를 사용
                                            // 이후 listen(app.get('port'), 콜백) 통해 포트번호가 콜백에 파라미터로 전달됨
        
// Express 서버 시작
http.createServer(app).listen(app.get('port'), function () {        // http모듈에서 createServer메소드를 호출하면서 파라미터로 app 변수를 전달, listen 메소드로 웹서버 시작
    console.log('익스프레스 서버를 시작했습니다.: ' + app.get('port'));
});

/* express 서버객체가 가지고 있는 주요 메소드 (여기서는 app의 메소드)
    set(name, value) : 서버 설정을 위한 속성을 지정한다. 여기서 지정한 속성은 이후 get()메소드로 꺼내어 확인할 수 있음. 웹서버의 환경을 설정하는데 필요
    get(name) : 서버 설정을 위해 지정한 속성을 꺼내 옵니다.
    use([path,] function[,function...]) : 미들웨어 함수를 사용합니다.
    get([path,] function) : 특정 패스로 요청된 정보를 처리합니다.
    
    set()메소드의 속성중 미리 서버설정을 위해 정해진 이름이 있다.
    env : 서버모드를 설정
    views : 뷰들이 들어있는 폴더 또는 폴더 배열을 설정
    view engine : 디폴트로 설정할 뷰 엔진을 설정 (클라이언트에게 웹문서로 응답을 보낼때 사용하는 템플릿)
*/
</pre>