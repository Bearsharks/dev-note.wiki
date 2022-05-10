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
형제들 중 유일한 것:only-of-type  
자식이 없는:empty  

# units
크기
1. px : 화소 크기 주로 절대 단위
2. em : 기본 값의 몇 배인지 상대적인 크기 상속된 값이 10px인데 font-size:2em이면 두 배의 크기가 된다.
3. rem : 루트 대비 몇배인지
4. % : 상속된 크기의 상대적인 크기
5.  vw vh vmax vmin : 뷰포트기준 몇퍼센트인지 min max는 너비 높이 중 큰것 작은 것 기준 비율

색상
| 단위	| 사용예 |
|---|---|
|Colors	| red |
|HEX 코드 단위 (Hexadecimal Colors)	|#000000|
|RGB (Red, Green, Blue)	|rgb(255, 255, 0)|
|RGBA (Red, Green, Blue, Alpha/투명도)|	rgba(255, 255, 0, 1)|
|HSL (Hue/색상, Saturation/채도, Lightness/명도) |	hsl(0, 100%, 25%)|
|HSLA (Hue, Saturation, Lightness, Alpha)	|hsla(60, 100%, 50%, 1)|

# display
1. block 

2. inline
크기지정 불가 개행되지 않음 상, 하 여백은 line-height로 조절함

3. inline-block
크기조절되는 inline 요소