브라우저에 데이터를 저장 할 수 있는 여러가지 방법

# 1. cookie
브라우저와 서버가 http를 통해 통신 할 때, 쿠키를 주고 받을 수 있다.
브라우저와 서버 모두에서 조작가능하며 주로 로그인 정보나 환경설정 등을 저장하는데 사용한다.
하나의 쿠키는 4kb까지 사용할 수 있다.

# 2. Session storage
브라우저 탭의 하나의 세션이 유지하는 스토리지로, 하나의 탭의 동일한 도메인에서 접근 및 수정 가능하다. 따라서 새로고침 시에도 유지되고, 새로운 탭/창에서 동일한 도메인일지라도 새로운 storage를 사용하게 된다. string 형으로 저장된다.

# 3. Local storage
세션에 관계없이 같은 도메인끼리 공유하는 스토리지이다.

```
let storage = window.sessionStorage;
//let storage = window.localStorage;
storage.setItem('test', '1');
storage.getItem('test' // 1
storage['test'] // 1
let myobj = {'cat' : tom, 'mouse' : jerry};
storage.setItem('test', JSON.stringify(myobj));
JSON.parse(sstorage['test']); // {'cat' : tom, 'mouse' : jerry};
```


# 4. cache storage
서버에 요청하는 url를 통해 이전에 요청한 적이 있다면 새로 서버에 요청하는 대신 브라우저가 가지고 있는 cache storage에 저장된 정보를 사용한다.
```
//example
const test= async () => {
  const req = {url : 'someurl', method : 'get ..... } ;
  const cacheStorage = await caches.open('mycache');
  const cached_res = await cacheStorage.match(req );

  try {
    if (cached_res) {
      doSomething();
    } else {
      const res = await 요청하기(req);
      await cacheStorage.put(req, res);
    }
  } catch (err) {
    console.error(err);
  }
};
test();
```

# 5. IndexedDB
브라우저가 지원하는 관계형 데이터베이스 sql를 사용하지않고 인덱스를 이용해서 데이터를 읽고 쓴다.

