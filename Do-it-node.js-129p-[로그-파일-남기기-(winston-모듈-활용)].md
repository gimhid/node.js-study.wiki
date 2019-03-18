로그를 남겨 보관하기 위해 외부 모듈을 사용한다. 여기서는 winston 모듈을 활용
로그를 남기려면 설정이 필요하다. 이렇게 설정한 코드는 한번 만들어두면 
복사해서 일부 변경 후 다른 프로그램에서도 사용 가능하니까 잘 이해해둘것

<pre>
"use strict"

var winston = require('winston');                          // 로그 처리 모듈
var winstonDaily = require('winston-daily-rotate-file');   // 로그 일별 처리 모듈
var moment = require('moment');                            // 시간 처리 모듈

function timeStampFormat() {                               // 현재시간을 나타내는 포맷 설정
    return moment().format('YYYY-MM-DD HH:mm::ss.SSS zz'); // ex) '2016-05-01 20:14:28.500+0900'
};

var logger = winston.createLogger({                        // logger : 로그를 출력하는 객체를 말함
    transports: [                                          // winston 모듈로 만드는 logger는 transports라는 속성값으로 여러개의 설정 정보를 전달할 수 있다. (transports = 로그저장소)
        new (winstonDaily)({                               // 새로운 winstonDaily 객체 만듬 (파일정보출력포맷 : Daily, 로그를 매일 새로운 파일에 기록)
            name:'ingo-file',                              // 이름은 info-file
            filename: './log/server',                      // 로그 저장할 위치
            datePattern: '_yyyy-MM-dd.log',                // 날짜패턴 (제대로 안되면 소문자 대문자로 바꾸고 .log 삭제해볼것)
            colorize: false,                               // 콘솔창의 로그가 컬러로 찍히지 않음
            maxsize: 50000000,                             // 최대크기 50mb, 넘어가면 자동으로 새로운 파일로 생성됨
            maxFiles: 1000,                                // 파일 개수는 최대 1000개까지
            level: 'info',                                 // info 수준의 로그만 기록 (info 보다 높은 레벨만 출력)
            showLevel: true,
            json: false, 
            timestamp: timeStampFormat
        }),
        new (winston.transports.Console)({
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
                level: 'error'
                showLevel: true,
                json: false,
                timestamp: timeStampFormat
        }),
        new (winston.transtports.Console)({
                name: 'exception-console',
                colorize: true,
                level: 'debug',
                showLevel: true,
                json: false,
                timestamp: timeStampFormat
       })
    ]
}); 
</pre>

실무에서 사용할 수 있는 로그 설정을 만들기 위해서는 이 정도의 코드가 필요하다.