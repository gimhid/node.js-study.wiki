## const, let
* var: 함수 스코프, if문의 블록과 상관없이 접근 
* const, let: 블록 스코프, 블록 밖에서 변수에 접근할 수 없음
* const는 상수 (한번 대입하면 다른값 대입 불가), 기본적으로는 변수선언시 const를 사용할것, 변수 선언시 반드시 값을 대입해야 한다. 
<pre>
if (true) {
    var x = 3;
}
console.log(x);  // 3

if (true) {
    const y = 3;
}
console.log(y);  // Uncaught ReferenceError y is not defined
                 // if블록 {}밖에서 if블록안의 변수에 접근할 수 없다.  

const a = 0;
const a = 1;     // Error

let b = 0;
let b = 1;       // 1

const c;         // Error
</pre>

## 템플릿 문자열 (`) 백틱
* 따옴표 대신 백틱(`)으로 덮은 후, ${객체}를 쓰면 훨씬 편하게 문자열과 합쳐서 사용가능
<pre>
var num1 = 1;
var num2 = 2;
var result = 3;
var string1 = num1 + '더하기' + num2 + '는\' + result + '\';
console.log(string1);                                      // 1 더하기 2는 '3'
</pre>
이걸 이렇게 쓸 수 있음
<pre>
const num3 = 1;
const num4 = 2;
const result2 = 3;
const string2 = `${num3} 더하기 ${num4} 는 ${result2}`;
console.log(string2);                                      // 1 더하기 2는 '3' 
</pre>

## 객체 리터럴
<pre>
var sayNode = function() {
    console.log('Node');
};
var es = 'ES';
var oldObject = {
    sayJS : function(){console.log('JS');};
    sayNode : sayNode
};

oldObject[es+6] = 'Fantastic';
oldObject.sayNode();             // Node
oldObject.sayJS();               // JS
console.log(oldObject.ES6);      // Fantastic

/* 이런식으로 다시 쓸 수 있다.

const newObject = {
    sayJS() {
    console.log('JS');          // 객체의 메서드에 함수를 연결할때는 그냥 콜론과function을 생략 가능
    },
    sayNode,                    // 키와 값이 동일하면 그냥 한번만 써도됨
    [es+6] : 'Fantastic'        // 이전에는 객체의 리터럴 바깥에서 [es+6]을 해야 했으나 이제는 객체 리터럴안에서 바로 선언가능 
};

newObject.sayNode();            // Node
newObject.sayJS();              // JS
console.log(newObject.ES6);     // Fantastic

## 화살표 함수 (화살표 함수는 항상 익명함수임)
* function 선언 대신 => 기호로 함수를 선언
<pre>
function add1 (x,y) {
    return x + y;
};
const add2 = (x,y)
    => {return x + y;};
const add3 = (x,y)
    => x + y;                        // {}를 생략하면 return문도 생략해야한다.
const add4 = (x,y)
    => (x+y);                        // {}를 생략하면 return문도 생략해야한다.

// 모두 같은 기능
</pre> 
얘도 같은 기능
<pre>
function not1(x) {
    return !x;
};
const not2 = x 
    => !x;
</pre>
* =>이 기존 function과 다른 점은 this 바인드 방식임, 상위스코프의 this를 그대로 물려받음
<pre>
var relationship1 = {
    name : 'zero',
    friends : ['nero', 'hero', 'zero'],
    logFriends : function(){                                 // 본래 내부함수이므로 this는 logFriends를 가리켜야 하지만 relationship을 가리킴 (메소드로 사용되는 경우, 메소드를 사용하는 객체를 가리킴)
        var that = this;                                     // that이라는 변수를 사용해서 relationship1에 간접접근
        this.friends.forEach(function(friend) {              // forEach : 배열의 각 요소에 대해서 함수를 실행 (friend)는 임의 변수, 여기에 요소들이 들어감           
            console.log(that.name, friend);                  // forEach가 friends의 메소드로 사용됨, this는 firends를 가리킬 것이기에 that을 사용해서 relationship1로 간접접근하여 가리킴
            });
        }
    };
relationship1.logFriends();

const relationship2 = {
    name : 'zero',
    friends : ['nero', 'hero', 'xero'],
    logFriends() {
        this.friends.forEach (friend                         // => 리터럴로 쓰면 이렇게 됨,
            => {console.log(this.name, friend);              // 상위 스코프의 this를 그대로 사용할 수 있음
        });
    }
};
relationship2.logFriends();
</pre>
## 비구조화 할당
기본
<pre>
var candyMachine = {
    status : {name: 'node', count: 5},
    getCandy : function() {
        this.status.count--;                                 // 메소드방식으로 정의, 호출this는 객체인 candyMachine을 참조
        return this.status.count;}                           // 메소드방식으로 정의, 호출this는 객체인 candyMachine을 참조
};

var getCandy = candyMachine.getCandy;
var count = candyMachine.status.count; 

candyMachine.getCandy();                // -> 4
candyMachine.getCandy();                // -> 3
candyMachine.getCandy();                // -> 2
console.log(candyMachine.status.count); // -> 2
console.log(count);                     // -> 5
</pre>
비구조화 할당하면
<pre>
const candyMachine = {
    status : {name: 'node', count: 5},
    getCandy() {
        this.status.count--;
        return this.status.count;
        }
};

const {getCandy, status : {count}} = candyMachine;           // 이렇게 하면 candyMachine 객체 안의 속성을 찾아서 변수와 매칭해줌
</pre>
배열도 비구조화할 수 있다.
<pre>
var array = ['nodejs', {}, 10, true];
var node = array[0];
var obj = array[1];
var bool = array [3];
</pre>
비구조화 할당하면 
<pre>
const array = ['nodejs', {}, 10, true];
const [node, obj, bool] = array;

// node에서도 자주 쓰는 방식임
</pre>



           






