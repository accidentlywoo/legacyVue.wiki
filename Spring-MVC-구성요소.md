## Spring MVC 구성요소

***

### 들어가기 전에
Spring MVC에서 가장 핵심적인 역할을 수행하는 DispacherServlet이 어떤 순서로 동작하는지 살펴보자.
이를 통해서 Spring MVC에서 사용되는 컴포넌트들에 대해 알아보자.

### Spring MVC 기본 동작 흐름
![](https://cphinf.pstatic.net/mooc/20180219_116/1519003779294ejdEx_PNG/1.png)

### DispatcherServlet (Front Controller)
- 클라이언트의 모든 요청을 받은 후 이를 처리할 핸들러에게 넘기고 핸들러가 처리한 결과를 받아 사용자에게 응답결과를 보여준다.
- DispatcherServlet은 여러 컴포넌트를 이용해 작업을 처리한다.
![](https://cphinf.pstatic.net/mooc/20180219_281/1519003870301bOehw_PNG/2.png)