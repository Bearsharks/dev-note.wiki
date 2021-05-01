**HyperText Mark-up Language**
하이퍼 텍스트를 어떻게 보여줄지 정의하는 마크업 언어 하이퍼 텍스트는 하이퍼 링크를 통해 그래프 처럼 엮여 있는 웹문서를 말한다.

# Convention
읽기 쉽도록 유지보수하기 쉽도록 에러를 방지하기 위해서 등등의 이유로 HTML작성 규칙 정한다.
간략한 규칙
* 소문자를 쓴다. 
* 애트리뷰트는 큰따옴표로 묶는다.
* 스크립트는 body 태그의 중간에 쓰지 않는다.
* 중첩마다 들여쓰기를(1탭) 사용하고, 1탭은 공백 4칸으로 정한다. 
* 빈줄은 한 의미를 구분하기위해 사용하며, 1줄을 초과하지 않는다.
* 기본 인코딩은 utf-8을 사용한다.
* 클래스와 스타일 어트리뷰트는 태그의 맨 마지막에 둔다.
* 폼요소는 다음과 같이
```html
<form>
<fieldset>
    <legend>그룹정보</legend>
    <label for="user">아이디</label> <input type="text" id="user" name="user">
    <label for="options">선택</label>
    <select id="options" style="width:100px">
        <option>선택1</option>
        <option>선택2</option>
    </select> 
    <button type="submit">전송</button>
</fieldset>
</form>
```
* 기타등등

좋은 예 : https://nuli.navercorp.com/upload/2020/6672a2b7-abdd-411e-8a50-362911bc7999_Coding_Conventions_for_Markup.pdf






# Sematic tags
SEO나 접근성을 위해 의미를 더해주는 태그 
* header, footer 헤더 풋터
* nav 네비게이션이다.
* section 구역
* article 독립된 컨텐츠
* main 페이지의 주된곳 하나만 사용하는게 일반적
* aside 부가정보들 주로 사이드바 
등등이 있다.