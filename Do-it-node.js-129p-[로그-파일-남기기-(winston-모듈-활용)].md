로그를 남겨 보관하기 위해 외부 모듈을 사용한다. 여기서는 winston 모듈을 활용<br>
로그를 남기려면 설정이 필요하다. 이렇게 설정한 코드는 한번 만들어두면<br> 
복사해서 일부 변경 후 다른 프로그램에서도 사용 가능하니까 잘 이해해둘것<br>

로그 수준 = 어느정보까지 출력할 것인지 결정하는 것(오류만 보여줄 것인지 사소한 정보까지 모두 보여줄 것인지 등)<br>
winston 모듈에서 사용하는 로그수준은 단계별로 구성되며, 하위수준은 상위수준을 모두 포함하여 출력한다.<br>

*debug: 0 > info: 1 > notice: 2 > warning: 3 > error: 4 > alert: 6 > emerg: 7 <br>

<pre>
"use strict"

var winston = require('winston');                          // 로그 처리 모듈
var winstonDaily = require('winston-daily-rotate-file');   // 로그 일별 처리 모듈
var moment = require('moment');                            // 시간 처리 모듈

function timeStampFormat() {                               // 현재시간을 나타내는 포맷 설정     moment() 메서드는 현재 시간을 반환
    return moment().format('YYYY-MM-DD HH:mm::ss.SSS zz'); // ex) '2016-05-01 20:14:28.500+0900'
};

var logger = winston.createLogger({                        // logger : 로그를 출력하는 객체를 말함
    transports: [                                          // winston 모듈로 만드는 logger는 transports라는 속성값으로 여러개의 설정 정보를 전달할 수 있다. (transports = 로그저장소)
        // 로그파일의 option 설정
        new (winstonDaily)({                               // 새로운 winstonDaily 객체 만듬 (파일정보출력포맷 : Daily, 로그를 매일 새로운 파일에 기록)
            name:'info-file',                              // 이름은 info-file
            filename: './log/server',                      // 로그 저장할 위치, 이 폴더들이 실제해야함
            datePattern: '_yyyy-MM-yy-dd',                 // 날짜패턴 (제대로 안되면 대문자 소문자로 바꾸고 .log 삭제해볼것)
            colorize: false,                               // 콘솔창의 로그가 컬러로 찍히지 않음
            maxsize: 50000000,                             // 최대크기 50mb, 넘어가면 자동으로 새로운 파일로 생성됨
            maxFiles: 1000,                                // 파일 개수는 최대 1000개까지
            level: 'info',                                 // info 수준의 로그만 기록 (info 보다 높은 레벨만 출력), 그 이하의 로그는 발생해도 기록하지 않음
            showLevel: true,                               // 로그 출력시, 어느레벨의 로그인지 정보를 출력
            json: false,                                   // json 형식으로 출력할 것인지 여부
            timestamp: timeStampFormat                     // 저장될 시간 형식 (여기서는 콜백함수를 넘김 -> 로그 출력시 기록할 시간 포맷을 리턴하는 함수)
        }),
        // 로그 출력방식 설정 / 콘솔 transports 추가
        new (winston.transports.Console)({                 // 로깅할 방법(데이터를 모을 방법 = transporting할 방법)에 대해 정의 (file, db, mail, console 중 console창에 로깅하는 방법을 사용하겠다.)
            name: 'debug-console',
            colorize: true,
            level: 'debug',
            showLevel: true,
            json: false,
            timestamp: timeStampFormat
        })
    ],
    exceptionHandlers: [
        new (winstonDaily)({
            name: 'exception-file',
            filename: './log/exception',
            dataPattern: '_yyyy-MM-dd.log',
            colorize: false,
            maxsize: 50000000,
            maxFiles: 1000,
            level: 'error',
            showLevel: true,
            json: false,
            timestamp: timeStampFormat
        }),
        new (winston.transports.Console)({
            name: 'exception-console',
            colorize: true,
            level: 'debug',
            showLevel: true,
            json: false,
            timestamp: timeStampFormat
       })
    ]
}); 

logger.debug('이 메소드를 사용하면서 메세지를 넣으면 메세지가 콘솔창에 출력됨');
</pre>

실무에서 사용할 수 있는 로그 설정을 만들기 위해서는 이 정도의 코드가 필요하다.

설정한 logger 객체를 이용하여 logger.info() , logger.debug() 등 원하는 로그 레벨에 따라 어플리케이션 로직 안에서 로깅을 합니다.
소스의 마지막에 다음과 같이 로깅을 한경우 콘솔과 로그 파일에는 다음과 같이 기록됩니다.

logger.info("info level 로깅");    

2018-01-27 17:01:27.519 +0900 - info: info level 로깅

