# 프로그래밍 패러다임
프로그래밍 패러다임은 프로그래머에게 프로그래밍의 관점을 갖게하고 결정하는 역할을 한다.
- 명령형 프로그래밍: 프로그래밍의 상태와 상태를 변경시키는 구문의 관점에서 연산을 설명하는 방식
  + 절차지향 프로그래밍: 수행되어야 할 연속적인 계산 과정을 포함하는 방식 (C, C++)
  + 객체지향 프로그래밍: 객체들의 집합으로 프로그램의 상호작용을 표현 (C++, Java, C#)
- 선언형 프로그래밍: 어떤 방법으로 해야 하는지(How)를 나타내기보다 무엇(What)과 같은지를 설명하는 방식
  + 함수형 프로그래밍: 순수 함수를 조합하고 소프트웨어를 만드는 방식 (클로저, 하스켈, 리스프)
    
## 명령형과 선언형의 프로그래밍 비교
- 명령형: 알고리즘을 명시하고 목표는 명시 안함.
- 선언형: 알고리즘 명시하지 않고 목표만 명시.

### 선언형 HTML 코드
```js
/*
아래 html 코드를 보면, "어떻게"가 아닌 "무엇"을 하고 싶은지를 나타낸다.  
웹브라우저가 html을 어떻게 파싱하는지는 염두에 두지 않는다.  
headr와 paragraph를 웹사이트에 보여주고 싶다는 것만 명령하면 된다.
*/

<article>
  <header>
    <h1>Declarative Programming</h1>
    <p>Sprinkle Declarative in your verbiage to sound smart</p>
  </header>
</article>
```

### 명령형 코드와 선언형 자바스크립트 코드 비교
```js
// 명령형
function double (arr) {
  let results = []
  for (let i = 0; i < arr.length; i++){
    results.push(arr[i] * 2)
  }
  return results
}

function add (arr) {
  let result = 0
  for (let i = 0; i < arr.length; i++){
    result += arr[i]
  }
  return result
}

$("#btn").click(function() {
  $(this).toggleClass("highlight")
  $(this).text() === 'Add Highlight'
    ? $(this).text('Remove Highlight')
    : $(this).text('Add Highlight')
})


// 선언형
function double (arr) {
  return arr.map((item) => item * 2)
}

function add (arr) {
  return arr.reduce((prev, current) => prev + current, 0)
}

<Btn
  onToggleHighlight={this.handleToggleHighlight}
  highlight={this.state.highlight}>
    {this.state.buttonText}
</Btn>
```

**"명령형 프로그래밍은 어떻게 할 것인가 이고, 선언형 프로그래밍은 무엇을 할 것인가 이다."**

## 함수형 프로그래밍 
### 배경설명

### 함수형 프로그래밍에 필요한 개념

-불변성
  - 순수함수
  - 데이터를 변환하는 방법
-고차함수 (HOF)
  - 1급 객체, 1급 함수
- 커링
- 재귀
  - 재귀 예제
- 합성함수
- 전체 예제 

## 왜 함수형 프로그래밍을 배워야 할까?
![](https://user-images.githubusercontent.com/6733004/46247710-5ce5fb00-c44a-11e8-9400-16dd44626820.png)

- 순수 함수 (Pure functions)
- 합성 함수 (Function composition)
- 공유 상태를 피하라 (Avoid shared state)
- 상태 변화를 피하라 (Avoid mutating state)
- 부작용을 피하라 (Avoid side effects)

*"일반적인 프로그래밍은 그냥 생각하면 되는 것이고, 함수형 프로그래밍은 기존과 다르게 생각하는 방법을 알려줄 것이다. 그러므로 당신은 아마도 예전 방식으로 절대 돌아가지 않을 것이다."*  

생각이 바뀌면 다양한 시각으로 문제를 바라볼 수 있으며 더욱 유연하게 프로그래밍이 가능해진다.



> [프로그래밍 패러다임](https://ko.wikipedia.org/wiki/%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D_%ED%8C%A8%EB%9F%AC%EB%8B%A4%EC%9E%84)

https://ko.wikipedia.org/wiki/%ED%95%A8%EC%88%98%ED%98%95_%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D

https://github.com/chocoma87/ToyProject/wiki/%EA%B0%9C%EB%B0%9C%EC%9D%BC%EC%A7%80-6-(Imperative-vs-Declarative-Programming)

https://engineering.linecorp.com/ko/blog/detail/244

https://github.com/search?q=org%3AFEDevelopers+%ED%95%A8%EC%88%98%ED%98%95&type=Wikis

https://codeburst.io/functional-programming-in-javascript-e57e7e28c0e5

https://www.sitepoint.com/lodash-features-replace-es6/

https://sungjk.github.io/2017/07/17/fp.html