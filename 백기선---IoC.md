## IoC(Inversion of Control) 컨테이너
### ApplicationContext (BeanFactory상속 받고 있다.)

### 빈(Bean)을 만들고 엮어주며 제공해준다.
- 빈 설정
* 이름 또는 ID
* 타입
* 스코프
### 아이러니하게도 컨테이너를 직접 쓸 일은 많지 않다.

***

## 빈(Bean)
### 스프링 IoC 컨테이너가 관리하는 객체

### 등록하는 방법
* Component Scanning
* - @Component
* -- @Repository
* -- @Service
* -- @Controller
* -- @Configuration
* 또는 직접 일일히 XML이나 자바 설정 파일에 등록

### 꺼내 쓰는 방법
* @Autowired또는 @inject
* 또는 ApplicationContext에서 getBean()으로 직접

### 특징
* 오로지 "빈"들만 의존성 주입을 해준다.

### @Autowired/ @Inject를 어디에 붙일까?
* 생성자
* 필드
* Setter

***

## Edwith [Spring IoC/DI 컨테이너]
### 컨테이너(Container)
컨테이너는 인스턴스의 생명주기를 관리하며, 생성된 인스턴스에게 추가적인 기능을 제공한다.
ex) Servlet을 실행해주는 WAS는 Servlet 컨테이너를 가지고 있다고 말한다.
WAS는 웹 브라우저로부터 서블릿 URL에 해당하는 요청을 받으면, 서블릿을 메모리에 올린 후 실행한다.
개발자가 서블릿 클래스를 작성했지만, 실제로 메모리에 올리고 실행하는 것은 WAS가 가지고 있는 Servlet컨테이너이다.
Servlet 컨테이너는 동일한 서블릿에 해당하는 요청을 받으면, 또 메모리에 올리지 않고 기존에 메모리에 올라간 서블릿을 실행하여 그 결과를 웹 브라우저에게 전달한다. 
### IoC
컨테이너가 코드 대신 오브잭트의 제어권을 갖고 있어 IoC(제어의 역전)이라 한다.
예를 들어, 서블릿 클래스는 개발자가 만들지만, 그 서블릿의 메소드를 알맞게 호출하는 것은 WAS이다.
이렇게 개발자가 만든 어떤 크래스나 메소드를 다른 프로그램이 대신 실행해주는 것을 제어의 역전이라고 한다.
### DI(Dependency Injection)
DI는 의존성 주입이란 뜻을 가지고 있으며, 클래스 사이의 의존 관계를 빈(Bean) 설정 정보를 바탕으로 컨테이너가 자동으로 연결해주는 것을 말한다.
### DI가 적용 X ex
```
class 엔진{}

class 자동차{
 엔진 v5 = new 엔진();
}
```
![](https://www.edwith.org/boostcourse-web/lecture/20656/#)

### spring에서 DI가 적용된 예
엔진 type의 v5변수에 아직 인스턴스가 할당되지 않았다.
컨테이너가 v5변수에 인스턴스를 할당해주게 된다.
```
@Component
class 엔진{}

@Component{
 @Autowired
 엔진 v5;
}
```
![](https://www.edwith.org/boostcourse-web/lecture/20656/#)

### Spring에서 제공하는 IoC/DI컨테이너
* BeanFactory : IoC/DI에 대한 기본 기능을 가지고 있다.
* ApplicationContext : BeanFactory의 모든 기능을 포함하며, 일반적으로 BeanFactory보다 추천된다.
트랜잭션처리, AOP등에 대한 처리를 할 수 있다. BeanPostProcessor, BeanFactoryPostProcessor등을 자동으로 등록하고,
국제화 처리, 어플리케이션 이벤트 등을 처리할 수 있다.
* BeanPostProcessor : 컨테이너의 기본로직을 오버라이딩하여 인스턴스화와 의존성 처리 로직 등을 개발자가 원하는대로 구현할 수 있도록 한다.
* BeanFactoryPostProcessor : 설정된 메타 데이터를 커스터마이징 할 수 있다.









