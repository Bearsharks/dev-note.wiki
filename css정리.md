# html에 css 연동방법
```
링크
<link rel="stylesheet" href="css/style.css">
임베드
<style>
      h1 { color: red; }
      p  { background: aqua; }
</style>
인라인
<h1 style="color: red">Hello World</h1>
```
임베드나 인라인을 이용하는 것보다 링크로 html에서 스타일을 분리하는 것을 추천

# 선택자
여러개 선택 : , 바로뒤형제 : + 바로뒤형제들 : ~   
[attr=""] += *=  
선택된 것 중 처음인것과 마지막 중간 : first-child last-child nth-child(n)  
선택된 것 중 같은 형제들 중 맨 처음에 등장하는 것 맨 나중에 등장하는 것:first-of-type last-of-type  
n을 늘려가면서 수식과 같은 것:nth-of-type(An+B)  
형제들중 유일한것:only-of-type  
자식이 없는:empty  
