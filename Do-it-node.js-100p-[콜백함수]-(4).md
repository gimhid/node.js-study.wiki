* 2,3,4를 곱하는 3개의 함수를 예로들어 이해해보자
결과를 넘겨받는 sync함수의 순차적 실행
<pre>
var sync1 =  function(param) {return param*2;}
var sync2 =  function(param) {return param*3;}
var sync3 =  function(param) {return param*4;}

var start = 1;
console.log(sync3(sync2(sync1(start)))); // 24
</pre>
async 함수 3개 있을 경우의 일반적인 방식
<pre>
var async1 = function(param, callback) { callback(param*2); }
var async2 = function(param, callback) { callback(param*3); }
var async3 = function(param, callback) { callback(param*4); }

var start = 1;

async1(start, result => {
    async2(result, result => {
        async3(result, result => {
            console.log(result);    // 24
        });
    });
});