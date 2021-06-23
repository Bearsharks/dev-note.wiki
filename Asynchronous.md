자바스크립트의 비동기적 프로그래밍에 대해 정리한다.

# 1. callback
테스크큐에 어떤 함수를 넣으면 나중에 이 함수가 실행 될 것이다. 이 것은 순차적으로 처리되는 것이 아니기 때문에 비동기적 실행이라고 한다. 비동기적으로 실행되는 어떤 함수(이벤트, 타이머 등)들은 인자로 받은 콜백함수를 받아 어떤 처리가 끝난 후에 콜백 함수를 실행하도록 구현되어 있고, 이 것이 자바스크립트에서 사용하는 전형적인 비동기척 프로그래밍 방식이다.
  
# 2. promise
혹은 비동기 프로그램이에 promise를 사용 할 수 도 있다. promise는 비동기 함수들을 체이닝하여 순차적으로 처리하게 해주는 패턴으로 es6부터 표준내장객체로 제공하고 있다. 
- promise는 3가지 상태(Fulfilled, Rejected, Pending)를 가지고, 초기 상태는 pending이다. promise는 생성 시 콜백으로 execute 함수를 받아서 생성자에서 내부적으로 실행한다.
- execute 함수는 개발자가 구현한다. execute함수는 resolve와 reject라는 promise의 내부 매소드를 인자로 받는데, 각각 execute 작업의 성공과 실패를 처리한다. 
- execute에서 작업이 성공하면 resolve에 성공 결과에 따른 값(param)을 인자로 넣어 실행해야한다. resolve는 체이닝된 다음 then에 전달 된 콜백함수를 그 param을 인자로 하여 실행하고, 이를 반복하여 비동기 처리에 순서를 보장한다.
- execute는 작업이 실패하면 하면 execute함수는 reject에 실패에 따른 값(error)을 인자로 넣어 실행하고, reject는 체이닝된 다음 catch에 전달 된 콜백함수를 그 error를 인자로 하여 실행하여 에러를 처리한다.
- then과 catch는 promise객체를 반환하기 때문에 다음 .then()이나 .catch()를 이어서 실행 할 수 있고, 이를 반복한다.
- 이렇게 연결된 순서에 따라 비동기 처리가 차례로 이어지게 되는데, 이를 chaining이라고 한다.

```
var promise = new Promise(function (resolve, reject) {
  
  dosomething...
  
  if(err) reject(err);
  return resolve(param);
});

promise.then((param)=>{
    return console.log(param);
},(err)=>{
//뭔가 에러처리하는 코드 여기서 에러를 처리하면 다음 catch로 가지 않는다. 
    return 'next'
}).catch((e)=>{
  return console.error(e);
});
```
resolve를 promise에 전달된 콜백함수에서 사용하면 resolve(param)는 새로운 promise객체를 생성하며, 체이닝된 다음 .then(cb)의 cb를 실행하고 cb에 param을 넘겨준다. 
체이닝 순서대로 처리하다 어느 곳에서든 에러가 발생했고, reject(err)를 따로 처리 하지 않았다면 체이닝 순서의 다음 .catch에서 err를 처리하게 한다.

# 3. async / await
async function의 구문과 구조가 동기 함수와 비슷하기 때문에 쉽게 읽히고 이해하기 쉽다. async function은 항상 promise객체를 반환한다.

```
module.exports = async function (context, req) {
    let VERIFY_URL = `https://www.google.com/recaptcha/api/siteverify?secret=${SECRET_KEY}&response=${req.body['g-recaptcha-response']}`;
    try{ 
        let recaptchaData = await axios({
            method: 'POST',
            url: VERIFY_URL
        });
        if(recaptchaData.data.success === false && recaptchaData.data.score < 0.6){
            context.res = {status: 400};
            return;
        }        
    }catch(err){
        context.res = {status: 500};
    }
}
```