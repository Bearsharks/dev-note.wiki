자바스크립트에 타입을 더해서 컴파일러와 각종 개발도구들이 코드차원에서 더 많은 실수를 방지하게 도와줄 수 있다는 장점

# 1. type
* Boolean Number String
* Array sometype[]
* Tuple [sometype, sometype]
* Enum {One, Two, Three}
* Any : 어떤 타입이든 상관없다는 것 주로 다른 자바스크립트모듈을 사용 할 때 적용한다. 타입스크립트 내에서는 권장하지 않음 
* Void Null Undefined
* Never : 반환하지 않는 함수에 사용(무한루프, 에러를 발생 시키는 함수 등)
* Object : non-primitive 타입을 나타냄