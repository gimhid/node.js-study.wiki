## 설명 잘 나온 사이트
* https://medium.com/@constell99/%EC%9E%90%EB%B0%94%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8%EC%9D%98-async-await-%EA%B0%80-promises%EB%A5%BC-%EC%82%AC%EB%9D%BC%EC%A7%80%EA%B2%8C-%EB%A7%8C%EB%93%A4-%EC%88%98-%EC%9E%88%EB%8A%94-6%EA%B0%80%EC%A7%80-%EC%9D%B4%EC%9C%A0-c5fe0add656c

## async, await 개요
* node 7.6 버전부터 별도의 도구 없이도 지원
* callback이나 promise를 대체하기 위해 사용 (plain callback이나 nodecallback과 함께 사용할 수 없다.)
* 실제로는 최상위에 위치한 promise에 대해서 사용하게 된다.
* 함수 앞에 async라는 단어를 붙여서 사용한다. 그 함수 내부에서만 await를 사용 가능하다.
* 모든 async 함수는 암묵적으로 promise를 반환하고, promise가 함수에서 반환하는 값을 resolve한다.

## 예시 : promise를 반환하고, json오브젝트를 resolve하는 함수를 정의한후, 함수를 호출하고 json의 로그를 남기고 'done'을 반환  
promise를 사용해서 구현한 예시
<pre>
const makeRequest = () =>
  getJSON()                               // getJSON() 은 promise로, data를 resolve해서 then으로 전달
    .then(data => {
      console.log(data)
      return "done"
    })

makeRequest()
</pre>
async / await를 사용해서 구현한 예시
<pre>
const makeRequest = async () => {
  console.log(await getJSON())             // await getJSON() 은 console.log 호출이 getJSON() promise가 resolve된 이후에 일어나고, 그 후에 값을 출려할 것이라는 의미
  return "done"
}

makeRequest()
</pre>

<pre>
    // 프로미스를 쓰면
function findAndSaveUser(Users) {
    Users.findOne({})                                             // {}에 대해 findOne 메서드 실행                          
    .then((user) => {                                             // findOne 변수 안의 프로미스가 값 user를 resolve를 통해 then에 전달 
        user.name = 'zero';                                       // user name을 zero로 바꿈
        return user.save();})                                     // user.save(); 메서드를 실행한 값을 리턴받음
        .then((user) => {
            return Users.findOne({gender: 'm'});
            })                // 
            .then((user) => 
                {console.log('생략');})
                .catch(err => {
                    console.err(err);
                });                            // 에러는 한번에 처리
    }
   
// async/await를 쓰면
async function findAndSaveUser(users) {                          // 함수 선언부를 일반 함수 대신 async function으로 교체한 후                                                   
    try {                                                        // try/catch문으로 로직을 감싼다. (try안에 있는 코드 실행 중 오류발생 시, 실행 흐름이 catch 블록으로 옮겨간다.)
        let user =  await Users.findOne({});                     // 프로미스 앞에 await를 붙여줌, 이제 함수는 해당 프로미스가 resolve될 때 까지 기다린 후 다음 로직으로 넘어간다. (findOne함수는 자체적으로 프로미스를 가지고 있음)            
        user.name = 'zero';
        user = await user.save();
        user = await Users.findOne({gender:'m'}); /*생략*/ 
    }
    catch (error) {console.error;};                              // catch에서 에러를 처리한다.


// 화살표 함수도 async와 같이 사용할 수 있다.
const findAndSaveUser = async (Users) =>
    {
    try {
        let user = await Users.findOne({});                     // Users에서 하나를 찾아 user에 할당, 프로미스가 값을 resolve함(), 작업이 끝나면 다음 로직으로 넘어감
        user.name = 'zero';
        user = await user.save();
        user = await Users.findOne({gender:'m'});                           
        }
    catch (error) { console.error(error);} 
    }};

// for문과 async/await를 같이 써서 promise.all을 대체할 수도 있다. 노드10버전부터 지원하는 ES2018 문법
const promise1 = Promise.resolve('성공1');
const promise2 = Promise.resolve('성공2');
(async () =>
    {for await (promise of [promise1, promise2]) {               // for await of 문을 사용해서 프로미스를 반복
        console.log(promise);
    }})();    

</pre>
