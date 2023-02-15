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
***
## State와 생명주기
React에서 props와 state는 유사하지만 다르다. state는 외부에 비공개이며 컴포넌트에 의해서 완전하게 제어되는 속성이다.
### 클래스 컴포넌트에 state 추가하기
```JavaScript
function Clock( props ) {
  return {
    <div>
      <h1>Hello, world!</h1>
    </div>
  }
}
function tick() {
  root.render(<Clock date={new Date()} />);
}
setInterval(tick, 1000);
```  
위와 같은 함수형 컴포넌트를 클래스형 컴포넌트로 변경하면서 props대신 state를 사용하도록 변경한다.
###### Step1 함수에서 클래스로
React.Component를 extend하는 class를 생성하고 render()메서드를 정의한다.
그 다음 props를 this.props로 수정한다.
```JavaScript
class Clock extends React.Component {
  render() {
    return (
      <div>
        <h1>Hello, world!</h1>
        <h2>It is {this.props.date.toLocaleTimeString()}.</h2>
      </div>
    );
  }
}
```  

###### Step2 클래스에 State 추가  
1. props키워드를 state키워드로 수정
2. Class의 생성자 추가 후 state 생성.
3. <Clock /> 태그에서 전달하는 props인 date제거
```JavaScript
class Clock extends React.Component {
  constructor(props) {
    super(props);
    this.state = {date: new Date()};
  }
  render() {
    return (
      <div>
        <h1>Hello, world!</h1>
        <h2>It is {this.state.date.toLocaleTimeString()}.</h2>
      </div>
    );
  }
}
root.render(<Clock />);
```  
###### Step3 클래스에 생명주기 메서드 추가  
컴포넌트가 많은 어플에서는 컴포넌트가 삭제될 때, 해당 컴포넌트가 사용하던 자원을 반환해주어야 한다.  
 이 Clock컴포넌트의 경우, 처음 DOM에 렌더링 될 때 마다 타이머를 설정하고, Clock에 의해 생성된 DOM이 삭제될 때 마다 타이머를 해제해주려 한다.  
 각각의 상황을 마운팅과 언마운팅이라고 한다. 클래스 컴포넌트에서 각 상황에 맞는 메서드를 사용하여 동작을 제어할 수 있다.  
&rarr;    1. Clock 클래스 내부에, state를 업데이트하는 tick()이라는 메서드를 정의하고,  
    2. Mount될 때, 이것이 1초마다 반복되도록 등록한다.  
    3. Unmount되면 등록된 동작을 제거한다.
```JavaScript
class Clock extends React.Component {
  constructor(props) {
    super(props);
    this.state = {date: new Date()};
  }

  componentDidMount() {
    this.timerID = setInterval(
      () => this.tick(),
      1000
    );
  }

  componentWillUnmount() {
    clearInterval(this.timerID);
  }

  tick() {
    this.setState({
      date: new Date()
    });
  }

  render() {
    return (
      <div>
        <h1>Hello, world!</h1>
        <h2>It is {this.state.date.toLocaleTimeString()}.</h2>
      </div>
    );
  }
}
```  
> [주의사항!] State를 업데이트를 할 때 setState()를 호출하는데, setState는 비동기적으로 업데이트 될 수 있기 떄문에, 해당 값에 의존해선 안된다.
***
## React Event
리액트에서는 JSX요소에 event_handler를 추가할 수 있는 기능이 있다.
이벤트는 click, hover, form input에 focus하는 등의 동작에서 발생한다.
### 기본동작 방지하기
리액트에서는 이벤트의 기본 동작을 방지하기 위해서 preventDefault()함수를 명시적으로 호출해야 한다.
```JavaScript
function Form() {
  function handleSubmit(e) {
    e.preventDefault();
    console.log('You clicked submit.');
  }

  return (
    <form onSubmit={handleSubmit}>
      <button type="submit">Submit</button>
    </form>
  );
}
```
 여기서 ``e``는 함성 이벤트이고, React는 합성 이벤트를 W3C명세에 따라 정의하기한다.  
브라우저 호환을 걱적할 필요가 없다.
### 함성 이벤트 객체
합성 이벤트에 대한 자세한 내용은 [여기서](https://ko.reactjs.org/docs/events.html#supported-events) 확인 할 수 있다.  
  위에서의 예시와는 다른 이벤트 중 하나인 마우스 이벤트는 아래와 같은 종류가 있다.
  ```PlainText
  onClick onContextMenu onDoubleClick onDrag onDragEnd onDragEnter onDragExit
  onDragLeave onDragOver onDragStart onDrop onMouseDown onMouseEnter onMouseLeave
  onMouseMove onMouseOut onMouseOver onMouseUp
  ```  
 위의 이름 등을 가지는 이벤트에 대해 이벤트 객체 e(정확히는 이벤트 Wrapper인 SyntheticEvent객체)가 발생하게 되고, 해당 객체를 이용하여 동작을 제오할 수 있다.
SyntheticEvent객체가 가지는 속성들은 아래와 같다.
```PlainText
boolean bubbles
boolean cancelable
DOMEventTarget currentTarget
boolean defaultPrevented
number eventPhase
boolean isTrusted
DOMEvent nativeEvent
void preventDefault()
boolean isDefaultPrevented()
void stopPropagation()
boolean isPropagationStopped()
void persist()
DOMEventTarget target
number timeStamp
string type
```