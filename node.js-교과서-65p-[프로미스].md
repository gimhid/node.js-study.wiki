## 프로미스
* 콜백 헬 극복을 위해 사용
* 최근 자바스크립트, 노드의 API들이 콜백 대신 프로미스를 기반으로 구성됨
<pre>
const condition = true;                               // true면 resolve를 전달  /  false면 reject를 전달
const promise = new Promise((resolve, reject) => {   // 프로미스를 생성, 안에 condition에서 값을 받는 콜백함수를 넣어줌 (파라미터는 resolve, reject)
       if (condition) {resolve('성공');              
       }else{
       reject('실패');
       }
});

promise.then((message) => {
       console.log(message);                         // 성공(resolve)한 경우 실행
       }).catch((error)=> {
             console.error(error);                   // 실패(reject)한 경우 실행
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
const condition = true;                               // true면 resolve를 전달  /    false면 reject를 전달
const promise = new Promise((resolve, reject)         // condition 값을 받아 콜백 
    => { if (condition) {resolve('성공');             // condition이 true면 resolve에 '성공'매개변수 전달
       }else{                                        // 
       reject('실패');
       } });

promise.then((message) => {
    console.log(message);                             // 성공(resolve)한 경우 실행
    }).catch((error)=> {
        console.error(error);                         // 실패(reject)한 경우 실행
        });
 

promise.then((message) => {return new Promise((resolve, reject)         // 콜백함수가 실행되어 new 프로미스를 반환
        => {resolve(message);                        // 프로미스는 resolve에 message를 매개변수로 전달 (message를 resolve)
        });
    }).then((message2)                               // then에 then을 붙여줌, 이전then의 리턴값을 message2로 받음
            => {console.log(message2);               // message2를 로그로 출력
                return new Promise((resolve, reject) // 콜백함수기 실행되어 new 프로미스를 반환
                    => {resolve(message2);           // 프로미스는 resolve에 message2를 매개변수로 전달
                    });
        }).then((message3)                           // 이전then의 리턴값을 다음 then에서 message3에 받음
                => {console.log(message3);           // message3를 로그로 출력
                }).catch((error) => {console.log.error(error);  // 프로미스에서 reject가 호출되면 catch실행
                                 });                            // error가 있으면 로깅 
</pre>
            
콜백함수랑 비교
<pre>
function findAndSaveUser(Users) {
    Users.findOne({}, (err, user) => {                                 // 첫번째 콜백 (파라미터: {}, 함수)
                           if (err) {return console.error(err);}
                           user.name = 'zero';                         // user의 name속성값을 'zero'로
                           user.save((err) => {                        // 두번째 콜백 (파라미터: 함수)
                                if (err) {return console.error(err);}  
                                Users.findOne({gender:'m'}, (err, user) => {});  // 세번째 콜백
                                }); 
                           });
    };                                             
</pre>
이걸 이렇게 바꿀 수 있다.
<pre>
function findAndSaveUser(Users) {
    Users.findOne({})
    .then((user) => {user.name = 'zero';
                     return user.save();})
         .then((user) => {return Users.findOne({gender: 'm'});})
              .then((user) => {console.log('생략');})
                  .catch(err => {console.err(err);});                            // 에러는 한번에 처리
}
// 모든 콜백함수를 프로미스로 바꿀 수 있는건 아님, 메서드가 프로미스 방식을 지원해야 함
// 예제 코드는 findOne과 save 메서드가 내부적으로 프로미스 객체를 가지고 있어서 가능함
</pre>
프로미스 여러 개를 한번에 실행할 수 있는 방법 (promise.all)
<pre>
const promise1 = Promise.resolve('성공'); // 즉시 resolve하는 프로미스를 만듬, promise1.then의 값은 '성공'
const promise2 = Promise.resolve('성공');
Promise.all([promise1, promise2]).then((result) => {console.log(result);})      // ['성공1', '성공2']
.catch((error) => {console.error(error);  });
</pre>
* Promise.resolve는 즉시 resolve하는 프로미스를 만드는 방법임
* 비슷한 것으로 즉시 reject하는 Promise.reject도 있음
* 프로미스가 여러개 있을 때 Promise.all에 넣으면 모두 resolve될 때까지 기다렸다가 then으로 넘어간다.
* result 매개변수에 각각의 프로미스 결과값이 배열로 들어있음
* Promise 중 하나라도 reject가 되면 catch로 넘어감


        