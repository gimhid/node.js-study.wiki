로그를 남겨 보관하기 위해 외부 모듈을 사용한다.
여기서는 winston 모듈을 활용
로그를 남기려면 설정이 필요하다. 이렇게 설정한 코드는 한번 만들어두면 
복사해서 일부 변경 후 다른 프로그램에서도 사용 가능하니까 잘 이해해둘것

<pre>
"use strict"

var winston = require('winston');                          // 로그 처리 모듈
var winstonDaily = require('winston-daily-rotate-file');   // 로그 일별 처리 모듈
var moment = require('moment')