# EL(Expression Language)
- 들어가기 전에
JSP 에서 표현식을 이용해 값을 출력할 때 변수의 값이 null 이면 화면에 null 이 출력되었습니다. 이 경우 null 인지를 check 한 후 null 이면 아무것도 없는 문자열을 출력해야 하는 등 불편한 과정을 거쳐야 합니다. EL을 사용하면 좀 더 편리하게 변수를 JSP에서 사용할 수 있습니다. 그럼 EL에 대해서 알아보도록 하겠습니다.

***
## 학습 목표
 1. EL 을 이해한다.
 2. EL 을 사용할 수 있다.

## 핵심 개념
 - EL
 - isELIgnored

## 학습하기
### 표현 언어란?
 - 표현 언어(Expression Language)는 값을 표현하는 데 사용되는 스크립트 언어로서 JSP의 기본 문법을 보완하는 역할을 한다.

### 표현 언어가 제공하는 기능
 - JSP 의 스코프(scope)에 맞는 속성 사용
 - 집합 객체에 대한 접근 방법 제공
 - 수치 연산, 관계 연산, 논리 연산자 제공
 - 자바 클래스 메소드 호출 기능 제공
 - 표현언어만의 기본 객체 제공

### 표현언어의 표현방법
![](https://cphinf.pstatic.net/mooc/20180130_78/1517281954147RNccz_PNG/2_6_1__.PNG)

### 표현언어의 기본 객체
![](https://cphinf.pstatic.net/mooc/20180130_153/1517281495386qOuqH_PNG/2_6_1__.PNG)

### 표현 언어의 기본 객체 사용 예
![](https://cphinf.pstatic.net/mooc/20180130_68/1517282068498tAlQM_PNG/2_6_1____.PNG)

### 표현 언어의 데이터 타입
 - 불리언 타입 -true와 false
 - 정수타입 - 0~9로 이루어진 정수 값 음수의 경우 '-'가 붙음
 - 실수타입 0-9로 이루어져 있으며, 소수점('.')을 사용할 수 있고, 3.24e과 같이 지수형으로 표현 가능하다.
 - 문자열 타입 - 따옴표('또는'-")로 둘러싼 문자열.만약 작은 따옴표('')를 사용해서 표현할 경우 값에 포함된 작은 따옴표는 \'와 같이 \기호를 함께 사용해야 한다.
 - \기호 자체는 \\로 표시한다.
 - 널 타입 - null

![](https://cphinf.pstatic.net/mooc/20180130_27/1517286832617YwnDB_PNG/2_6_1_.PNG)
'
### 객체 접근 규칙
 - 표현1 이나 표현 2가 null이면 null을 반환한다.
 - 표현1 이 Map일 경우 표현2를 key로한 값을 반환한다.
 - 표현1 이 List나 배열이면 표현 2가 정수일 경우 해당 정수 번째 index에 해당하는 값을 반환한다.
 - 만약 정수가 아닐 경우에는 오류가 발생한다.
 - 표현1이 객체일 경우는 표현2 에 해단하는 getter메소드에 해당하는 메소드를 호출한 결과를 반환한다.

### 표현 언어의 수치 연산자
 - +:덧셈
 - -:뺼셈
 - *:곱셈
 - /또는 div:나눗셈
 - %또는 mod:나머지
 - 숫자가 아닌 객체와 수치 연산자를 사용할 경우 객체를 숫자 값으로 변환 후 연산자를 수행 : ${"10"+1} ->${10+1}
 - 숫자로 변환할 수 없는 객체와 수치 연산자를 함께 사용하면 에러를 발생: ${"열"+1} -> 에러
 - 수치 연산자에서 사용되는 객체가 null이면 0으로 처리:${null +1} -> ${0+1}

### 비교 연산자
 - == 또는 eq
 - != 또는 ne
 - < 또는 lt
 - > 또는 gt
 - <= 또는 le
 - >= 또는 ge
 - 문자열 비교 : ${str=='값'} str.compareTo("값") == 0과 동일
 
### 논리 연산자
 - && 또는 and
 - || 또는 or
 - ! 또는 not

### empty 연산자, 비교 선택 연산자
 
![](https://cphinf.pstatic.net/mooc/20180130_17/1517287228502gEf9g_PNG/2_6_1_empty_%2C__.PNG)

### 연산자 우선순위
 1. []
 2. ()
 3. -(단일)not! empty
 4. */div % mod
 5. +-
 6. < > <= >= lt gt le ge
 7. == != eq ne
 8. && and
 9. || or
 10. ?:

### 표현 언어 비활성화 : JSP에 명시하기
- <%@ page isELIgnored = "true" %>
![](https://cphinf.pstatic.net/mooc/20180130_20/15172876538779gHtO_PNG/2_6_1___.PNG)

### 실습 코드
> el01.jsp
Scope별 표현 언어의 사용
`<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<%
    pageContext.setAttribute("p1", "page scope value");
    request.setAttribute("r1", "request scope value");
    session.setAttribute("s1", "session scope value");
    application.setAttribute("a1", "application scope value");
%>    
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<title>Insert title here</title>
</head>
<body>
pageContext.getAttribute("p1") : ${pageScope.p1 }<br>
request.getAttribute("r1") : ${requestScope.r1 }<br>
session.getAttribute("s1") : ${sessionScope.s1 }<br>
application.getAttribute("a1") : ${applicationScope.a1 }<br>
<br><br>
pageContext.getAttribute("p1") : ${p1 }<br>
request.getAttribute("r1") : ${r1 }<br>
session.getAttribute("s1") : ${s1 }<br>
application.getAttribute("a1") : ${a1 }<br>

</body>
</html>`

### 실습 코드
> el02.jsp
표현 언어의 연산
`<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<%
    request.setAttribute("k", 10);
    request.setAttribute("m", true);
%>    
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<title>Insert title here</title>
</head>
<body>
k : ${k } <br>
k + 5 : ${ k + 5 } <br>
k - 5 : ${ k - 5 } <br>
k * 5 : ${ k * 5 } <br>
k / 5 : ${ k div 5 } <br>


k : ${k }<br>
m : ${m }<br>
k > 5 : ${ k > 5 } <br>
k < 5 : ${ k < 5 } <br>
k <= 10 : ${ k <= 10} <br>
k >= 10 : ${ k >= 10 } <br>
m : ${ m } <br>
!m : ${ !m } <br>

</body>
</html>`

EL 문법 사용하지 않고 문자열 그대로 표시할 때
`<%@ page isELIgnored = "true" %> `

## 생각해보기
 1. 표현식으로 값을 출력하는 것과 EL을 이용해서 값을 출력하는 것 중 어떤 게 편해 보이나요? 혹시 표현식으로 표현하는 것이 좀 더 편리해 보인다 하더라도 실망하지 마세요. EL은 다음 시간에 배우게 될 JSTL과 함께 사용하면 더 효율적으로 사용할 수 있습니다.


