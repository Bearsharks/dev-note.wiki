HTML, CSS, Javascript, Images 등 웹상의 자원들을 한데 모아주는 번들러

모듈들을 모아 만든 웹앱은 관리와 배포의 어려움, 잦은 네트워크요청 등의 문제가 발생하기 때문에 이를 보완하기 위해 번들러가 필요하다.

웹팩설정은 4가지로 구성된다. Entry, Output, Loader, Plugin 이 그 것이다.

1. entry
최상위 자바스크립트파일을 지정한다. 최상위 자바스크립트 파일에서 시작해서 관련된 모든 자원들을 번들링 하게 된다.

2. output
번들링 결과를 저장 할 곳을 지정한다.  

3. Loader
어떤 것을 다른 것으로 변환해 주는 것을 Loader라고 한다. 다른 자원들을 웹팩이 이해 할 수 있도록 Javscript이나 JSON으로 변환해주거나, es6를 es5로 변환해주거나 어떤 것을 다른 것으로 변환해주는 것을 말한다.(전처리)

4. plugin
번들링 결과를 변환한다. minify, 난독화 등(후처리)


# 필요한것
webpack dev server  
웹팩(webpack)  
바벨(babel)  
ts   
로더   
플러그인  
설정은 webpack.config.js  
로더들은 [[https://webpack.js.org/loaders/]] 에서 정보찾기 가능

플러그인의 배열에는 생성자 함수로 생성한 객체 인스턴스만 추가될 수 있습니다.

#설치과정
npm install --save-dev html-webpack-plugin
npm install --save-dev clean-webpack-plugin
npm install --save-dev style-loader 
npm install sass-loader sass --save-dev
pm install -D babel-loader @babel/core @babel/preset-env webpack
npm install --save-dev babel-loader @babel/core @babel/preset-env @babel/preset-react
npm i css-loader -D
npm i webpack webpack-cli -D
npm init -y