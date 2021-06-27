대표적인 Version Control System 중 하나

# commit convention
```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

- type : 아래의 표 참고
> |type|desc|
> |----|----|
> |fix|버그 수정|
> |feat|기능 추가|
> |design|디자인 수정|
> |build|빌드 관련 수정|
> |docs|문서 수정|
> |style|코드 변경 없는 단순 변경사항|
> |refactor|리펙토링|
> |perf|퍼포먼스 개선|
> |test|테스트 관련 사항|
> |chore|기타 등등|

- [optional scope] : 어디가 변경되었는지 힌트로 남김 선택적으로 추가 - 클래스 이름이나 메소드 이름 등을 명시해도 되고, 특정 모듈이나 기능명도 괜찮고, 작업종류도 괜찮고, 정하기 나름이다.

- [optional body] : 변경 이유와 달라진 것에 대해 설명함 

- [optional footer(s)] : 기타 사항이나 BREAKING CHANGE를(api의 중대한 변경이 있다는 것을 알리는) 안내하거나 이슈번호를 적어 어떤 이슈를 해결했는지 명시 할 수 있다.

