HTML, CSS, Javascript, Images 등 웹상의 자원들을 한데 모아주는 번들러

모듈들을 모아 만든 웹앱은 관리와 배포의 어려움, 잦은 네트워크요청 등의 문제가 발생하기 때문에 이를 보완하기 위해 번들러가 필요하다.

웹팩설정은 4가지로 구성된다. Entry, Output, Loader, Plugin 이 그 것이다.

1. entry
최상위 자바스크립트파일을 지정한다. 최상위 자바스크립트 파일에서 시작해서 관련된 모든 자원들을 번들링 하게 된다.

2. output
번들링 결과를 저장 할 곳을 지정한다.  

3. Loader
어떤 것을 다른 것으로 변환해 주는 것을 Loader라고 한다.  
필요한 자원들을 javscript로 웹팩이 이해할 수 있도록 자바스크립트나 json으로 변환시키는 역할을 한다.
es6를 es5로 변환해주거나 어떤 것을 다른 것으로 변환해주는 것을 말한다.(전처리)  
주로 file, babel, sass 등을 사용한다.

4. plugin
번들링 결과를 이용해서 다른 필요한 작업을 한다.
- minify, 난독화, html파일 생성 등


이런 패키지 결과를 웹서버에서 전달해주면 하나의 웹앱이 완성되는 것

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
> npm init -y  
> 웹팩  
> npm i -D webpack webpack-cli webpack-dev-server  
> 스타일관련  
> npm i -D style-loader css-loader sass-loader sass   
> 바벨, 리액트, 타입스크립트   
> npm i react react-dom  
> npm i -D typescript @types/react @types/react-dom  
> tsc --init // create tsconfig.json  
> npm i -D @babel/core @babel/preset-env @babel/preset-react @babel/preset-typescript  
> npm i -D babel-loader  
> 플러그인     
> npm install --save-dev html-webpack-plugin  
> npm install --save-dev clean-webpack-plugin    

tsconfig.json   
"compilerOptions" 에 "jsx": "react" 추가

```
webpack.config.js
var path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');
//const { CleanWebpackPlugin } = require('clean-webpack-plugin');
const srcDir = path.resolve(__dirname, './src');
const publicDir = path.resolve(__dirname, './public');

module.exports = {
    devServer: {
        hot: true
    },
    mode: 'none',
    entry: srcDir + '/index.js',
    output: {
        filename: 'bundle.js',
        path: path.resolve(__dirname, 'dist')
    },
    module: {
        rules: [
            {
                test: /\.s[ac]ss$/i,
                use: [
                    // Creates `style` nodes from JS strings
                    "style-loader",
                    // Translates CSS into CommonJS
                    "css-loader",
                    // Compiles Sass to CSS
                    "sass-loader",
                ],
            },
            {
                test: /\.(ts|js)x?$/,
                exclude: /node_modules/,
                use: {
                    loader: "babel-loader",
                    options: {
                        presets: ["@babel/preset-env", "@babel/preset-react", "@babel/preset-typescript"],
                        plugins: ["@babel/plugin-proposal-class-properties"]
                    }
                }
            },
        ]
    },
    plugins: [
        new HtmlWebpackPlugin({
            template: publicDir + '/index.html',
            filename: './index.html'
        }),
        //new CleanWebpackPlugin(),
    ],
};
```
