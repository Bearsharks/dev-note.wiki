UI를 눈으로 테스트 할 때, 실제로 클릭해가며 상태를 만들어주지 않아도, 그 상태에 대한 UI모습을 바로바로 확인하게 해주어 테스트를 효율적으로 할 수 있다. 또한 테스트하면서 컴포넌트 문서화도 동시에 이뤄지는 장점도 있다.

# 간단 사용법
```
// stories/Navigation.stories.js
...
//아래와 같은 패턴을 적용한다. props로 넘겨줄 것들을 오브젝트전개로 넘겨주고 있다. 
const Template = (args) => <RecoilRoot><Navigation {...args} /></RecoilRoot>;
// export 한 것들은 해당 스토리 하위항목들(permutation)로 보여진다. Default.args에 통해 각각 상태를 지정해준다. 
export const Default = Template.bind({});
Default.args = {
    
};
...
```
# 주의사항 
스토리북을 활용한 컴포넌트개발에서 주의할 점은 어떤 컴포넌트에서 하위컴포넌트를 그리려고 할 때, 그 컴포넌트에 필요한 데이터가 없는 경우이다. 주로 데이터는 상위컴포넌트에서 하위컴포넌트로 전해지기 때문에, 스토리에서 데이터를 전달해주는 상위컴포넌트 없이 해당 컴포넌트를 그리면 그 컴포넌트가 하위 컴포넌트에 필요한 데이터를 가지고 있지 않기 때문에 문제가 발생한다.

이를 해결하기 위한 방법으로는 
1. 스토리를 구성해야하는 컴포넌트(적당히 크기를 갖고, 시각적요소를 담당하는 컴포넌트)는 최대한 순수함수로 유지한다.
2. 그렇지 않은 컴포넌트는 최대한 상위에 위치 시킨다. 스토리북으로 관리하는 크기보다 더 큰 컴포넌트쪽까지로 
3. 그 것이 불가능하다면 상태관리 라이브러리를 활용하여 상태를 전역으로 바꾸는걸 고려해본다. 래퍼컴포넌트를 만들고 이 래퍼컴포넌트에 대해 스토리를 만든다.

# recoil을 사용하는 컴포넌트를 테스트 하기
위의 주의사항에서도 언급했지만 기본적으로 스토리북은 하위 컴포넌트를 그릴 뿐 해당 컴포넌트의 상태를 변경 할 수 없다.  
이런 이유로 recoil로 상태를 받는 컴포넌트들은 추가로 다른 처리를 해줘야 한다.  
 이를 해결하기 위해 HOC를 만들어 children으로 해당 컴포넌트를 추가하고, props로 상태를 전달하고 그 정보로 recoil상태를 변경하여 처리한다.

```
// stories/Navigation.stories.js
...
function NavigationWrapper(props) { 
    const setNavActive = useSetRecoilState(isNavActive);
    useEffect(() => {
        setNavActive(props.isActive);
    }, [setNavActive, props.isActive]);
    return (
        {props.children}//recoil에서 상태를 받는 네비게이션 컴포넌트
    );
}
...
```

