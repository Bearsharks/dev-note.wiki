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
어떤 R의 attr 집합의 클로저가 R과 같다면 그 집합은 super key라고 한다. super key 중 가장 작은 것을 key라고 한다.
key는 여러개가 될 수 있지만 하나만 선택하여야 한다. 이때 선택된 키를 프라이머리키라고 하고, 다른 키들을 후보키라고 한다.

# 정규화
1. 1차 정규화 : R의 모든 속성들을 atomic하게 만든다. 배열이나 집합같이 나눌 수 있는 것이 없어야 한다.
2. 2차 정규화 : 키의 부분집합과(키 그 자체는 아닌) 키가 아닌 집합의 부분집합이 함수 종속을 형성하지 않게 만든다. 다시 말해 부분 종속성을 제거한다.
3. 3차 정규화 : 키가 아닌 집합의 부분집합이 다른 키가 아닌 집합의 부분집합에 함수 종속을 형성하면 안된다. 키랑만 함수종속을 형성해야한다.
4. Boyce-Codd Normal Form : 모든 non-trivial functional dependencies에 대해서 (X -> Y) X는 슈퍼키여야만 한다.
 

R이 BCNF를 만족하게 하는 알고리즘 
1. R이 BCNF를 만족하면 R을 반환
2. X -> Y 때문에 문제가 되면 X+를 찾는다. X+를 R1이라 하고 R - R1 + X를 R2라고 한다.
3. S(FDs)도 R1것 R2것 분리한다.
4. R1, R2에 대해 1-3 재귀적으로 실행한 결과를 합쳐서 반환한다.


# SQL
## 기본
```
CREATE TABLE <name> (
    <list of elements> 
    <list of elements> DEFAULT <value>
    PRIMARY KEY (ele1, ele2, ...)
);		
UNIQUE와 PRIMARY KEY의 차이는 null 허용 여부와 index 생성여부 등이 있다.

DROP TABLE <name>;

attribute 추가 제거
ALTER TABLE <name> ADD
<attribute declaration>;

ALTER TABLE <name> DROP
<attribute>;

조회
select <attribute1, attribute2, ...>
from <TABLE NAME>
where <conditions>
conditions종류 : =, <, >, AND, OR, LIKE, NOT LIKE 패턴 "%ab_"

릴레이션 연산
(SFW )INTERSECT, UNION, DIFFERENCE (SFW)

조인
theta join

CROSS JOIN

암묵적 조인 이너 조인
SELECT beer
FROM Likes, Frequents
WHERE bar = ‘Joe’’s Bar’ AND Frequents.drinker = Likes.drinker;
자연 조인

Aggregations
SUM, AVG, COUNT, MIN, and MAX 등등
SELECT COUNT(DISTINCT price) 중복제거
FROM Sells
WHERE beer = ‘Bud’;

Grouping
SELECT drinker, AVG(price)
FROM Frequents, Sells
WHERE beer = ‘Bud’ AND
	Frequents.bar = Sells.bar
	GROUP BY drinker;
HAVING
SELECT beer, AVG(price)
FROM Sells
GROUP BY beer
HAVING COUNT(bar) >= 3

```
## 뷰

## 트랜잭션