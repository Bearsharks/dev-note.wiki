css로 애니메이션을 만드는 두가지 방법

# 1. transition
스타일이 변할 때, 바뀌어야할 스타일에 transition을 적용하면, transition의 정의에 따라 스타일이 일정 시간동안 변해가도록 만들 수 있다. 
```
.navigation--active{
    opacity: 1;
    visibility: visible;
    transition-property : all;
    transition-duration : 0.5s;  
    transition-timing-function: ease;
    //transition : all 0.5s ease;
}

.navigation--inactive{
    opacity: 0;
    width:0px;
    visibility: hidden;
    transition : all 0.5s ease;
}
```
참고 . [[https://developer.mozilla.org/ko/docs/Web/CSS/CSS_Transitions/Using_CSS_transitions]]

# 2. animation
transition는 애니메이션의 처음과 끝만 정의할 수 있지만 animation을 이용하면 더 구체적으로 애니메이션 구현 가능하다.
```
@keyframes hidden {
  0% {
    opacity: 1;
  }
  50% {
    opacity: 0.5;
  }
  100% {
    opacity: 0;
  }
}
.mydiv {
    animation-name: hidden;
    animation-delay: 1s;
    animation-duration: 2s;
    animation-iteration-count: infinite;
    animation-timing-function: linear;
    animation-direction: alternate;
}
```
아래와 처럼 리스너도 애니메이션에 대한 이벤트도 활용 가능하다.
```
    e.addEventListener("animationstart", listener, false);
    e.addEventListener("animationend", listener, false);
    e.addEventListener("animationiteration", listener, false);
    //리스너 등록 후 스타일을 적용해야 정상적으로 이벤트 수신가능
    //보통 스타일은 스크립트 코드 실행전에 적용되기 때문 
    var ele = document.getElementById("watchme");
    ele.className = "slidein";
}
```
참고. [[https://developer.mozilla.org/ko/docs/Web/CSS/CSS_Animations/Using_CSS_animations]]
