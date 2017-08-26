## 비동기 
> 자바스크립트의 비동기의 발전에 대해 알아보기에 앞서서  
> 전통적인 방식의 비동기를 구현하는 방법에 대해 먼저 알아볼 필요가 있다.  

## Callback
> 자바스크립트의 큰 특징 중하나는 Prototype기반 언어로써 함수(Function) 또한  
> Object를 Prototype으로 같는 객체로 취급이 된다.  
> 그렇기 때문에 어떤 함수의 매개변수로 함수자체를 넘겨줄 수 있다.

```   

function myfunction(yourfunction) {
    ...
    yourfunction(value);
}    
     
//In Other Scope
   
//unnamed function
myfunction(function(value) {
    console.log(value);
}
   
   
   
//named function
myfunction(foo);

...
 
function foo(value) {
    console.log(value);
}
```


> 함수를 매개변수로 넘길 수 있는 특징은 함께 매우 유연한 방법으로 개발을 할 수 있게 해준다.   
> 특히, 매개변수로 넘긴 함수가 즉시 실행되지 않고 전달받은 Scope 안에서 원하는 시기에    
> 실행 시킬 수 있다는 것과 함수를 정의한 Scope에서의 변수를 사용할 수 있는 "클로저"의 개념을 활용하면  
> 비동기로 동작하는 Task의 결과를 효율적으로 처리할 수 있게 된다.
> 이러한 함수를 "콜백함수"라고 한다.   
> 가장 대표적인 예로 setTimeout함수가 있다.
```
setTimeout(myfunction,2000);
```
> setTimeout함수의 첫번째 매개변수로 함수를 넘겨주면 2초뒤에 myfunction을 실행시킬 메시지가
> 이벤트 큐에 들어가게된다.   
> 콜백함수를 사용하면 비동기를 처리하는 로직을 보다 쉽게 구현할 수 있다.


### Callback 함수의 문제
> 위에서 얘기한 Callback함수가 모든 면에서 완벽했다면 ES6에서 promise와 async/await 같은 스펙들이 추가 되지는 않았을 것이다.    

> Promise와 async/await에 대해 살펴보기전에 기존에 사용하는 Callback함수를 활용하는 패턴의 어떤 문제 때문에 이것들이 필요하게 되었는지 알아보자.   


> Jquery에서 특정 이벤트에 콜백함수를 등록할 때 다음과 같은 형태로 구현한다.
```   
$('div._mydiv').on('click',function() {
    console.log("click!");
}
```
> log를 찍는 정도의 간단한 구현이기 때문에 복잡하다는 느낌이 들지는 않는다.   
> 하지만 여기서 추가로 몇가지 로직을 붙이는 경우를 고려해보면 Callback함수를 활용하는 방식의   
> 문제를 한눈에 볼 수 있다.

> 다음과 같은 기능을 추가한다고 해보자.   
> `1. 화면에 "로딩중"이라는 표시를 나타내는 에니메이션 효과(Spinner)를 랜더링한다.`   
> `2. 랜더링이 시작되면 서버로 부터 데이터를 받아온다.`   
> `3. 데이터를 받아오면 데이터를 DOM에 추가한다.`

> 위의 기능을 구현하면 다음과 같은 코드가 만들어진다.
``` 
...  
$('div._mydiv').on('click',function() {
   spinner.spin(target,function() {
        AjaxHandler.getData(url,function(response) {
                 drawData(target,response);
        }
   }
}
```
> 전 단계의 비동기(동기라고 할지라도)코드가 완료되는 시점에 다음 단계의 코드가 실행되어야 하므로   
> Callback함수를 이용하여 구현을 하였다.   
> 하지만 이러한 기능들이 점점 많아질 경우 읽기 힘들정도로 함수가 깊어지는 경우가 생기게 된다.   
> 이러한 경우를 흔히 "콜백 지옥"이라고한다.


## Promise
> ECMAScipt2015에서 공식적인 스펙에 적용되었다.   
> Callback함수가 중첩되는 현상(Nested Callback)이 발생하는 근본적인 이유는    
> ***비동기로 동작하는 함수의 결과가 실제 비동기로 동작한 결과가 아니기 때문이다.***   
> 쉽게 말해, ***비동기*** 로 동작하는 함수는 그 함수가 자바스크립트 엔진의 Main CallStack을   
> 계속 점유하고 있는 형태가 아닌 별도의 Web API의 쓰레드를 통해 동작을 해야한다. 
> 하지만 비동기로 처리된 결과를 이용한 또다른 작업은 다시 자바스크립트 엔진의 callStack을 이용해야하므로   
> Callback함수를 비동기를 처리하는 함수의 매개변수에 넘겨주게된다.    
> Promise는 ***"만약 비동기를 처리하는 함수가 상태값을 반환한다면 Callback의 중첩이 줄어들지 않을까?"***   
> 라는 생각에서 시작된다.
```
AjaxHandler.getData(url,function(response) {
            ...
}
```
> 위와 같은 형태에서 getData라는 함수가 Callback함수를 매개변수로 받지 않고 처리하는 Task의 상태를 리턴한다면   
> 함수를 실행시키는 다음과 같은 코드로 바뀌게된다.
```   
let state = AjaxHandler.getData(url);
```
> 위 코드처럼 콜백함수를 받는 매개변수를 받지 않으면서 Nested할 요소를 없애버렸다.
> 하지만 이대로는 getData함수가 비동기로 처리한 결과인 data를 사용할 수가 없다.
> 즉, 어쩔 수없이 data를 처리할 함수가 전달되어야한다.
> 비동기를 처리하는 getData함수의 내부를 보자.