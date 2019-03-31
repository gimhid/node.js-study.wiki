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