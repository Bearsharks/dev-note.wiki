고유의 특징에 대해


# Hoisting
자바스크립트에서는 블록{} 내의 var변수선언과 함수선언에 대해서 블록 실행 전에 선언에 대한 메모리를 미리 할당한다. 선언 시 변수와 함수가 메모리에 미리 할당되기에, 이를 사용 할 때 그 선언이 현재 실행 코드의 아랫쪽에 있어도 선언된 변수와 함수를 사용 할 수 있다.

더 중요한 것은 변수와 함수는 사용 전에 선언하며, 그 이름이 각자 유일해야 한다는 원칙을 지키면 호이스팅과 관련된 문제는 발생하지 않는다.

# [[prototype]]

# scope
값과 표현식을 참조 할 수 있는 곳, 예를 들어 변수 a가 해당 scope 안에 있다고 표현 할 수 있다. 자바스크립트에서는 함수가 스코프를 생성하고 하위 스코프에서는 상위 스코프를 참조 할 수 있지만, 그 역은 불가능하다.

# this
자바스크립트에서는 함수안에서 this키워드를 사용하여 특정 객체를 참조 할 수 있는데, 그 객체는 그 함수를 호출한 대상을 말한다. ES5에서는 bind를 제공해서 함수를 호출한 대상에 관계없이 특정 객체를 this로 바인딩 할 수 있다.

# closure
자바스크립트에서는 특정 함수내의 값이나 표현식은 그 함수 내에서만 접근 할 수 있다. 그리고 현재 참조 중인 값과 표현식은 gc가 제거하지 않는다. 이를 이용해서 마치 클래스의 private 처럼 동작하도록 만들 수 있다.
```
//example
function likeprivate(){
    var privateVal = 0;
    function privateFunc(){
        privateVal += 1;
    }
    return {
        getVal : function (){
             return privateVal;
        },
        add1 : function(){
             privateFunc();
        }
    }
}

var test1 = likeprivate();
var test2 = likeprivate();
test1.add1(); test1.add1();
console.log(test1.getVal()); //2
console.log(test2.getVal()); //0
``` 




# [[Asynchronous]]

#  병렬처리
* io와 파싱, 웹워커는 다른 스레드에 위임하여 처리 할 수 있다. 
* 위임한 일이 끝나면 이벤트 큐에 콜백 함수를 집어넣는다. 

# [[이벤트 최적화]]

# [[react]]

# [[테스팅]]

# [[타입스트립트]]

# 패키징
바벨에 대해
웹팩에 대해
