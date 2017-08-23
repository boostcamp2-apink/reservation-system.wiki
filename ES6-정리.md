# ES6 정리

## LET 과 CONST
ES5에서의 VAR는 함수 scope이기 때문에 다음 예시와 같은 문제점을 지니고 있었다.

```javascript
function Test() {

    var a = 1;
    if(true) {
        var a = 2;
        var b = 3;
    }
    console.log(a);
    console.log(b);
}
Test();
```
위의 코드는 2  3 을 출력한다.
let은 block scope이기 때문에 이러한 문제점을 고칠 수 있다.
또한 상수는 const로 쓸 수 있다. 
let을 babel로 돌렸을 경우 단순히 var로 바뀌는 것으로 보아 transpiling하기전에 검사하는 것으로 보인다.

## IIFEs(즉시 호출되는 함수 표현식)에서 Block으로
ES5에서 함수를 block scope으로 제한하기 위해서는 IIFE를 사용하여야 했다.
```javascript
(function () {  // 열기 IIFE
    var tmp = ···;
    ···
}());  // 닫기 IIFE

console.log(tmp); // ReferenceError
```

하지만 ES6에서는 let이나 const를 사용하여 간단하게 고칠 수 있다.

```javascript
{  // 블럭 열기
    let tmp = ···;
    ···
}  // 블럭 닫기

console.log(tmp); // ReferenceError
```

## Template literals
### 문자열 보간
이러한 코드를
```javascript
function printCoord(x, y) {
    console.log('('+x+', '+y+')');
}
```
이렇게 바꿀 수 있다.
```javascript
function printCoord(x, y) {
    console.log(`(${x}, ${y})`);
}
```

### 멀티라인 문자열
```javascript
const HTML5_SKELETON = `
    <!doctype html>
    <html>
    <head>
        <meta charset="UTF-8">
        <title></title>
    </head>
    <body>
    </body>
    </html>`;
```

## 함수표현법에서 애로우 함수로