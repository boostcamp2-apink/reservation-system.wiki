## 자바스크립트는 단일 스레드?
> '자바 스크립트는 단일 스레드 기반의 언어이다.'  

> 그렇다면 자바스크립트는 어떻게 동시성(Concurrency)를 지원할까?  

> 앞서 얘기한 자바스크립트는 단일 스레드 기반이라는 말은 V8과 같은 자바스크립트 엔진만 가지고  

> 얘기할 때에만 맞는 말이다.  

**자바스크립트가 '단일 스레드' 기반의 언어라는 말은 '자바스크립트 엔진이 단일 호출 스택을 사용한다'는 관점에서만 사실이다.**  

> 즉, 자바스크립트 엔진이 아니라 브라우저 환경이나 서버사이드(Node.js)의 환경에서 동시성을 처리한다.  
**Node.js의 경우 비동기를 지원하기 위해 libuv 라이브러리를 사용한다.**  
**브라우저의 경우 이벤트 루프를 HTML 스펙에서 정의한다.**
<a href= "https://html.spec.whatwg.org/multipage/webappapis.html#event-loops">Event Loop in HTML Spec</a>  
***

## Run To Completion
> 자바스크립트에서 함수가 실행되는 방식은 "Run to Compoletion"  
> 함수가 실행되면 그 중간에 다른 작업이 끼어들 수 없다.  
> 엔진은 하나의 call Stack을 사용하므로 당연히 이렇다.


***

## 동시성, 비동기
> 비동기란 특정 작업이 끝나는 것을 기다리지 않고 다른 작업을 한다는 의미 이므로  
> 동시성과 같은 의미로 봐도 괜찮다.
> 비동기의 가장 기본적인 함수 "setTimeout"을 살펴보자

```
function baz() {
    console.log('baz!'); 
}

setTimeout(baz, 10);
console.log("a");
```
제일먼저 setTimeout함수가 실행되기 위해 
자바스크립트 엔진의 callstack에 함수가 올라가게 된다.  
일반적으로  
10ms 이후 baz라는 콜백함수를 실행시키기 위해 setTimeout이라는 함수가 callstack을 10ms동안  
점유하고 있을 것이라고 생각한다. 

하지만 setTimeout함수는 비동기로 동작을 해야하기 때문에  
자바스크립트 엔진의 callstack을 점유한 상태로는 비동기로 동작을 할 수없다.

~~자세히 모르겟음~~  
**즉, setTimeout함수는 callStack에 들어온 직후 자바스크립트 엔진이 아닌
WEB api의 Timer를 관장하는 스레드???**  

에게 **"10ms 후에 baz라는 함수를 실행시킬 메세지를 이벤트 큐에 넣어 줄 것"** 이라는 요청을하고
바로 callstack을 나오게 된다. 

10ms가 지난시점이 위 코드에서  "a"를 콘솔에 찍는 함수가 실행전이라고 할지라도  
baz!라는 문자열이 절대 먼저 찍힐 수 없다는 것은 모두가 잘 알고 있을 것이기 때문에 생략

## Promise
> promise를 이야기 하기에 앞서 위에서 얘기한 내용을 토대로 생각해보면  
> 자바스크립트에서는 비동기와 관련한 동작은 이벤트 루프를 통해  처리하며  
> 콜백함수를 이용하여 그 결과를 Handling 할 수 있다. 
> promise는 이러한 과정을 효율적으로 설계한 API라 할 수있다. 
> 비동기로 동작하기를 원하는 Task를 Promise 객체에 넣고   
> 이를 실행후 "Pendering" 상태의 객체를 반환하고  
> 작업이 원하는 대로 종료된 경우와 그렇지 않은 경우 각각 "resolve", "reject"라는 이름의 함수에 handling할 수 있다.  


## Promise의 이벤트 처리
> HTML 스펙에 정의된 이벤트 루프에서는 앞서 얘기한 event 큐에들어가는 일반적인 Task 와는 다른  "microtask"라는 
> 개념이 명시되어 있다. 
> 이벤트 루프에 대해 더 깊게 들어가면 2개의 개념 이외에도 많은 부분이 있겟지만
> 2가지만 놓고 생각을 해보면 이벤트 루프는 **무조건 적으로 microtask가 담긴 큐를 먼저 비우려고한다**
> **즉, 일반적인 task보다 microtask가 우선순위가 높다.**  
> Promise객체로 반환되는 Task들은 일반 이벤트 큐에 들어가지 않고 microTask 큐에 들어가게된다.

## ES6에서의 Promise
> ECMA에서 공식적으로 지원하는 Promise API는 
> HTML 스펙에 언급된 microTask와는 다르지만 비슷한
> "Job Queue"라는 것을 이용한다.

## ES5 기반 프로젝트에서 Promise
> 필자는 ES5로 개발을 한상태에서 ajax콜을 리턴한  
> promise 객체.then()을 이용해 promise 패턴으로 개발을 하였다.
> 하지만 ES6 문법이 브라우저에서 올바르게 동작하는 것이 의문이 였다.
### 2가지 이유
> 첫번째로 크롬 브라우저는 13년부터 Promise를 지원한다.
> 두번째(필자 경험)는 jquery의 ajax함수는 jquery 별도의 Promise 패턴을 구현한 결과를 
> 리턴한다. 일반적인 Promise 패턴의 syntax는 거의 유사(아예 똑같은것같음)하기 때문에 
> 마치 표준 Promise를 사용하고 있는 것처럼 느껴진다.

# 참고링크

<a href= "http://meetup.toast.com/posts/89">자바스크립트와 이벤트 루프</a>


