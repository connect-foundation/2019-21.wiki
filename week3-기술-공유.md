# week 3 기술 공유

# PropTypes in React

react에서 function component를 사용하는 경우 props를 다룰때 두가지 방법을 사용한다.

```js
function SomeComponent(props) {
    const { value } = props;

    return <div>{value}</div>;
}
```

또는

```js
function SomeComponent({ value }) {
    return <div>{value}</div>;
}
```

이 두 방법을 비교했을때 각각 장단점이 있다

첫번때 방법의 경우 props 인자를 그래도 인수로 받으므로 아래처럼 스프레딩 연산자를 이용하여 props를 간편하게 보낼 수 있다.
하지만 이 컴포넌트를 사용할때 함수의 시그네쳐만 보고 어떤 props를 사용하는지 알 수 없다.

```js
function SomeComponent(props) {
    const { value } = props;

    return <div {...props}>{value}</div>;
}
```

반면 두번째 방법의 경우 구조 분해 할당으로 props를 인자로 받았으므로, 함수의 시그네쳐만 보고도 어떤 props를 사용하는 지 알 수 있다. 하지만 전체 props를 넘기는 경우에는 구조 분해 할당 된값을 다시 object로 묶어야하는 단점이 있다.

또한 이 두가지 방법 모두 props에 대해서 타입 체킹을 하지 않기때문에 발생하는 단점을 모두 가지고있다.

그렇다고 TypeScript를 쓰기에는 부담스러울때 쓰는것이 바로 `PropTypes`이다.

react에서 지원하는 모듈로 컴포넌트의 props의 타입 체킹을 해준다

다음은 proptypes를 적용한 컴포넌트이다

```js
import PropTypes from "prop-types";

function SomeComponent(props) {
    const { value } = props;

    return <div>{value}</div>;
}

SomeComponent.proptypes = {
    value: PropTypes.number,
};
```

주의할점은 컴포넌트 객체의 추가되는 프로퍼티명이 `proptypes` 라는 점이다. `PropTypes`가 아니다.

또한 proptypes를 사용했을때 컴포넌트의 자식을 강제할수 있다.

```js
import PropTypes from 'prop-types';

function SomeComponent(props) {
    const { children } = props;

    return <div>{children}</div>;
}

SomeComponent.proptypes = {
     children: PropTypes.element.isRequired
}


function OuterComponent(props) {
    const { value } = props;

    return (
        <SomeComponent>
            <div>{value}</div>
        <SomeComponent>;
    );
}
```

또한 `defaultProps`를 이용하여 props의 기본값을 지정할 수 있다.

```js
OuterComponent.defaultProps = {
     value: 10;
}
```

# reference

-   https://reactjs-kr.firebaseapp.com/docs/typechecking-with-proptypes.html

-   https://blog.bitsrc.io/understanding-react-proptypes-type-checking-in-react-9648a62ce12e
