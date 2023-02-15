# 리액트 함수 컴포넌트와 ES6 클래스 컴포넌트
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
## State와 생명주기