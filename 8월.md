#### 2021-08-23


IntersectionObserver는 옵저버에 등록한 dom 요소가 뷰포트와 교차하고 있는지 감지하여 생성자 호출 시 등록한 콜백을 실행한다.  
지연 로딩이나 무한 스크롤링 등등을 구현하는데 활용 할 수 있다.  
```
//무한 스크롤링을 구현 wrapper의 첫번째 노드를 옵저버에 등록하고
//등록한 노드가 교차할때마다. 옵저버에서 그 노드를 더 이상 관찰 하지 않도록 하고 새로운 노드를 형제로 마지막에 추가한다.
afterLoaded = () => {
    const wrapper = document.querySelector(".wrapper");
    //아래와 같이 생성한다. 콜백함수는 두가지 인자를 갖는다. 
    //첫 번째인자는 교차하고있는 dom요소들에 대한 정보이며, 두 번째 인자는 옵저버 자신이다.
    const observer = new IntersectionObserver((entries, observer) => {
        entries.forEach(entry => {
            if (!entry.isIntersecting) return;
                render(ImageList(), wrapper);
                observer.unobserve(entry.target);
                observer.observe(wrapper.lastChild);
            })
        });
    observer.observe(wrapper.firstChild);
}
```
entrie는 boundingClientRect, target(교차한 그 Dom요소), isIntersecting(교차여부) 등의 정보를 담고 있다.

####2021-08-24

## 세션/쿠키 로그인
1. 첫 요청에서 서버는 쿠키를 확인한다. 토큰이 유효하면 초기화면으로 리다이렉트한다.
2. 유효하지 않다면 로그인화면으로 리다이렉트한다.
3. 서버는 쿠키에 저장된 토큰을 키로 하여 각 사용자의 정보를 가져 올 수 있다.
4. 사용자는 회원가입을 통해 서버에 회원정보를 넘겨준다.
5. 사용자는 회원가입을 통해 서버에 등록한 아이디와 비밀번호를 통해 로그인한다.
6. 서버는 로그인 요청 시 사용자별 토큰을 생성하고 이 토큰을 쿠키에 저장하고 클라이언트에 초기 화면으로 리다이렉트하라고 응답한다.

#### 2021-08-26
## DDD 도메인 주도 개발
객체를 도메인별로 구성하여 전체 시스템을 구성해가는 개발방식
각 도메인 별로 같은 객체라도 다르게 사용 할 수 있기 때문에 도메인별로 각 행동을 다르게 규정하게 된다.

## 아키텍처
1. 개발은 이로운 가치를 유저에게 전달하는 소프트웨어를 만드는 것이고, 유저에게 전달 한 이로운 가치를 유저의 경험으로 측정된다. 그렇기 때문에 개발자는 사용자 경험을 최대화 하는 것을 목표로 하게된다.
3. 아키텍처는 개발자의 목표달성을 효율적으로 이뤄지게하는 개발자 선택의 기준이다.
4. 사람은 고정되어 있지 않으므로 UX역시 유동적이고, 따라서 서비스의 목표도 계속해서 변화하게 된다. 그리고 이 것은 지속적인 개발을 통해 보완한다.
5. 아키텍처도 소프트웨어가 계속해서 변화하기에 결국 현재 아키텍처를 유지하는 것이 현재 목적과 미래의 변화예측에 따라 아키텍처를 변화하는 비용이 더 저렴해지면 아키텍처도 변해야 한다.


아키텍처는 [원칙](개발-원칙)에 맞춰 선을 정해주는 것이다. 그리고 각 영역이 명쾌할수록 좋은 아키텍처이며 애매할수록 나쁜 아키텍처이다.
개발자의 영역이 명쾌하다면 선택이 쉽고 선택이 쉽다면 효율적으로 유저에게 더 나은 가치를 전달할 수 있기 때문이다.

#### 2021-08-27
##이벤트루프와 테스크큐

### 테스크큐
테스크큐는 마이크로 테스크 큐와 매크로 테스크 큐 두 종류가 있다. promise의 then catch finally는 마이크로 테스크 큐에 작업을 집어넣는다.
그 외엔 주로 매크로 테스크 큐에 넣는다.

### 이벤트루프
테스크큐가 비어있지 않으면 이벤트큐는 테스크큐에서 작업을 꺼내서 메인스레드에서 실행시키는 것을 반복한다.  
이벤트루프는 인터럽트를 하지는 않고 그저 메인스레드에 작업이 없을 때, 테스크 큐에서 새로운 작업을 꺼내서 메인스레드에 일을 시키는 역할을 한다.

이벤트루프는 콜스텍이 비게 되면 우선적으로 마이크로 테스크 큐의 작업을 먼저 실행하고, 렌더링하고, 매크로 테스크 큐의 작업을 콜스텍에 넣는다.
이 것을 계속 반복한다. 

#### 2021-08-28
z-order는 부모의 z-order에 의해 제한된다.

position:fixed를 사용하거나 부모의 z-order 속성을 없애거나 자식으로 두지 않으면 해결된다.

opacity나 transform 속성은 새로운 그리기 맥락을 생성한다. 

#### 2021-08-29

## Package-lock.json
사용하는 모듈의 정확한 버전정보를 가지고 있는 파일로 패키지 설치 시 동일한 환경을 구성하게 해준다.  
package.json은 사용하는 모듈들과 그 모듈들의 버전범위에 대한 정보를 가지고 있으므로, package.json만을 보고 설치한다면, 특정 모듈의 버전이 달라서 문제가 생길수 있다.  
package.json와 Package-lock.json를 나눠놓은 이유는 정확한 버전을 package.json에 기록한다면 모든 모듈들이 업데이트 할 때 마다 추적해서 package.json를 업데이트 해야하기 때문

## package.json
패키지 이름 설명 홈페이지 의존 라이센스 연락할곳 등등 패키지 정보를 담는 곳

## package.json에서 dependencies와 devDependencies의 차이
개발일때만 의존하는 것을 dev에 넣음 바벨 웹팩 테스트 등

## require import 차이점
둘 다 다른 파일에서 값을 가져오지만, 차이점은 import는 골라서 가져올 수 있고,
require는 항상 모두 불러온다. require은 commonjs 스펙이고
import는 es6 스펙이다.

## 클로저와 클로저 사용이유
가비지 콜렉팅하는 방식을 이용해서 현재 참조 하고 있는 것은 제거되지 않으므로,
a 함수에서 b 함수를 반환하게 하고 b 함수에서 a함수에서 선언한 것을 참조하게 함으로써
원래 함수 실행이 끝나면 해당 함수에서 선언한 것은 모두 지워지게 되지만 b함수가 참조하고 있으므로
제거되지 않고, 이 것들은 b함수에서만 접근 할 수 있다.  
이렇게 private를 따라 할 수 있다. 아래는 클로저로 싱글턴 패턴을 구현한것

```
function singleton() {
    let unique = {
        name: 'unique',
        greeting: () => {
            console.log(`hi! my name is ${unique.name}`);
        },
        append: (str) => {
            solo.name += str;
        },
        doSomething: () => {
            solo.append(1);
        }
    }
    let instance;
    function init() {
        instance = {
            greeting: unique.greeting,
            doSomething: unique.doSomething
        }
    }
    return function () {
        if (!instance) init();
        return instance;
    }
};
const getSingletonObject = singleton();
const a = getSingletonObject();
const b = getSingletonObject();
```


## 가비지 콜렉팅
### 쓸기 방법 
1. 접근 가능한 것 표시
2. 접근 가능한 것에서 접근 가능 한 것 표시
3. 이를 반복하여 표시되지 않은 것을 모두 제거하는 방법
표시할때 메모리가 변하면 안되기 때문에 수행 중 다른 작업이 불가능함

### 삼색 표시 방법
프로그램이 중간에 멈추지 않도록 점진적으로 가비지 콜렉팅을 수행하는 방법


1. 접근 가능한 것 회색으로 표시 나머지는 흰색으로 표시
2. 회색인 것을 골라 검은색으로 표시하고 이 값에서 접근 가능한 것은 회색으로 표시
3. 회색이 없을때까지 이를 반복하고 회색이 없다면 모든 흰색을 제거함.
4. 중간에 멈추면 회색인 것에서 다시 시작하면 된다.
- 문제점 : 
1. 가비지 콜렉팅을 수행하면서 b가 검은색으로 c는 흰색으로 표시되었다.
2. 가비지 콜렉팅이 멈추고 인 상태에서 a->b 가 a->c로 변경되었다고 하자.   
3. 다시 가비지 콜렉팅이 수행되면, 참조 중인 c가 삭제되어 버린다.  
이를 방지하기 위해 어떤 값이 참조되면 그 값을 회색으로 바꾸어준다. 여기서 참조된 C는 흰색에서 회색으로 바뀐다.

## 프로그래밍 패러다임

### 1. 구조적 프로그래밍 패러다임
제어흐름을 순차적으로 진행되도록 강제함 (goto 사용 금지)

### 2. 객체지향적 프로그래밍 패러다임
제어흐름이 클래스에 지정된대로 진행되도록 강제함(함수포인터 사용금지)

### 3. 함수형 프로그래밍 패러다임
변수 할당을 하지 않도록 강제함(할당문 사용 금지)

#### 객체지향과 함수형의 차이
변수할당을 금지했는지 함수포인터사용을 금지했는지가 차이점


## 타입스크립트에서 offscreencanvas타입오류날때
npm i @types/offscreencanvas  
한다.

## 타입스크립트로 웹워커 코딩하기
comlink 라이브러리와 worker-loader를 사용한다.

webpack.config.js에  
const WebWorkerPlugin = require('worker-plugin');로 플러그인으로 불러와서  
plugins에 new WebWorkerPlugin();을 추가한다.   
혹은 webpack5를 사용하고 있다면 new Worker(new URL('./worker.js', import.meta.url));와 같은 방식으로 웹워커 코드를 번들링 할 수 있다.


아래와 같이 사용한다.
```
//worker.ts
import { expose } from 'comlink'
async function doSomething(data) {
    const canvas = data.canvas;
    const imageInfos = data.imageInfos;
    ...
}
const worker = {
    doSomething
}
export type MosaicWorker = typeof worker;

expose(worker);

//main.ts
    ...
    const worker = new Worker('./MosaicMaker2', { name: "mosaworker", type: 'module' });
    const { doSomething } = wrap<import('./worker').MosaicWorker>(worker);
    const data = { canvas: offscreen, imageInfos: imageInfos };
    doSomething(transfer(data, [data.canvas as any]));
    ...
```