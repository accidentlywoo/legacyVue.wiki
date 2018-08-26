# redirect
- 들어가기 전에
게시판 같은 곳에서 글을 작성하는 경우가 있습니다.
글을 모두 작성한 후에 글 작성 버튼을 클릭하겠죠? 이때 클라이언트가 서버에게 들을 작성해주세요 라는 요청을 보내게 됩니다.서버는 해당 글을 저장한 후, 웹 브라우저에게 글 목록으로 이동하라고 응답을 보내게 됩니다. 웹 브라우저는 글 목록으로 이동하라는 서버의 요청을 받은 후, 자동으로 서버에게 글 목록을 요청하여 응답받아 추ㅜㄹ력하게 됩니다.서버가 클라이언트에게 어떤 URL로 이동하라는 요청을 보내는 것을 리다이렉트라고 합니다.

***

## 학습 목표
 1. 리다이렉트를 이해한다.
 2. 리다이렉트를 사용 할 수 있다.

## 핵심 개념 
 - HttpServletResponse
 - sendRedirect()

## 학습하기
### 리다이렉트(redirect)
 - 리다이렉트는 HTTP 프로토콜로 정해진 규칙이다.
 - 서버는 클라이언트의 요청에 대해 특정 URL로 이동을 요청할 수 있다. 이를 리다이렉트라고 한다.
 - 서버는 클라이언트에게 HTTP 상태코드 302로 응답하는데 이때 헤데 내 Location값에 이동할 URL을 추가한다. 클라이언트는 리다이렉션 응답을 받게 되면 헤더(Location)에 포함된 URL로 재요청을 보내게 된다.이때 브라우저의 주소창은 새 URL로 바뀌게 된다.
 - 클라이언트는 서버로부터 받은 상태 값이 302이면 Location헤더값으로 재요청을 보내게 된다. 이때 브라우저의 주소창은 전송받은 URL로 바뀌게 된다. 
 - 서블릿이나 JSP는 리다이렉트하기 위해 HttpServletResponse 클래스의 sendRedirect() 메소드를 사용한다.

### 브라우저에서 리다리렉트 확인
 - 크롬에서 우측버튼을 누르고 검사를 선택한 후 Network 탭을 선택한다.
 - redirect01.jsp를 실행하면 서버로부터 응답코드로 302를 받는 것을 알 수 있다.
![](https://cphinf.pstatic.net/mooc/20180226_92/1519624813885zKuOX_PNG/1.png)

### 예제 동작 설명
 ![](https://cphinf.pstatic.net/mooc/20180127_5/1517046342330PRbSX_PNG/2_4_1_redirect__.PNG)

### 실습코드
 - redirect01.jsp, redirect02.jsp 파일을 작성
 - 웹 브라우저가 redirect01.jsp을 요청
 - redirect01은 redirect02.jsp로 리다이렉팅하는 로직이 실행되도록 함 
 - 결과 확인

> redirect01.jsp
`<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<%
    response.sendRedirect("redirect02.jsp");
%>    `

> redirect02.jsp
`<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<title>Insert title here</title>
</head>
<body>
redirect된 페이지 입니다.
</body>
</html>`

## 생각해보기
 1. 리다이렉션의 장점과 단전에 대해서 알아봅시다.

## 참고 자료
[참고링크] Servlet Tutorial: sendRedirect method - javatpoint
https://www.javatpoint.com/sendRedirect()-method
[참고링크] HTTP 상태 코드
https://developer.mozilla.org/ko/docs/Web/HTTP/Status
[참고링크] HTTP 상태 코드
[참고링크] HTTP Status Code
http://ooz.co.kr/260
[참고링크] Redirections in HTTP
https://developer.mozilla.org/ko/docs/Web/HTTP/Redirections
[참고링크] Redirections in HTTP
[참고링크] URL Shortener and Link Management Platform
https://bitly.com/
[참고링크] Google URL Shortener
https://goo.gl/