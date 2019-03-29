## 프로미스
* 콜백 헬 극복을 위해 사용
* 최근 자바스크립트, 노드의 API들이 콜백 대신 프로미스를 기반으로 구성됨
<pre>
const condition = true;                               // true면 resolve  /    false면 reject
const promise = new Promise((resolve, reject)         // 프로미스를 생성, 안에 콜백함수를 넣어줌 (파라미터는 resolve, reject)
    => if (condition) {resolve('성공');              
       }else{
       reject('실패');
       }
});

// 이런식으로 고쳐쓸 수 있을듯
const promise = new Promise (function (resolve, reject) {
                                if (condition) {resolve('성공')
                                }else{reject('실패');
                                };
</pre>
* new promise로 프로미스를 생성하고 안에 콜백함수를 넣는다. (매개변수는 resolve, reject)
* resolve, reject는 프로미스 내부에서 호출되는 것들임 
* 이렇게 만든 promise 변수에 then과 catch메서드를 붙일 수 있다.
* 프로미스 내부에서 resolve가 호출되면 then이 실행됨
* 프로미스 내부에서 reject가 호출되면 catch가 실행됨
* resolve와 reject에 넣어준 인자는 각각 then과 catch의 매개변수에서 받게됨
* resolve('성공') -> then의 message='성공'
* reject('실패') -> catch의 error='실패'
* then이나 catch의 return값을 다음 then, catch의 매개변수로 넘길 수 있다.
* 프로미스를 return한 경우, 프로미스가 수행된 후 다음 then이나 catch가 호출된다. 
<pre>
promise.then((message)
    => {return new Promise((resolve, reject)
        => {resolve(message);
        });
    }).then((message2)
            => {console.log(message2);
return new Promise((resolve, reject)
            => {resolve(message2);
            });
        }).then((message3)
                => {console.log(message3);
                }).catch((error) => {console.log.error(error);
                                 });
</pre>    
합치면 이렇게?
<pre>
const condition = true;                               // 
const promise = new Promise((resolve, reject)         // condition 값을 받아 콜백 (true면 resolve 호출  /    false면 reject호출)
    => if (condition) {resolve('성공');               // 콜백함수 내용
       }else{                                         // resolve, reject에 인자를 넣어줌
       reject('실패');
       }
});

promise.then((message)                               // then은 resolve 인자를 받아 콜백 (message = '성공')
    => {return new Promise((resolve, reject)         // 
        => {resolve(message);
        });
    }).then((message2)
            => {console.log(message2);
return new Promise((resolve, reject)
            => {resolve(message2);
            });
        }).then((message3)
                => {console.log(message3);
                }).catch((error) => {console.log.error(error);
                                 });
</pre>
                 