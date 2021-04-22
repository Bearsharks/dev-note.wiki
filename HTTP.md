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
동작과정
1. 서버에서 응답으로 브라우저에게 쿠키를 만들라고 한다. (만료시간, 스코프 등의 정보를 포함 할 수 있다.)
2. 브라우저는 서버에서 시키는 대로 쿠키를 만든다. 요청 시 쿠키의 스코프에 포함되면 쿠키가 요청메세지에 추가해서 서버로 전달된다.
- 만약 쿠키에 브라우저마다 유니크한 id값을 넣어두면 서버에서 사용자별 서비스를 제공 할 수 있을 것이다.

## 캐시

## CORP
