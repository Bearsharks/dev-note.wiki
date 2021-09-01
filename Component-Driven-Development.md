**컴포넌트 주도 개발(CDD)**   
상태를 입력으로 받아 화면을 그리는 함수를 컴포넌트라고 하고 이 컴포넌트를 조합하여 상향식으로 앱을 구성하는 개발방식을 말한다.
마구잡이식으로 dom을 직접 조작해서 화면조작을 하려고 하면 이 요소가 저 요소에 영향을 미치고 저 요소는 이 요소에 영향을 미치면서
거미줄처럼 복잡한 구조가 생겨난다. 이런 구조는 유지보수가 힘들고 버그가 발생하기 쉽다. 컴포넌트 주도적으로 개발을 하면 관련있는 컴포넌트는 부모자식으로 묶이게되어 상호작용방식이 제한되어 복잡도가 기하급수적을 증가하는것을 방지한다. 그리고 컴포넌트가 단 하나의 역할을 하게 되고 독립적으로 구성되게 만들기 쉽다.
그렇기 때문에 재사용도 용이해지고, 팀원간의 협업하기도 편해진다.

# 리액트에서 컴포넌트를 만드는 방식

```
//component.js

//가상 Dom element를 생성한다.
export function createElement(type, props = {}, ...children) {
    if (typeof type === "function") {
        return type.apply(null, [props, ...children]);
    }
    return { type, props, children };
}

//가상dom node를 dfs로 순회하여 실제 Dom에 반영한다.
export function renderElement(node) {
    if (typeof node === "string") {
        return document.createTextNode(node);
    }
    const el = document.createElement(node.type);
    for (let propName in node.props) {
        //prop을 보고 이벤트나 attribute를 dom element에 반영한다.
    }
    node.children.map(renderElement).forEach((element) => {
        el.appendChild(element);
    });
    return el;
}

export function render(newVdom, container) {
    //실제로는 vdom에 변화가 있는 곳만 dom에 반영한다.
    container.appendChild(renderElement(newVdom));
}
```