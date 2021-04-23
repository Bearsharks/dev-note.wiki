**HyperText Transfer Protocol**
브라우저와 웹서버가 데이터를 주고받는 방식을 정하는 어플리케이션 레이어의 프로토콜로 웹페이지를 구성하는 거의 대부분의 자원(html, css, scripts, video, image, json, ...)은 이 방식으로 요청하고 이 방식으로 응답한다.

- [HTTP 메세지 구조](#home)
  * [1. 대칭형](#home)
  * [2. 비대칭형](#home)
- [REST와 RESTful](#home)
- [관련 사항들](#home)
  * [쿠키](#home)
  * [캐시](#home) 
  * [CORS](#home)

# HTTP 메세지 구조
![http메세지 예제](https://media.prod.mdn.mozit.cloud/attachments/2016/08/31/13827/2737306def7d994b1785d5879f0f5704/HTTPMsgStructure2.png)
HTTP 메세지는 헤드(시작줄+헤더)와 본문으로 나눌 수 있다.

* 시작줄 : 요청 http 메소드, 타겟(주로 /path?param), HTTP버전 / 응답 버전, 상태코드, 상태텍스트
* 헤더 : 
   1. General 헤더
   2. Request/Response 헤더
       - Request : 쿠키, 브라우저정보, 언어, ...
       - Response : 인코딩, 서버 정보, 캐시정보, ... 
   3. Entity 헤더
       - 본문 정보가 담김 본문이 없으면 생략한다.
* 본문 : 본문이다.

# REST와 RESTful
**Representational State Transfer architecture**
HTTP요청과 응답에서 자원에 대한 표현(Representational State)의 전송(Transfer)은 이렇게 하는 것이 좋다며 REST architecture를 제안했고 이에 따라 앱을 구현하면 Restful한 앱이 된다.

**URI와 HTTP METHOD로 대상과 행위를 표현한다.**
* uri로 자원을 지정 할 때는 명사와 /로 표현한다. 집합이면 복수로 객체면 단수로 표현한다.
    * ex) /users/(?id)/infos/name
* 해당 자원을 어떻게 할 지는 HTTP 메소드(GET, POST, PUT, DELETE, PATCH) 들로 표현한다.
* 서버는 요청에 대해 잘 응답한다. [응답코드](https://developer.mozilla.org/ko/docs/Web/HTTP/Status)의 의미에 맞게 응답한다.

# 관련사항들
## 쿠키
1. 서버에서 응답으로 브라우저에게 쿠키를 만들라고 한다. (만료시간, 스코프 등의 정보를 포함 할 수 있다.)
2. 브라우저는 서버에서 시키는 대로 쿠키를 만든다. 요청 시 쿠키의 스코프에 포함되면 쿠키가 요청메세지에 추가해서 서버로 전달된다.
- 만약 쿠키에 브라우저마다 유니크한 id값을 넣어두면 서버에서 사용자별 서비스를 제공 할 수 있을 것이다.

## 캐시
자원을 빠르게 받기위해 캐싱한다. 캐시는 로컬에 있을 수도 있고, 특정한 웹 캐시에 일수도 있고, 서버에 있을 수도 있다. 보통 get 요청만 캐싱한다.

목표 : 이상적으로는 리소스가 변하기 전까지는 캐시를 사용하고 리소스가 변하면 웹서버에서 다시 받아오고 그 것을 다시 캐시에 저장하기

현실 : 그러나 웹서버는 요청해야 응답하므로 브라우저는 요청하기 전까지는 이것이 바뀌었는지 알 수 없다.

1. 그래서 자원마다 캐시 만료시간을 지정해두고 만료되기 전까지는 캐시된 자원을 쓰고 만료되었다면 다시 요청한다.
    * 문제는 자원이 변하지 않았다면 이미 캐시된 자원을 다시 요청하게 된다.
2. 그래서 응답 시 변하지 않았다면 302 not modified만, 변경된 자원이라면 자원을 보내고 200한다.
    * 어떻게 알수 있을까? 자원마다 etag를 붙여서 해당 자원이 변경되었다면 etag값을 바꾼다. 웹서버는 자원요청의 etag를 비교해보고 변경여부를 판단 할 수 있다.
    * 캐시 만료시간는 길수록 좋지만 길수록 자원이 이미 변경되었을 확률이 높다. 캐시 효율도 높이고 변경하면 바로 최신자원을 전달하고 싶다.
3. 그래서 revving 기법을 사용 할 수도 있다.
    1. html은 캐시하지 않는다.
    2. html이 참조하는 자원에 대해 만료시간을 최대로 설정한다.
    3. 자원이 바뀔때마다 html에서 자원을 참조할때, 자원이름에 asdf.해시값.js, asdf.해시값.css 와같이 해시값을 붙인다.
    4. 이제 html을 보고 자원을 요청 할 때, 캐시를 확인하고 없는 자원은(해시값이 바뀌었기 때문에 다른 자원으로 인식함) 새로 요청하여 항상 최신 자원을 얻는다.
    5. 오래된 캐시들은 eviction algorithm에 의해 제거 될 것이다.

### 캐시관련 여러 헤더들
* cache-control : no-store(저장하지 않음), no-cache(항상 확인함), private(브라우저내에만 저장가능), public(어디든 저장가능), max-age(만료시간)
* vary : 헤더에 따라 응답이 달라진다고 표시함 예를 들어 인코딩(accept-encoding)이나, 모바일 여부에 따라(user agent) 다른 응답이라고 표시함
* If-None-Match : etag가 변경 되었는지 확인함


## CORS
**Cross Origin Resource Sharing**
기본적으로 같은 출처 정책을 지켜야한다.(Same Origin Policy) 다른 출처의 자원을 사용 하려면 이렇게 하라고 정해두었다.

1. 브라우저는 요청메세지의 헤더에 origin을 명시한다. Origin : https://my.Ori.gin 
2. 서버는 이 자원을 사용 하려면 이 곳에서 온 요청이어야 한다고 응답에 Access control allow origin : htts://my.Ori.gin 이라고 적는다.
3. 브라우저는 요청의 Origin 과 응답의 Access control allow origin를 비교하고 같으면 응답을 사용하고 아니면 버린다.

 