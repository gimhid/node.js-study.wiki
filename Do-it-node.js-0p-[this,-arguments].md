* 함수가 호출될 때 호출 파라미터인 **arguments** 와 **this** 인자가 전달된다.
## arguments
* arguments는 두가지로 구성된다.
1. 함수를 호출할 때 넘겨진 인자들과 호출할 때 넘겨진 인자의 개수인 **length** 프로퍼티
2. 현재 실행중인 함수의 참조값인 **callee** 프로퍼티
* arguments 로 넘겨지는 인자들은 배열형태이기는 하지만 배열은 아니다. 
* 배열의 함수를 이용하려면 apply 또는 call 을 이용해야 한다.
## this
* this는 함수가 **[호출]되는 방식**에 따라 다른 객체를 참조한다.
* 핵심은 메서드 호출이냐 / 함수 호출이냐 여부임.
* [객체].메서드 형식으로 호출되면 메서드의 this는 [객체]에 바인딩 됨
* 함수가 바로 단독으로 호출되면 그 함수의 this는 전역으로 바인딩 됨 (window, global..) 
* 내부함수를 바로 단독으로 호출하면서 this의 바인딩을 바로 상위객체로 하고 싶다면 함수정의 전에 this를 임의변수(that)등에 할당하여 필요할때 호출하면 됨 (스코프 체인) 
 
**1. 객체의 메서드로 호출될 경우( object.aa; )** - this는 해당 메서드를 호출한 객체로 바인딩된다. (this = object)
<pre>
var exObject={                               // 객체 리터럴방식으로 변수선언
    name:'foo',                              // 속성 설정
    greeting:function(){                     // 메서드 설정
        console.log('hello '+this.name);     // 여기서 1차적으로 객체인 exObject를 가리킴 
    }
};
 
exObject.greeting();                         // 객체의 메서드로 호출됨, this는 호출객체를 가리킴
var exObject2={                              // 객체 리터럴방식으로 변수선언 및 속성 설정 
    name:'bar'   
};

exObject2.greeting=exObject.greeting;        // 메서드 exObject2.greeting은 exObject.greeting을 참조 (같은 함수를 참조)
exObject2.greeting();                        // 객체가 exObject2임, this 바인딩은 호출객체를 따라감(Object2)
</pre>
**2. 단독함수로 호출될 경우 ( function(); )** - this는 전역객체에 바인딩 된다.  
<pre>
function helloGlobal(){
    console.log('Hello '+ this.name);
}
var name='bar';
helloGlobal();                               // this는 전역변수를 따라감 (전역변수.name) -> hello bar
</pre>
**3.** 만약 객체 메서드에서 내부함수를 정의하고, **바로 내부함수를 호출하면** this는 global 변수를 따라가간다. 
<pre>
var x=1;                              // 변수선언 (number객체)
var exObject={                        // 객체리터럴 방식으로 변수선언
    x : 100,                          // X속성 설정
    methodFunc:function(){            // 객체의 메서드 설정
        console.log(this.x);          // 이 시점에서 this는 exObject를 가르킴, 출력은 100        
        var innerFunc=function(){     // 객체의 메서드 내부에 함수 정의
            console.log(this.x);      // 여기서 1차적으로 this는 exObject를 참조 
        } 
        innerFunc();                  // 메서드 방식이 아닌 바로 내부함수 호출하였음, 여기에서 this는 global을 참조 출력은 1
    } 
}
exObject.methodFunc();                // 객체의 메서드로 호출, 여기에서 this는 exObject를 참조, 출력은 100
</pre>
**4.** 만약 내부함수에서 this를 해당객체로 참조하고 싶다면, 함수 정의전에 다른 변수(예 : that)에 this를 할당하고 this 대신 참조하면 된다. 
<pre>
var x=1;                             // 변수선언 (number객체)
var exObject={                       // 객체리터럴 방식으로 변수선언
    x:100,                           // X속성 설정
    methodFunc:function(){           // 객체의 메서드 설정 
        console.log(this.x);         // 메서드로 this가 정의됨, 여기서 1차적으로 this는 exObject를 참조, 출력은 100
        var that=this;               // 함수를 정의하기 전에 다른변수 that에 this를 할당 (this는 exObject참조) 
        var innerFunc=function(){    // 객체의 메서드 내부에 함수 정의
            console.log(that.x);     // that은 exObject를 참조
        }
        innerFunc();                 // 바로 내부함수 호출, 그러나 that이 exobject를 가리키므로 출력은 100 
    }
}
exObject.methodFunc();               // methodFunc의 this의 바인딩은 메서드를 호출하는 객체를 참조 
                                     // 실행순서는 그냥 코드순서대로 위에서 아래로임
</pre>


