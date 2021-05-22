스타일을 더 편하게 다루게 해주는 스타일시트언어

# 설치방법
## create react app 에서
```
npm install node-sass --save
```
로 설치 한 후에,  src/App.css -> src/App.scss(혹은 src/App.sass) 처럼 이름을 바꿔준다. 그러면 자동적으로 컴파일해서 반영이 된다.

그리고 그 css를 사용하려면 import './App.scss';와 같이 임포트하여 사용한다.

# How to
```
//@mixin으로 선언
@mixin test ($t : 10px){//기본인자 지정가능
    margin : $t;
}
.usetest {
    @include test(7px);//@include 로 삽입
}
```
