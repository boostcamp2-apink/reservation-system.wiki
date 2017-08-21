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