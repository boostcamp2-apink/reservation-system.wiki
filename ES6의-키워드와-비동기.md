# ES6  
> 2015년 6월 17일 표준  
> 트렌스파일러(바벨, Traceur)를 이용하여 ES5로 변환 가능  
*****  
### ES5를 배우는것의 의미  
* ES2015+로 짠 코드를 브라우저(특히 MS 계열)에서 정상적으로 지원해주지 않는다.  
* **결국 브라우저 위에서 도는 것은 ES5 코드이다.**  
* ECMAScript 5의 기능을 대체하는 ECMAScript 6의 기능이 몇가지 있지만, ECMAScript 6의 기반으로써 ECMAScript 5를 여전히 사용한다. 이러한 기반을 이해하는 것은 중요하다.  
* ECMAScript 6가 ECMAScript 5로 컴파일될 뿐만 아니라 컴파일 절차의 산출물을 이해하는 것도 유용하다.  
* 한동안은 ES5로 컴파일해야만 할 것이다.모든 적절한 브라우저에서 이용 가능한 ES6에 기댈 수 있을 때까지 말이다. **레거시 코드를 이해할 수 있게 되는 것은 중요하다.**  
> ES6, ES7... 이 출현 되어도 기본이 되는 ES5를 아는것은 가치가 있다.
******
### ES6, ES7
ex6에 관련한 정리 : https://github.com/ES678/Exploring-ES6  
* ES6 items
    * let, const and scope - http://blog.nekoromancer.kr/2016/01/26/es6-var-let-%EA%B7%B8%EB%A6%AC%EA%B3%A0-const/  
	* let, const :
		1. 변수 선언을 var로 할 경우 같은 이름으로 중복선언을 하더라도 별다른 에러가 나지 않았지만 let은 오류를 발생 시켜준다(var보다 엄격)
		2. 일시적 사각지대를 해소 - 변수가 선언되기 전에 호출을 하게 되면 undefined가 아니라 에러가 난다.
		3. function-scope가 아닌 block-scope - {~~}로 감싸진 범위
		4. let은 변수, const는 상수
    * template literals - https://github.com/ES678/Exploring-ES6/blob/master/08%20Template%20%EB%A6%AC%ED%84%B0%EB%9F%B4/README.md  
	` 역 따옴표를 써서 줄바꿈 같은 string처리를 더 깔끔하게 하는거 같음..
    * arrow function -
 https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Functions/%EC%95%A0%EB%A1%9C%EC%9A%B0_%ED%8E%91%EC%85%98  
	화살표(=>)를 써서 함수를 짧게 줄일 수 있다. 내부 적으로 =>를 사용하면 this를 따로 바인드 해주지 않아도 된다.
	화살표는 연산자가 아니므로 ()로 감싸서 사용해야함
    * class and inheritance - http://hacks.mozilla.or.kr/2016/03/es6-in-depth-classes/
	자바에서 처럼 클래스 만들고 내부에 필드와 메소드를 선언한다.  
    * destructuring -
 https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment  
	배열구조를 한방에 매칭해서 집어넣는것
    * spread operator - https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Operators/Spread_operator  
	…을 이용하여 매개변수의 확장성을 좋게 만들수 있다.
* ES7 items
    * async / await
	promise를 싱크 맞춰서 하는것처럼 보이게 하는것
    * Class properties

# 자바스크립트와 이벤트 루프  
> 단일 스레드 기반의 언어이다 한번에 하나의 언어만 처리 가능하다   
> 실제로는 동시에 처리하는 것처럼 보인다. 바로 이벤트루프 이용하여 동시성을 지원한다.  
><a href="https://www.youtube.com/watch?v=6MXRNXXgP_0">관련 영상 </a>

## Javascript engine  
> Rendering engine: HTML, CSS와 같은 마크 관련 코드를 웹페이지에 rendering해주는 역할  
> Javascript engine: Javascript코드를 해석하고 실행하는 인터프린터  

최근에는 자바스크립트 엔진으로 V8과 같은 엔진을 이용한다  

자바스크립트의 3가지 영역
* Call Stack
* Task(Event) Queue
* Heap  
* Event Loop(V8 한정) : Task Queue에 들어가는 Task를 관리  

#### Call Stack
>자바스크립트의 함수 실행방식 run to completion: 하나의 함수가 실행되면 이 함수가 끝날 때 까지 다른 어떤 task도 실행 될 수 없다.  

#### Heap
> 동적으로 생성된 객체는 힙에 할당

#### Task Queue와 Event Loop
Task Queue
> 런타임 환경에서 ㅊ처리해야 되는 task들을 임시 저장하는 대기 
> Call Stack이 비었을 때 Task Queue에 저장된 task들이 순서대로 수행
``` javascript
//이벤트 루프에 대한 간단한 코드
while(queue.waitForMessage()){
  queue.processNextMessage();
}
```
>이런 식으로 이벤트 루프는 '현재 실행중인 태스크가 없는지'와 '태스크 큐에 태스크가 있는지'를 반복적으로 확인한다
> * 모든 비동기 API들은 작업이 완료되면 콜백 함수를 task queue에 추가
> * event loop는 '현재 실행중인 task가 없을 때 task queue의 task를 순서대로 꺼내와 실행

예시 코드
```javascript
function delay() {
    for (var i = 0; i < 100000; i++);
}
function foo() {
    delay();
    console.log('foo!');
}
function bar() {
    delay();
    console.log('bar!');
}
function baz() {
    delay();
    console.log('baz!');
}

setTimeout(foo, 1000);
setTimeout(bar, 1000);
setTimeout(baz, 1000);
```
> 예상: 1000ms 간격으로 foo, bar, baz 출력
> 실제: 1000ms 이후에 foo, bar, baz가 한꺼번에 출력

#### try-catch의 불편한 진실
```javascript
$('.btn').click(function() { // (A)
    try {
        $.getJSON('/api/members', function (res) { // (B)
            // 에러 발생 코드
        });
    } catch (e) {
        console.log('Error : ' + e.message);
    }
});
```
> 될것 같지만 getJSON의 콜백 함수는 이벤트 루프에 들어가기 때문에 버튼 이벤트와는 다른 상황의 함수가 되고 따라서 try-catch문이 생각 처럼 동작하지 않는다
따라서 위의 코드를 아래의 코드 처럼 써야한다

```javascript
$('.btn').click(function() { // (A)
    $.getJSON('/api/members', function (res) { // (B)
        try {
            // 에러 발생 코드
        } catch (e) {
            console.log('Error : ' + e.message);
        }
    });
});
```
#### setTimeOut(fp, 0)
```javascript
setTimeout(function() {
    console.log('A');
}, 0);
console.log('B');
```
> 다음코드는 B, A순으로 출력 -> setTimeOut의 콜백은 Call stack이 아닌 event loop에 들어가기 때문
> 실행이 오래 걸리는 코드는 setTimeOut을 이용하여 event loop에 넣는다면 너무 느리거나 멈추는 경우를 피할 수 있다
참고문헌  
* <a href="https://github.com/nhnent/fe.javascript/wiki/June-13-June-17,-2016"> 이벤트루프 </a> 