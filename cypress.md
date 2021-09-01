**E2E 테스팅 도구**  
브라우저에서 직접 실행하기 때문에 실제로 앱을 사용하는 것과 유사하게 테스트 할 수 있다.  
실제 화면을 보면서 코드작업을 할 수 있는 특징이 있다 테스트 별로 기록을 남겨 해당 테스트가 실행 된 후의 앱의 상태를 바로 확인 할 수 있기 때문.

# 설치 및 실행방법
```
npm install cypress --save-dev
npx cypress open
```
기본적으로 다른 테스트 라이브러리와 비슷한 방식으로 테스트 한다. 사용자의 동작을 흉내내서 자동으로 테스트를 진행한
```
//test example 
describe('사진앱 테스트', () => {
    it('처음 실행 시 로딩화면이 보인다.', () => {
        //프로미스를 만들고 이것이 실행되고 다음
        let releaseRequest;
        const trigger = new Promise((resolve) => {
            releaseRequest = resolve;
        });

        //요청을 하면 가로채서 가지고 있다가 releaseRequest를 실행해야 요청이 전달되도록 함.
        cy.intercept('data-url', (request) => {
            return trigger.then(() => {
                request.reply();
            });
        });

        cy.visit('http://localhost:8080/');

        cy.get('.Loading').should('be.exist').then(() => {
            //테스트 실행 후 응답을 요청한다.
            releaseRequest();
            //그리고 테스트를 진행하기 때문에 순서를 보장한다.
            cy.get('.Loading').should('not.exist');
        });
    });
```
