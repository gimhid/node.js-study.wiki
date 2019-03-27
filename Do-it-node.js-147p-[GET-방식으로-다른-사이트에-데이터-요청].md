<pre>
"use strict"

// http 모듈을 사용해 GET 방식으로 다른 사이트에 데이터를 요청하는 코드
// http 객체의 get() 메소드를 사용하면 다른 사이트에 요청을 보내고 응답을 받아 처리할 수 있다.
// http.get() 메소드 사용시, 데이터를 받는 동안 data 이벤트 발생, 다받으면 end 이벤트 발생

var http = require('http');

var options = {                                            // 다른 사이트의 정보가 들어감, IP와 port 등
    host: 'www.google.com',                               
    port: 80,
    path: '/'
};

var req = http.get(options, function(res) {                // options에 기재된 사이트에서 데이터를 받아옴, 완료되면 콜백함수 실행. 데이터를 받는동안 data 이벤트 발생. 
                                                           // 받아온 데이터가 콜백함수의 파라미터로 전달됨 (res = buffer)
    console.log(res);                                      // console.log(res) 찍어보면 데이터가 들어있음
    var resData = '';                                      // 응답처리 / 응답 데이터(res)를 받을 때에는 data 이벤트와 end 이벤트로 처리한다.
    res.on('data', function(chunk) {                       // data이벤트가 전달되면 chunk객체를 전달받는다. data이벤트에서 발생시킨 chunk는 buffer이다. 받아온 데이터가 chunk에 저장
        resData += chunk;                                  // data 이벤트가 발생하면 이때 chunk에 받은 데이터를 resData 변수에 담아둔다.
    });
    
    res.on('end', function() {                             // 데이터를 다 받으면 end 이벤트가 전달되고, 콜백함수가 호출 
        console.log(resData);
    });
});

req.on('error', function(err) {
    console.log('오류 발생 : ' + err.message);
});
</pre>