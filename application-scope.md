# application scope
- 들어가기 전에
하나의 웹 어플리케이션에서 공유하고 싶은 변수가 있을 때 application scope를 사용합니다.
이번 시간엔 어플리케이션 스코프에 대해서 알아보도록 하겠습니다.

***

## 학습 목표
 1. application scope 를 이해한다.
 2. application scope 를 사용할 수 있다.

## 핵심 개념
 - ServletContext
 - setAttribute
 - getAttribute

## 학습하기
### Application Scope
 - 웹 어플리케이션이 시작되고 종료될 때까지 변수를 사용할 수 있다.
 - ServletContext 인터페이스를 구현한 객체를 사용한다.
 - JSP에서는 application 내장 객체를 이용한다.
 - 서블릿의 경우에는 getServletContext() 메소드를 이용하여 application 객체를 이용한다.
 - 웹 어플리케이션 하나당 하나의 application 객체가 사용된다.
 - 값을 저장할 때는 application 객체의 setAttribute() 메소드를 사용한다.
 - 값을 읽어 들일 때는 application 객체의 getAttribute() 메소드를 사용한다.
 - 모든 클라이언트가 공통으로 사용해야 할 겂들이 있을 때 사용한다.

### 실습 코드
> ApplicationScope01.java
`package examples;

import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.ServletContext;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

/**
 * Servlet implementation class ApplicationScope01
 */
@WebServlet("/ApplicationScope01")
public class ApplicationScope01 extends HttpServlet {
    private static final long serialVersionUID = 1L;
       
    /**
     * @see HttpServlet#HttpServlet()
     */
    public ApplicationScope01() {
        super();
        // TODO Auto-generated constructor stub
    }

    /**
     * @see HttpServlet#doGet(HttpServletRequest request, HttpServletResponse response)
     */
    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        response.setContentType("text/html; charset=UTF-8");
        
        PrintWriter out = response.getWriter();
        
        
        ServletContext application = getServletContext();
        int value = 1;
        application.setAttribute("value", value);
        
        
        out.println("<h1>value : " + value + "</h1>");
        
    }

}`

> ApplicationScope02.java
`package examples;

import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.ServletContext;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

/**
 * Servlet implementation class ApplicationScope01
 */
@WebServlet("/ApplicationScope02")
public class ApplicationScope02 extends HttpServlet {
    private static final long serialVersionUID = 1L;
       
    /**
     * @see HttpServlet#HttpServlet()
     */
    public ApplicationScope02() {
        super();
        // TODO Auto-generated constructor stub
    }

    /**
     * @see HttpServlet#doGet(HttpServletRequest request, HttpServletResponse response)
     */
    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        response.setContentType("text/html; charset=UTF-8");
        
        PrintWriter out = response.getWriter();
        
        ServletContext application = getServletContext();
        
        
        try {
            int value = (int)application.getAttribute("value");
            value++;
            application.setAttribute("value", value);
            out.println("<h1>value : " + value + "</h1>");
        }catch(NullPointerException ex) {
            out.println("value가 설정되지 않습니다.");
        }
        
        
    }

}`

> applicationscope01.jsp

`<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<title>Insert title here</title>
</head>
<body>
<%
    try{
        int value = (int)application.getAttribute("value");
        value = value + 2;
        application.setAttribute("value", value);
%>
        <h1><%=value %></h1>
<%        
    }catch(NullPointerException ex){
%>
        <h1>설정된 값이 없습니다.</h1>
<%        
    }
%>

</body>
</html>`

## 생각해보기
 1. 어플리케이션 스코프에 List 객체를 저장했습니다. 이 List 객체에 주기적으로 값이 저장은 되지만, 삭제는 되지 않고 있습니다. 이 경우 어떤 문제가 발생할 수 있을까요?


