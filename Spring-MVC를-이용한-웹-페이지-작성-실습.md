## Spring MVC를 이용한 웹 페이지 작성 실습

***

### 학습 목표
 - Spring MVC를 이용해 프로젝트를 구성할 수 있고, 개발자가 작성해야 할 파일이 무엇인지 이해한다.
 - Spring MVC를 이용해 웹 어플리케이션을 작성할 수 있다.

### 핵심 개념
 - DispatcherServlet
 - WebApplicationInitializer
 - @RequestMapping = @GetMapping = @PostMapping

### DispatcherServlet을 FrontController로 설정하기
 - web.xml 파일에 실행
 - javax.servlet.ServletContainerInitializer 사용
   : 서블릿 3.0 스팩 이상에서 web.xml파일을 대신해서 사용할 수 있다.
 - org.springframework.web.WebApplicationInitializer 인터페이스를 구현해서 사용

### WebApplicationInitializer를  구현해서 설정하기 1/2
 - Spring MVC는 ServletContainerInitializer를 구현하고 있는 SpringServletContainerInitializer를 제공한다.
 - SpringServletContainerInitializer는 WebApplicationInitializer 구현체를 찾아 인스턴스를 만들고 해당 인스턴스의 onStartup 메소드를 호출하여 초기화한다.

### Spring MVC 설정
### @Configuration
 - org.springframework.context.annotation의 Configuration 애노테이션과 Bean 애노테이션 코드를 이용하여 스프링 컨테이너에 새로운 빈 객체를 제공할 수 있다.

### @EnableWebMvc
 - DispatcherServlet의 RequestMappingHandlerMapping, RequestMappingHandlerAdapter, ExceptionHandlerExceptionResolver, MessageConverter 등 Web에 필요한 빈들을 대부분 자동으로 설정해준다.
 - xml로 설정의 <>

