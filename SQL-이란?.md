# SQL 이란?
- 들어가기 전에
사람과 사람이 대화하기 위해서는 언어가 필요합니다. DBMS에게 명령을 내릴 때도 특별한 명령이 필요합니다. 이 명령을 SQL이라고 합니다. 이번 시간엔 SQL에 대한 개념을 알아보고, 직접 데이터베이스 사용자와 데이터베이스를 생성해보도록 하겠습니다.

***

## 학습 목표
 1. SQL이 무엇인지 이해한다.
 2. MySQL에서 DataBase를 생성할 수 있다.
 3. MySQL에서 DataBase를 이용하는 계정을 생성하고, 권한을 부여할 수 있다.
 4. 생성한 DataBase에 Sample 데이터를 추가할 수 있다.

## 핵심 개념
 - create database
 - grant
 - flush privileges
 - select

## 학습하기
### SQL(Structured Query Language)
 - SQL은 데이터를 보다 쉽게 검색하고 추가, 삭제, 수정 같은 조작을 할 수 있도록 고안된 컴퓨터언어입니다.
 - 관계형 데이터베이스에서 데이터를 조작하고 쿼리하는 표준 수단입니다.
 - DML(Data Manipulation Language) : 데이터를 조작하기 위해 사용합니다.
   : INSERT,UPDATE,DELETE,SELECT 등이 여기에 해당합니다.
 - DDL(Data Defiition Language) : 데이터베이스의 스키마를 정의하거나 조작하기 위해 사용합니다.CREATE, DROP, ALTER 등이 여기에 해당합니다
 - DCL(Data Control Language) : 데이터를 제어하는 언어입니다. 권한을 관리하고, 데이터의 보안, 무결성 등을 정의합니다. GRANT, REVOKE 등이 여기에 해당합니다.

### Database 생성하기
 콘솔에서 다음과 같이 명령을 실행합니다.
 MySQL관리자 계정인 root로 데이터베이스 관리 시스템에 접속하겠다는 것입니다.
`mysql –uroot  -p`
window 사용자는 설치 시에 입력했던 암호를 입력합니다.

맥 사용자는 암호가 없으니 그냥 엔터를 입력하면 됩니다.

MySQL DBMS에 접속하면 “mysql>” 프롬프트가 보입니다.
![](https://cphinf.pstatic.net/mooc/20180131_298/1517364008365xNdNE_PNG/2_8_1_Database.png)
관리자 계정으로 MySQL에 접속했다면, 다음과 같은 명령으로 데이터베이스를 생성합니다.
`mysql> create database DB이름;`
우리는 다음과 같은 명령을 실행하여 DB이름을 “connectdb＂로 생성하도록 하겠습니다.
`mysql> create database connectdb;`
![](https://cphinf.pstatic.net/mooc/20180131_86/1517363514600jvDDb_PNG/2_8_1_Database2.png)

### Database 사용자 생성과 권한 주기
 - Database를 생성했다면, 해당 데이터베이스를 사용하는 계정을 생성해야 합니다.
 - 또한, 해당 계정이 데이터베이스를 이용할 수 있는 권한을 줘야 합니다.
 - 아래와 같은 명령을 이용해서 사용자 생성과 권한을 줘야 합니다.
 - db이름 뒤의*는 모든 권한을 의미합니다.
 - @'%'는 어떤 클라이언트에서든 접근 가능하다는 의미이고, @'localhost'는 해당 컴퓨터에서만 접근 가능하다는 의미입니다.
 - flush privileges는 DBMS에게 적용을 하라는 의미입니다.
 - 해당 명령을 반드시 실행해줘야 합니다.
`grant all privileges on db이름.* to 계정이름@'%' identified by ＇암호’;
grant all privileges on db이름.* to 계정이름@'localhost' identified by ＇암호’;
flush privileges;`
 - 사용자 계정이름은 'connectuser', 암호는 'connect123!@#', 해당 사용자가 사용하는 데이터베이스는 'connectdb'로 계정을 생성하려면 다음과 같이 명령을 수행합니다.
`grant all privileges on connectdb.* to connectuser@'%' identified by 'connect123!@#';

grant all privileges on connectdb.* to connectuser@'localhost' identified by 'connect123!@#';

flush privileges;`
![](https://cphinf.pstatic.net/mooc/20180131_122/1517363659753uRWf0_PNG/2_8_1_Database__%2C_.png)

### 생성한 Database에 접속하기
아래와 같이 명령을 실행하여 원하는 데이터베이스에 접속할 수 있습니다.
`mysql –h호스트명 –uDB계정명 –p 데이터베이스이름`
db 이름이 connectdb, db 계정이 connectuser, 암호가 connect123!@#일 경우 콘솔창에서 다음과 같이 입력합니다.
`mysql –h127.0.0.1 –uconnectuser –p connectdb [enter]`
![](https://cphinf.pstatic.net/mooc/20180131_231/1517363293339FNyg8_PNG/2_8_1_Database_.png)

### MySQL 연결끊기
프롬프트에서 quit혹은 exit라고 입력합니다.
`mysql> QUIT
mysql> exit`

### MySQL 버전과 현재 날짜 구하기
`mysql> SELECT VERSION(), CURRENT_DATE;
+-----------+--------------+
| VERSION() | CURRENT_DATE |
+-----------+--------------+
| 5.1.67    | 2013-01-05   |
+-----------+--------------+
1 row in set (0.00 sec)`
프롬프트에서는 SQL을 입력합니다.
SQL은 semicolon(;)으로 끝납니다.
SQL은 쿼리(Query)라고 읽습니다.
쿼리는 DBMS에게 명령을 내릴 때 사용하는 문장이라고 생각하면 쉽습니다.
SELECT는 어떤 내용을 조회할 때 사용하는 키워드입니다.
MySQL은 쿼리에 해당하는 결과의 전체 row를 출력하고 마지막에 전체 row수와 쿼리실행에 걸린 시간을 표시합니다.

### 키워드는 대소문자를 구별하지 않는다
다음 쿼리들은 모두 같습니다.
`mysql> SELECT VERSION(), CURRENT_DATE;
mysql> select version(), current_date;
mysql> SeLeCt vErSiOn(), current_DATE;`

### 쿼리를 이용해서 계산식의 결과도 구할 수 있다.
함수 및 수식 사용 예제
`mysql> SELECT SIN(PI()/4), (4+1)*5;
+-------------+---------+
| SIN(PI()/4) | (4+1)*5 |
+-------------+---------+
|    0.707107 |      25 |
+-------------+---------+`
### 여러 문장을 한 줄에 연속으로 붙여서 실행가능하다.
각 문장에 semicolon(;)만 붙혀 주면 됩니다.
`mysql> SELECT VERSION(); SELECT NOW();
+--------------+
| VERSION()    |
+--------------+
| 3.22.20a-log |
+--------------+
+---------------------+
| NOW()               |
+---------------------+
| 2004 00:15:33 |
+---------------------+`
### 하나의 SQL은 여러 줄로 입력가능하다.
MySQL은 문장의 끝을 라인으로 구분하는 것이 아니라 semicolon(;)으로 구분하기 때문에 여러 줄에 거쳐 문장을 쓰는 것도 가능합니다.
`mysql> SELECT
    -> USER()
    -> ,
    -> CURRENT_DATE;
+--------------------+--------------+
| USER()             | CURRENT_DATE |
+--------------------+--------------+
| joesmith@localhost | 1999-03-18   |
+--------------------+--------------+`
### SQL을 입력하는 도중에 취소할 수 있다.
긴 쿼리를 작성하다가 중간에 취소해야 하는 경우에는 즉스 \c를 붙여주면 됩니다.
`mysql> SELECT

    -> USER()

    -> \c

mysql>`
### DBMS에 존재하는 데이터베이스 확인하기
작업하기 위한 데이터베이스를 선택하기 위해서는 어떤 데이터베이스가 존재하는지 알아보아야 합니다. 현재 서버에 존재하는 데이터베이스를 찾아보기 위해서 SHOW statement를 사용합니다.
`mysql> show databases;
+-----------------------+
| Database               |
+-----------------------+
| information_schema |
| connectdb              |
+-----------------------+
2 rows in set (0.00 sec)`
### 사용중인 데이터베이스 전환하기
Database을 선택하기 위해, "use" command 사용합니다.
`mysql> use mydb;`
데이터베이스를 전환하려면, 이미 데이터베이스가 존재해야 하며 현재 접속 중인 계정이 해당 데이터베이스를 사용할 수 있는 권한이 있어야 합니다.

### 데이터를 저장하는 공간 테이블(Table)
 - 마이크로소프트의 엑셀(Excel)을 실행하면 표가 나옵니다. 이러한 표에 각종 값을 저장할 수 있습니다.
 - 데이터베이스도 엑셀의 표와 유사한 테이블을 가질 수 있습니다.
 - 엑셀과 다른 점은 데이터베이스를 생성해도 테이블은 존재하지 않는다는 것입니다.
 - 테이블을 사용하려면 테이블을 생성하는 SQL을 사용해야 합니다.
 - 그리고, 테이블에 값을 저장하여면 저장하기 위한 SQL을 사용해야 합니다.

### 테이블(table)의 구성요소
![](https://cphinf.pstatic.net/mooc/20180131_276/1517366013781n0BtX_PNG/2_8_1_%28table%29_.PNG)
 - 테이블 : RDBMS의 기본적 저장구조 한 개 이상의 colum과 0개이상의 row로 구성합니다.
 - 열(column) : 테이블 상에서의 단일 종류의 데이터를 나타냄. 특정 데이터 타입 및 크기를 가지고 있습니다.
 - 행(row) : column들의 값의 조합. 레코드라고 불림. 기본키(PK)에 의해 구분. 기본키는 중복을 허용하지 않으며 없어서는 안 됩니다.
 - Field : Row와 Column 의 교차점으로 Field는 데이터를 포함할 수 있고 없을 때는 NULL 값을 가지고 있습니다.
 ### 현재 데이터베이스에 존재하는 테이블 목록 확인하기
 Database를 선택 후, Database의 전체 테이블 목록을 출력합니다.
`mysql> show tables;

Empty set (0.02 sec)`
"empty set"은 데이터베이스에 어떤 테이블도 아직 생성되지 않았다는 것을 알려줍니다.
 
### SQL 연습을 위한 테이블 생성과 값의 저장
examples.sql을 다운로드 합니다.
터미널에서 examples.sql이 있는 폴더로 이동한 후, 다음과 같이 명령을 수행합니다.

명령을 수행한 후 암호를 입력합니다.
`mysql   -uconnectuser  -p  connectdb   <  examples.sql`
examples.sql에는 연습을 위한 테이블 생성문과 해당 테이블에 값을 저장하는 입력문이 존재합니다.
`mysql –uconnectuser -p  connectdb`
위의 명령으로 connectdb에 접속한 후 다음과 같이 명령을 수행합니다.
`mysql> show tables`
위의 명령은 접속한 db의 테이블 목록을 보는 명령입니다.
![](https://cphinf.pstatic.net/mooc/20180131_157/1517366408574LmBpS_PNG/2_8_1_SQL_____.png)
### 테이블 구조를 확인하기 위한 DESCRIBE 명령
table 구조를 확인하기 위해, Describe 명령을 사용할 수 있습니다. 짧게 Desc라고 사용해도 됩니다.
Employee 테이블의 구조를 확인해 봅시다.
`mysql> desc EMPLOYEE;`
![](https://cphinf.pstatic.net/mooc/20180131_20/15173664556106tJaW_PNG/2_8_1_____DESCRIBE_.png)

## 생각해보기
하나의 DBMS에는 여러 개의 데이터베이스를 생성하고, 각각의 데이터베이스를 사용할 수 있는 사용자를 추가할 수 있습니다. 이번 시간에 만든 connectdb와 connectuser 말고, 추가로 데이터베이스를 생성하고, 생성한 데이터베이스를 사용한 사용자를 추가하고 로그인해보세요.







