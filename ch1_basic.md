## React란 무엇인가?
- Facebook이 만든 UI 컴포넌트 라이브러리  
![](https://user-images.githubusercontent.com/6733004/44943372-45dacb80-ae00-11e8-980c-0ed739f06afa.jpg)

### 특징
- 자바스크립트 기반의 컴포넌트 기반 아키텍처
  + 템플릿언어가 아닌 자바스크립트로 컴포넌트 작성
  + 특정 관심사에 집중된 기능 블록 (관심사의 분리)
- Virtual DOM
- 단방향 데이터 흐름 지향

### Questions
- 컴포넌트
  + 컴포넌트는 프로그래밍의 한 부분을 의미하며 재사용이 가능한 최소 단위
![](https://user-images.githubusercontent.com/6733004/44943426-2c864f00-ae01-11e8-8137-882d4a6a4450.jpg)

- 컴포넌트 기반으로 개발해야 하는 이유?
  + 현대의 웹은 크고 복잡하다.
  + 복잡한 문제(개발할 시스템)를 작게 나누어서 해결하기 위해 필요하다.
  + 컴포넌트 단위로 코드를 작성하면 캡슐화(테스트 가용성, 신뢰성), 확장성, 결합성, 재사용성 같은 이점이 있다.

- 관심사의 분리
  + 각 부문이 각자의 관심사를 갖도록 컴퓨터 프로그램을 여러 부문으로 나누는 설계 원칙

- React의 관심사의 분리가 무엇을 뜻하는가?
  + 기존의 웹 개발 방식은 관심사의 분리보단 마크업, 디자인, 로직을 분리하는 기술의 분리에 가까웠다.
  + React는 기존의 방식이 아닌 컴포넌트 형태로 관심사를 분리하도록 하였다. 
![](https://user-images.githubusercontent.com/6733004/44943427-2c864f00-ae01-11e8-84b0-e013c2a4611e.png)

> React.js는 컴포넌트로써 마크업과 뷰의 로직을 createClass()의 안에 작성합니다. 하지만 마크업은 HTML이나 mustache로 작성하고 뷰의 로직은 자바스크립트로 나눠서 작성하는 기존의 방식을 취하지 않아 마음에 들지 않는 사람도 있을 것 같습니다. 이 사안에 대해 React.js의 개발자인 Pete Hunt는 “그것은 관심사의 분리(Separation of concerns)가 아니라 기술의 분리(Speparation of technologies)”라며 마크업과 뷰의 로직은 긴밀해야 한다고 언급했습니다. 거기에 템플릿의 문법으로 불필요하게 코드를 작성하는 것보다 자바스크립트로 작성하는 것이 더 좋다고 말하고 있습니다. 

- 명령형과 선언형
  + 명령형 프로그래밍
  + 선언형 프로그래밍
    + 함수형 프로그래밍
    + 반응형 (Reactive) 프로그래밍
    + http://sungjk.github.io/2017/07/17/fp.html
    + https://sungjk.github.io/2017/07/17/fp2.html
    + https://zeddios.tistory.com/303

- Virtual DOM
  + jQuery의 DOM 조작 방식에 대한 문제 개선
  + DOM에 대한 새로운 접근방식 

- 왜 Virtual DOM이 필요한가?  
  
  ![](https://user-images.githubusercontent.com/6733004/44947258-73963380-ae45-11e8-96f2-8a183e2d2d48.png)  
  + DOM에 변화가 생기면 렌더 트리를 재생성하고 이 과정에서 모든 요소들의 스타일이 다시 계산되고, 레이아웃을 만들고 페인팅을 하는 과정이 반복된다. DOM 조작이 많이 발생한다면 브라우저가 변화를 적용하기 위해 많은 연산을 해야 한다. React는 이부분을 Virtual DOM을 사용해 성능을 개선하였다.

> 1) DOM Tree 생성
>    + 브라우저의 렌더 엔진이 HTML 파싱후 DOM Tree 생성 
> 2) Render Tree 생성
>    + 노드 스타일 처리 과정 - attachment
>    + DOM 트리의 노드가 가진 `attach` 메서드를 통해 스타일 정보를 계산하고 객체 형태로 반환
>      + DOM 트리에 새로운 노드가 추가되면 노드의 `attach` 메서드가 실행 됨
>    + Render Tree 생성시에 각 요소의 스타일 처리과정이 포함되고 다른 요소들의 스타일 속성도 참조
> 3) Layout(reflow) 
>    + 스크린 좌표를 참조하여 표시 위치 결정
> 4) Painting 
>    + 렌더링된 요소에 색을 입히는 과정. 트리의 각 노드들을 거치면서 `paint` 메서드 호출

- Vritual DOM은 어떻게 동작하는가?  
  ![](https://user-images.githubusercontent.com/6733004/44947336-ac82d800-ae46-11e8-9a79-62d321843d00.jpg)  
  + Vritual DOM은 새로운 개념이 아니다. DOM 트리의 변화를 감지하여 실제 변경이 일어난 부분에 대해 오프라인 DOM에 적용하고, 모든 연산이 끝나면 최종적인 변화를 실제 DOM에 한번에 적용하는 것이다.

> - Tree Diff 알고리즘
>   + http://nillk.tistory.com/27
>   + http://guswnsxodlf.github.io/react-diff-algorithm
>   + http://book.algospot.com/estimation.html
> - 재조정(Reconciliation)
>   + https://reactjs-kr.firebaseapp.com/docs/reconciliation.html

- 단방향 데이터 흐름은 왜 필요한가?
  + React.js는 단방향 데이터 흐름을 지향한다. 양방향 데이터 바인딩을 사용할 때처럼 작성할 코드의 양이 확연히 줄거나 하지는 않지만 애플리케이션의 데이터를 관리하는 모델 컴포넌트가 있고 그 데이터를 UI 컴포넌트에 전달하는 단순한 데이터 흐름으로 이해하고 관리하기 쉬운 애플리케이션을 만들 수 있다.

![](https://user-images.githubusercontent.com/6733004/44943424-2bedb880-ae01-11e8-9689-41591e1d79a3.png)
![](https://user-images.githubusercontent.com/6733004/44943425-2c864f00-ae01-11e8-84d3-3757af3451d2.jpg)

> 과거엔 데이터가 변경되면 전체를 새로 그리는 간편하고 단순한 방법으로 애플리케이션을 구현했습니다. 현대에 들어 애플리케이션을 개발하는 방법이 많이 복잡해졌다고 생각합니다. Angular.js의 양방향 데이터 바인딩은 코드를 줄여주고 사용하기 편하지만, 규모가 커질수록 데이터의 흐름을 추적하기 힘듭니다. React.js는 근원(根源)으로 돌아가는 개발 방법입니다. 그리고 그 과정에서 발생하는 비효율적인 부분, 예를 들어 DOM 전체를 갱신해야하는 문제를 VIRTUAL DOM과 비교(diff)로 해결했습니다.

## 참고
- https://d2.naver.com/helloworld/59361
- http://han41858.tistory.com/15
- https://medium.com/@RianCommunity/react%EC%9D%98-%ED%83%84%EC%83%9D%EB%B0%B0%EA%B2%BD%EA%B3%BC-%ED%8A%B9%EC%A7%95-4190d47a28f
- https://velopert.com/3236
- https://blog.coderifleman.com/2015/06/23/learning-react-1/
- http://www.holaxprogramming.com/2018/04/15/react-optimizing-virtual-dom-explained/
