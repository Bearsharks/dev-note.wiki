대표적인 Version Control System 중 하나

# [[commit convention]]


# Github Page
react app을 호스팅하는 방법은 [여기를 참고](https://github.com/gitname/react-gh-pages)

## github page의 react-router으로 만들고 으로 호스팅하면 라우팅경로를 주소창에 직접 입력해서 접근 시 404 에러가 발생한다. github page는 해당 저장소에 있는 html파일 밖에 모르기 때문이다.

이를 해결하기 위해 모르는 경로를 요청 시 404.html으로 이동하는 것을 이용해서
1. 404.html에서 해당 경로의 정보를 쿼리에 담아서 index.html로 보내고
2. index.html에서 쿼리를 이용하여 현재 히스토리를 해당 경로정보로 바꾼다.

설정방법
1. 404.html을 추가한다 [https://github.com/rafgraph/spa-github-pages/blob/gh-pages/404.html] 
2. index.html에 스크립트를 [https://github.com/rafgraph/spa-github-pages/blob/gh-pages/index.html]를 참고하여 추가한다. 
3. 아래와 같이 설정한다.
```
package.json
{
  "homepage": "https://bearsharks.github.io/portfolio/",
  ~~~~
}
라우팅 사용하는 컴포넌트.js
<BrowserRouter basename="/portfolio">
~~~~
</BrowserRouter>
```