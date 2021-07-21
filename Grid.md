css 레이아웃 방법
정사각형으로 구성된 가상의 표에 아이템들을 배치하는 느낌으로 레이아웃을 구성 할 수 있다. 

# 컨테이너 
```
.container {
    display: grid;
    /* fr은 fraction 비율에 맞게 분할한다.*/
    /* 영역크기에 지정된 갯수만큼 행이나 열을 생성한다.*/
    grid-template-columns: 1fr 200px 2fr auto;
    /* 최소 100, 최대는 알아서 최대에 맞게 4개로 분할된 행을 생성한다. */
    grid-template-rows: repeat(4, minmax(100px, auto));
    /* auto-fill : 최대로 채울 수 있을만큼 채운다. auto-fit : 부족하면 늘려서 꽉채운다.*/
    /*grid-auto-rows: repeat(auto-fill, minmax(100px, auto)); 갯수를 처음부터 알지 못하면 template 대신 auto를 사용한다.*/
    gap: 10px 20px; /* 행 열순 */

    /*자동 채우기 row 행기준으로 더 못들어가면 다음 행에 추가, column, dence 채우다 남은자리에 들어갈 수 잇는 녀석들을 채움 */
    grid-auto-flow: dense;
    & > div{
          { grid-column: auto / span 3; } /* 3열짜리 크기의 아이템 grid auto flow에서 지정한대로 자동으로 위치 지정 */
    }

    /* 한 셀에 대해서*/
    /*열 정렬방식지정  stretch, start, end, center */
    align-items: stretch;
    /*행 정렬방식지정  stretch, start, end, center */
    justify-items: stretch;

    /* 전체 표에 대해서*/
    /*세로 정렬방식지정  stretch, start, center, end, space-between, space-around, space-evenly*/
    justify-content: stretch
    /*가로 정렬방식지정  stretch, start, center, end, space-between, space-around, space-evenly*/
    justify-content: stretch
}
```
# 아이템
```
.item {

    grid-column: 1 / span 2; /* 숫자는 라인넘버를 의미하고 1번라인부터 1 +2번 라인까지 채우라는 의미 1번이 첫번째 라인이다. 1/3으로 써도 된다.*/
    grid-row: 1 / 2;
    /*현재 아이템을 포함하는 셀에 대한 아이템의 정렬방식*/
    align-self: stretch;
    justify-self: stretch;
}
```