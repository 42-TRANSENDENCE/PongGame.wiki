## 리액트 함수 컴포넌트와 ES6 클래스 컴포넌트
컴포넌트를 정의할 떄 쓸 수 있는 가장 간단한 방법은 JS함수를 작성하는 것이다.
```JavaScript
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}
```  
이런식으로 작성하는 것이 함수 컴포넌트이고, 클래스 형식으로도 정의할 수 있다.
```JavaScript
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```
render는 멤버함수이며 JS에서 클래스 내 메서드는 function키워드가 생략될 수 있다.  
React에서 두 유형의 컴포넌트는 동일하지만 각각의 컴포넌트에는 몇 가지 추가 기능이 있다.

## 리액트와 순수함수
- 순수함수 :  
함수형 프로그래밍에서 나오는 개념으로 부수효과가 없는 함수를 의미한다.  
부수효과란 외부의 상태를 변경하거나 함수의 전달인자의 상태를 직접 변경하는 것을 의미한다.
즉 순수함수는 동일한 인자를 주었을 때 항상 같은 값을 반환하면서 외부의 상태를 변경하지 않는 함수를 의미한다.
```JavaScript
function add(a,b){
    return a + b;
}
var c = 10;
function add2(a,b){
    return a + b + c;
}
```  
여기서 add2함수는 c의 값에 따라 실행 시 결과가 달라지기 때문에 순수함수가 아니다.
- 리액트 컴포넌트와 순수함수  
 함수 컴포넌트나 클래스 컴포넌트나 자체 props를 수정하면 안 된다.  
 유연한 React에 엄격한 한 가지 규칙이 있는데, '자신의 props를 다룰 때 순수함수처럼 동작해야한다.'라는 규칙이다.  
React 컴포넌트는 state라는 개념을 통해 위 규칙을 위반하지 않고 작동한다.

## State와 생명주기
```JavaScript

```
```JavaScript
```

## React Event
리액트에서는 JSX요소에 event_handler를 추가할 수 있는 기능이 있다.
이벤트는 click, hover, form input에 focus하는 등의 동작에서 발생한다.