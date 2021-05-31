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
//다른 파일에서 가져오려면 @import를 사용 확장자는 생략가능하다.
@import "mystyle";

//변수 선언
$var1: #333;

//함수 선언 방법
@function calc-percent($target, $container) {
  @return ($target / $container) * 100%;
}
//다른 유용한 내장 함수들도 있으니 살펴보자

//@mixin으로 선언
@mixin test ($t : 10px){//기본인자 지정가능
    margin : $t;
}
.usetest {
    @include test(7px);//@include 로 삽입
}

//중첩은 아래와 같이 4단계 이상 가지말 것을 권장
//부모 선택자를 참조하려면 &를 사용함
//상속은 @extend를 사용
.hamburger--active {
    @extend .hamburger;
    background: none;
    &:after{
        top : -1px;
        transform: rotate( 45deg );
      }
    
    &:before {
        top : 1px;
        transform: rotate( -45deg );
    }
}

```
더 상세한 사항은 [공식 레퍼런스](https://sass-lang.com/documentation)에서 확인 할 수 있다.
