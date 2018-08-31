# JDBC 란?
- 들어가기 전에
이번 시간엔 JAVA언어를 이용해서 DBMS로 부터 정보를 조회하는 방법인 JDBC에 대해 알아보도록 하겠습니다.

***

## 학습 목표
 1. JDBC 가 무엇인지 이해한다.

## 핵심 개념
 - JDBC
 - DriverManager
 - Connection
 - Statement
 - Result

## 학습하기
### JDBC 개요
 - JDBC(Java Database Connectivity)의 정의 
 : 자바를 이용한 데이터베이스 접속과 SQL 문장의 실행, 그리고 실행 결과로 얻어진 데이터의 핸들링을 제공하는 방법과 절차에 관한 규약
 : 자바 프로그램 내에서 SQL문을 실행하시 위한 자바 API
 : SQL과 프로그램 내에서 SQL문을 실행하기 위한 자바 API
 - JAVA는 표준 인터페이스인 JDBC API를 제공
 - 데이터베이스 벤더, 또는 기타 써그파티에서는 JDBC 인터페이스를 구현한 드라이버(driver)를 제공한다.

### JDBC 환경 구성
 - JDK 설치
 - JDBC 드라이버 설치
  : Maven에 다음과 같은 의존성을 추가한다. MySQL 사이트에서 다운로드 한다.
`<dependency>   
  <groupId>mysql</groupId>   
       <artifactId>mysql-connector-java</artifactId>
       <version>5.1.45</version>
 </dependency>`