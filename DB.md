# relataion 
* 2차원 테이블을 relataion이라고 한다 릴레이션은 tuple과 attribute로 구성되어 있다.  
* tuple은 테이블의 한 행을 말하며 각 행을 구성하는 요소들은 어트리뷰트로 구분한다.  
* relation의 degree는 그 relataion의 attribute의 갯수다.
* cardinality는 tuple갯수이다.
* schema는 릴레이션이 어떤 attributes을 가져야하는지 정의한다. attributes는 그 릴레이션의 스키마를 표현한다.

## Functional Dependency
어떤 Relation을 R이라고 하자 그리고 R의 attribute로 a,b,c,d,e가 있다.
a,b로 c d e를 결정 할 수 있을 때 c, d, e는 a,b에 함수적으로 종속한다.  
(a,b) -> c 와 같이 표현한다.  
* closure : 어떤 집합이 있을 때, 그 집합에서 함수적으로 종속하는 것을 그 집합에 포함시키는것을 반복하여 얻을 수 있는 degree가 가장 큰 집합 {a,b}+ 와 같이 표현함   
위의 예에서는 {a,b}+ = {a,b,c,d,e}이다.

## key
어떤 R의 attr 집합의 클로저가 R과 같다면 그 집합을 key라고 한다.

# 관계 대수와 연산자들

# 관계형 데이터베이스의 각종 제약사항들
 
# 정규화

# 각종 연산과 조인

# SQL
## 기본

## 뷰

## 트랜잭션