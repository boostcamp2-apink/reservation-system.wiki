# RequireJS
> AMD 방식을 통해 Javascript를 모듈화

자바스크립트 개발 시 모듈화를 통해 개발 생산성과 호율성을 높일 수 있다.
자바스크립트를 모듈화하는 방식은 크게 CommonJS 방식과 AMD 방식으로 나뉜다.
RequireJS는 AMD 방식을 이용하여 모듈 로드를 돕는 도구이다. 

코드를 ES6로 수정하기에 앞서 기존에 사용하는 모듈화 도구인 RequireJS에서 Webpack으로 바꾸고, 
모듈화 방식을 CommonJS방식으로 바꿀 예정이다.

#RequireJS의 모듈화 방식 
브라우저상에서 불러지는 여러 js 파일들은 공통된 전역 Scope를 갖는다. 

즉, 
a.js의 전역변수로 
```var a = 3;```
라고 선언한 경우, b.js에서 a변수를 사용할 수 있는 형태이다. 

모듈별로 독자적인 Scope를 갖기 위해서는 함수를 이용하여 모듈별로 별도의 Scope를 갖을 수 있도록 한다.
**CommonJS와 AMD 방식 모두 포함되는 개념인듯함**


```define(id?, dependencies?, factory);```
define 함수는 RequireJS에서 모듈이 독자적인 Scope를 갖도록 코드를 감싸는 역할을 한다.

```
define(['MyreservationModel','ReservationPopup'], function (MyreservationModel,ReservationPopup) {
    ...
 
 return {
     init: init
 }
});```

현재 프로젝트의 코드는 위와 같은 형태로 모듈을 작성하였다.


#commonJs 방식으로
webpack을 적용하는 과정에서 AMD 스타일로 작성된 코드를 CommonJS 방식으로 바꾸어보고자 하였다.

in myreservation.js (entry File)
```
require.config({

    baseUrl:"/resources/js/myreservation",

    paths: {
        jquery: '../node_modules/jquery/dist/jquery',
        MyreservationModel : 'myreservationModel',
        ReservationList : 'reservationList',
        ReservationPopup : 'reservationPopup'
    }

});```

RequireJS의 Entry파일에는 위와 같이 실제 모듈이 있는 경로를 명시하고 그모듈을 사용할 이름을 명시해주었다.
실제 모듈에서 다른 모듈에 의존하는 경우 Full path를 명시하지 않고 모듈이름으로 간단하게 의존성을 명시해줄 수 있었다.

webpack에서 CommonJS 방식을 사용하는 경우에도 RequireJS처럼 모듈의 alias를 사용할 수있는 방법이 있는 것으로 알고 있지만
원하는 대로 되지 않아서 실제 경로를 통해 require하도록 수정하였다.

```
require.config({

    baseUrl:"/resources/js/myreservation",

    paths: {
        jquery: '../node_modules/jquery/dist/jquery',
        MyreservationModel : 'myreservationModel',
        ReservationList : 'reservationList',
        ReservationPopup : 'reservationPopup'
    }

});

require(['jquery','ReservationList'],function($,ReservationList){
    ReservationList.init();
});```
위와 같은 RequireJS방식의 entry file을
```
var ReservationList = require('./reservationList');
ReservationList.init();```
다음과 같이 CommonjS형태로 수정하였다.




