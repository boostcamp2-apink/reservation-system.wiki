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
template으로 쓰기에는 적합한지 모르겠음


## 함수표현법에서 애로우 함수로
함수내부에서의 this는 원래 실행할 때 결정된다.  
하지만 애로우 함수를 사용하면 그 함수가 정의될 때 this가 결정 된다.
```javascript
this.root.on("click",".btn",this.callback.bind(this));
```
```javascript
this.root.on("click",".btn", e => this.callback(e));
```

# Import

## es6 import
ES6의 import는 내부적으로 commonjs방식을 따른다.(???)
### 모듈

es5에서 모듈을 만드려면 IIFE방식으로 만든 후 밖에서 필요한 함수만 return해서
밖으로 빼내는 방법을 사용했다.  
코드가 직관적이지않고 깔끔하지도 않았다.

```javascript
var module = (function () {
     var privateVariable;  // private처럼 쓸 수 있음

     var privateFunction(){

     }

     // IIFE방식
     var publicFunction = function(){
        console.log(a);
        privateFunction();
     }

     return {
        publicFunction: publicFunction
     }
})();
module.publicFunction();
```

이 것이 IIFE방식이고 깔끔하지 않다. 여기서 var privateVariable 과 prviateFunction을 사용
할수 있는 이유는 자바스크립트가 클로저를 지원하기 때문이다.  
MDN에서는 클로저를
>클로저는 독립적인 (자유) 변수를 가리키는 함수이다. 또는, 클로저 안에 정의된 함수는 만들어진 환경을 ‘기억한다’.


라고 정의하고 있다.

es6에서는 모듈을 file단위로 만들 수 있다.
```javascript
// module.js
import $ from "jquery"

let root; // private처럼

export function init() {
    root = '.section_visual';
    setEvent();
} // 필요한 함수를 export

export function unused(){
    ...
}

function setEvent(){ // private 처럼
    ...
}

// entry.js
import * as module from "./module"
module.init();
```
여기서 import * as module 를 쓰는 이유는 webpack에서 지원하는 tree shaking을 사용하기
위함이다.  
unused 함수는 밖에서 쓰이지 않는다.  
그 것을 webpack이 감지하여 쓰지 않는 함수는 export를 빼서 bundle된 js에 export를 시키지 않는다.
webpack --optimize-minimize 옵션을 쓰면 bundle된 js에 코드가 들어가지 않는다  
그리고 root와 setEvent를 private처럼 쓸수 있는 이유는
entry.js 에서 module을 import할 때 export되는 함수만 가져 오기 때문에 (???)

### 컴포넌트

```javascript

var Component = function(root){
    this.root = $(root);
    this.a = 10;
    this.init();
}

Component.prototype.init = function(){
    this.setEvent();
}
Component.prototype.setEvent = function(){
    this.root.on("click",".btn",this.callback.bind(this));
}

```

```javascript
// component.js
export class Component {

    constructor(root){
        this.root = $(root);
        this.a = 10;
        this.init();
    }

    init(){
        this.setEvent();
    }

    setEvent(){
        this.root.on("click",".btn", e => this.callback(e)); // arrow function
    }
}

// entry.js
import Component from "./component.js"
let component = new Component("#root");
```
prototype을 쓰지 않고 class를 사용하여 간결하게 component를 만들 수 있다.
