# page scope
- 들어가기 전에
특정 서블릿이나 JSP가 실행되는 동안에만 정보를 유지 하고 싶은 경우가 있습니다.
이 경우에 사용되는 것이 page scope 입니다. 이번 시간에는 page scope에 대해서 알아보도록 하겠습니다.

***

## 학습 목표
 1. page scope 를 이해한다.
 2. page scope 를 사용할 수 있다.

## 핵심 개념 
 - PageContext

## 학습 하기
### Page Scope
 - PageContext 추상 클래스를 사용한다.
 - JSP 페이지에서 pageContext라는 내장 객체로 사용 가능하다.
 - forward 가 될 경우 Page Scope 에 지정된 변수는 사용할 수 없다.
 - 사용방법은 Application scope나 Session scope, request scope 와 같다.
 - 마치 지역변수처럼 사용된다는 것이 다른 Scope 들과 다르다.
 - JSP에서 pageScope 에 값을 저장한 후 해당 값을 EL표기법 등에서 사용할 때 사용됩니다. 
 - 지멱 변수처럼 해당 JSP 나 서블릿이 실행되는 동안에만 정보를 유지하고자 할 때 사용합니다.

## 생각해보기
 1. page scope를 이용하여 사용되는 변수와 지역변수는 거의 유사합니다. 하지만, 앞으로 배울 EL과 JSPL을 이용할 경우에는 구분되어 사용될 경우가 발생합니다. page scope 와 지역변수가 유사하다고 하였는데요. 어떤 부분에서 유사할까요?
