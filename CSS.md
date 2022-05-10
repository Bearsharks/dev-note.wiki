# [[css정리]]

# 미디어 쿼리
[[반응형 웹]]의 핵심

# BEM 방법론
BEM(Block__Element--Modifier)

## BEM의 특징
* class만을 사용
* 목적에 따라 네이밍함 예를 들어 longAndGrey가 아니라 bar와 같이 모양이 아니라 목적으로 구분함
* 띄어쓰기는 -로 구분함
* 항상 Block Element Modifier 순으로 사용한다.
* Element와 Modifier는 선택적으로 사용할 수 있다.

## 1. Block
재사용 가능하고 다른 요소들을 포함하는 블록.
* 어떤 블록이 다른 블록을 포함 할 수 있고, 그 반대 역시 가능하다.
* Nesting에 제한은 없다. 

## 2. Element
블록의 분리 할 수 없는 자식. 다시 말해 자식이 없는 요소.
* 엘리먼트는 항상 블록에 포함되어야 한다.
* 엘리먼트는 엘리먼트를 포함 할 수 없다. 포함해야한다면 그것은 블록이다.
* DOM Tree와는 별개로, 스타일적으로 분리 할 수 있는지 없는지에 따라 element와 block를 구분한다. 예를 들어  
```
<div class="article">
    <!-- 섹션안에 사진을 포함하지만 스타일적으로 분리 가능하다. -->
    <div class="article__section">
        <div class="article__picture"></div>
    </div>
</div>
    <div class="article__chart"></div>
</div>

<div class="block">
    <!-- 그래서 아래와 같이 Dom구조가 바뀌더라도 스타일을 수정하지 않아도 문제 없다. -->
    <div class="article__section">
        <div class="article__chart">
            <div class="article__picture"></div>
        </div>
    </div>
</div>
```

## 3. Modifier
상태 정의. b__e가 있고, 여기서 특수한 경우를 정의하려고 사용한다. 예를 들어
```
<button class="test-btn test-btn--theme_light"/>
```
위와 같이 사용한다. 독립적으로 사용 할 수 없다.

### 정의 방식
**1. boolean방식**
* b--modifier-name
* b__e--modifier-name

**2. key-value**
* b--modifier-name_modifier-value
* b__e--modifier-name_modifier-value

※ 하나의 dom요소에 여러 개의 modifier를 적용 할 수 있지만, modifier-name이 같다면 동시에 사용 할 수 없다.
```
<!-- 잘못된 방식 theme라는 이름의 modifier를 동시에 사용함 -->
<button class="test-btn test-btn--theme_light test-btn--theme_dark"/>
```
# [[Properties]]

# [[SASS]]

# [[CSS Animation]]

# [[grid]]
