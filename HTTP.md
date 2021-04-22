**HyperText Transfer Protocol**
브라우저와 웹서버가 데이터를 주고받는 방식을 정하는 어플리케이션 레이어의 프로토콜로 웹페이지를 구성하는 거의 대부분의 자원(html, css, scripts, video, image, json, ...)은 이 방식으로 요청하고 이 방식으로 응답한다.

- [HTTP 메세지 구조](#home)
  * [1. 대칭형](#1-대칭형)
  * [2. 비대칭형](#2-비대칭형)
- [관련 사항들](#home)
  * [쿠키](#home)
  * [캐시](#home)
  * [세션](#home)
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

Representational State Transfer
응답코드에 대해
