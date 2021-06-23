Asynchronous

# 1. callback
자바스크립트는 함수가 일급객체이기 때문에 인자로 함수를 넘길 수 있고 이 함수를 콜백함수라고 한다. 만약 이 콜백함수를 실행하는 대신 태스크큐에 넣는다면, 이 함수는 비동기적으로 실행 될 것이다.

# 2. promise
비동기 함수들을 체이닝하여 순차적으로 처리하게 해주는 패턴, es6부터 표준내장객체로 제공한다. promise는 3가지 상태(Fulfilled, Rejected, Pending)를 가진다.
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

 async/await/promise/