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