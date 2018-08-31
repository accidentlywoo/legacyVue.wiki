# DML(select, insert, update, delete)
- 들어가기 전에
이번 시간에는 DBMS에 값을 저장, 수정, 삭제, 조회하는 방법에 대해 배워보도록 하겠습니다.

***

## 학습 목표
 1. INSERT문을 수행할 수 있다.
 2. UPDATE문을 수행할 수 있다.
 3. DELETE문을 수행할 수 있다.
 4. SELECT문을 수행할 수 있다.

## 핵심 개념
 - SELECT 
 - INSERT
 - UPDATE
 - DELETE

## 학습하기
### 데이터 조작어(Data Manipulation Language, DML)의 종류
데이터 조작어는 모두 동사로 시작합니다.
시작하는 동사에 따라서 다음과 같은 4가지 조작어가 있습니다.
 - SELECT - 검색
 - INSERT - 등록
 - UPDATE - 수정
 - DELETE - 삭제

### SELECT 구문의 기본문형
![](https://cphinf.pstatic.net/mooc/20180131_187/1517374752273Ba8n9_PNG/2_8_2_select__.PNG)
### SELECT 구문 예제(전체 데이터 검색)
 - 전체 데이터 검색
 - SELECT 뒤에 * 를 기술함으로써 나타낼 수 있다.
예제 : departments 테이블의 모든 데이터를 출력하시오.
`  SELECT * FROM  DEPARTMENT;`
![](https://cphinf.pstatic.net/mooc/20180131_204/15173752726665yfHB_PNG/2_8_2_select__.png)

### SELECT 구문 예제(특정 컬럼 검색)
 - SELECT 뒤에 컬럼을 콤마(,)로 구별해서 나열
예제 : EMPLOYEE 테이블에서 직원의 사번(EMPNO), 이름(NAME), 직업(JOB)을 출력하시오.
 어떤 컬럼이 있는지는 DESC 명령으로 확인
`select empno, name, job from employee;`
![](https://cphinf.pstatic.net/mooc/20180131_242/1517375406686GtLK0_PNG/2_8_2_select__%28__%29.png)
### SELECT 구문 예쩨(컬럼에 ALIAS부여하기)
 - 컬렘에 대한 ALIAS(별칭)을 부여해서 나타내는 칼럼의 HEADING을 변경할 수 있다.
 예제 : EMPLOYEE 테이블에서 직원의 사번(EMPNO), 이름(NAME), 직업(JOB)을 출력하시오.
`select empno as 사번, name as 이름, job as 직업 from employee;`
![](https://cphinf.pstatic.net/mooc/20180131_241/1517375599282HCWV3_PNG/2_8_2_select__%28_alias%29.png)
### SELECT 구문 예제(컬럼의 합성(Concatenation))
 - 문자열 결합함수 concat 사용
 예제 : employee 테이블에서 사번과 부서번호를 하나의 칼럼으로 출력하시오.
`SELECT concat( empno, '-', deptno) AS '사번-부서번호' 
FROM employee;`
![](https://cphinf.pstatic.net/mooc/20180131_100/1517375714196vQgJz_PNG/2_8_2_select__%28_%29.png)

### SELECT 구문 예제(중복행의 제거)
 - 중복되는 행이 출력되는 경우, DISTINCT 키워드로 중복행을 제거
 예제1 : 사원 테이블의 모든 부서번호를 출력하시오.(사원 수 만큼 출력된다.)
`select deptno from employee;`
![](https://cphinf.pstatic.net/mooc/20180131_181/1517375842547vAATO_PNG/2_8_2_select__%28_%29.png)
 예제2 : 사원 테이블의 부서번호를 중복되지 않게 출력하시오.
 `select distinct deptno from employee;`
![](https://cphinf.pstatic.net/mooc/20180131_259/1517375862194IANYL_PNG/2_8_2_select__%28_%29-2.png)

### SELECT 구문 예제(정렬하기)
![](https://cphinf.pstatic.net/mooc/20180227_237/15196955203980m2pE_PNG/2.PNG)

### SELECT 구문 예제(정렬하기)
예제 : EMPLOYEE 테이블에서 직원의 사번(EMPNO), 이름(NAME), 직업(JOB)을 출력하시오.
단, 이름을 기준으로 오름차순 정렬합니다.
`select empno, name, job from employee order by name;

select empno as 사번, name as 이름, job as 직업 from employee order by 이름;`
![](https://cphinf.pstatic.net/mooc/20180131_293/1517376141070o18OB_PNG/2_8_2_select__%28alias___%29.png)

![](https://cphinf.pstatic.net/mooc/20180131_190/15173761881889EX9u_PNG/2_8_2_select__%28alias__%29.png)

### SELECT 구문 예제(정렬하기)
 예제 : EMPLOYEE 테이블에서 직원의 사번(EMPNO), 이름(NAME), 직업(JOB)을 출력하시오.
단, 이름을 기준으로 내림차순 정렬합니다.
`select empno, name, job from employee order by name desc;`
![](https://cphinf.pstatic.net/mooc/20180131_124/15173762661850euMv_PNG/2_8_2_select__%28_____%29.png)

### SELECT 구문 예제(특정 행 검색 - WHERE 절)
![](https://cphinf.pstatic.net/mooc/20180227_23/1519695801630edbfc_PNG/3.PNG)
 - 산술비교 연산자
예제 : EMPLOYEE 테이블에서 고용일(hiredate)이 1981년 이전의 사원이름과 고용일을 출력하시오.
`select name, hiredate from employee where hiredate < '1981-01-01';`

![](https://cphinf.pstatic.net/mooc/20180131_47/1517377275536vNSNE_PNG/2_8_2_select__%28__-where%29.png)
 - 논리연산자
 예제 : employee 테이블에서 부서번호가 30인 사원이름과 부서번호를 출력하시오.
 `select name, deptno from employee where deptno = 30;`
![](https://cphinf.pstatic.net/mooc/20180131_226/1517377406317qRg8K_PNG/2_8_2_select__%28__-where%29-2.png)
 - IN 키워드
 예제 : employee 테이블에서 부서번호가 10또는 30인 사원이름과 부서번호를 출력하시오.
`select name, deptno from employee where deptno in (10, 30);`
![](https://cphinf.pstatic.net/mooc/20180131_165/15173774686553LyvB_PNG/2_8_2_select__%28__-where%29-3.png)
 - LIKE 키워드
 - 와일드 카드를 사용하여 특정 문자를 포함한 값에 대한 조건을 처리
 - % 는 0 에서부터 여러 개의 문자열을 나타냄
 - _는 단 하나의 문자를 나타내는 와일드 카드
 예제 : employee 테이블에서 이름에 'A'가 포함된 사원의 이름(name)과 직업(job)을 출력하시오.
 `select name, job from employee where name like '%A%';`
![](https://cphinf.pstatic.net/mooc/20180131_100/1517377500401b7GdO_PNG/2_8_2_select__%28__-where%29-4.png)
### select 구문 예제(함수의 사용)
 - UCASE, UPPER
`mysql> SELECT UPPER('SEoul'), UCASE('seOUL');
 +-----------------+-----------------+
  | UPPER('SEoul') | UCASE('seOUL') |
  +-----------------+-----------------+
  | SEOUL            | SEOUL            |
  +-----------------+-----------------+`
from 다음에 테이블이 없을 경우에는 테이블에서 조회하는 것이 아닙니다.
 - LCASE,LOWER
`mysql> SELECT LOWER('SEoul'), LCASE('seOUL');
 +-----------------+-----------------+
  | LOWER('SEoul') | LCASE('seOUL') |
  +-----------------+-----------------+
  | seoul              | seoul             |
  +-----------------+-----------------+`
 - substring
`mysql> SELECT SUBSTRING('Happy Day',3,2);
  +-----------------+-----------------+
  | SUBSTRING('Happy Day',3,2)      |
  +-----------------+-----------------+
  | pp                                       |
  +-----------------+-----------------+`
 - LPAD,RPAD
`mysql> SELECT LPAD('hi',5,'?'),LPAD('joe',7,'*');
  +------------------+-------------------+
  | LPAD('hi',5,'?')    | LPAD('joe',7,'*')   |
  +------------------+-------------------+
  | ???hi               |           ****joe    |
  +------------------+-------------------+`
 - TRIM, LTRIM, RTRIM
`mysql> SELECT LTRIM(' hello '), RTRIM(' hello ');
+-------------------------------------+
| LTRIM(' hello ') | RTRIM(' hello ')  |
+-------------------------------------+
| 'hello '            | '  hello‘            |
+-------------------------------------+`
`mysql> SELECT TRIM(' hi '),TRIM(BOTH 'x' FROM 'xxxhixxx');
+----------------+-----------------------------------+
| TRIM(' hi ')     | TRIM(BOTH 'x' FROM 'xxxhixxx') |
+----------------+-----------------------------------+
| hi                 | hi                                       |
+----------------+-----------------------------------+`
 - ABS(x):x의 절대값을 구합니다.
`mysql> SELECT ABS(2), ABS(-2);
+-----------+------------+ 
| ABS(2)     | ABS(-2)    | 
+-----------+------------+ 
| 2            | 2             | 
+-----------+------------+`
 - MOD(n,m) % : n을 m으로 나눈 나머지 값을 출력합니다.
`mysql> SELECT MOD(234,10), 253 % 7, MOD(29,9);
+----------------+------------+-------------+ 
| MOD(234,10)  | 253 % 7   | MOD(29,9) | 
+----------------+------------+-------------+ 
|      4.             |       1      |      2         | 
+----------------+------------+-------------+`
 ### SELECT 구문(함수의 사용)
FLOOR(x) : x보다 크지 않은 가장 큰 정수를 반환합니다. BIGINT로 자동 변환합니다.
CEILING(x) : x보다 작지 않은 가장 작은 정수를 반환합니다.
ROUND(x) : x에 가장 근접한 정수를 반환합니다.
POW(x,y) POWER(x,y) : x의 y 제곱 승을 반환합니다.
GREATEST(x,y,...) : 가장 큰 값을 반환합니다.
LEAST(x,y,...) : 가장 작은 값을 반환합니다.
CURDATE(),CURRENT_DATE : 오늘 날짜를 YYYY-MM-DD나 YYYYMMDD 형식으로 반환합니다.
CURTIME(), CURRENT_TIME : 현재 시각을 HH:MM:SS나 HHMMSS 형식으로 반환합니다.
NOW(), SYSDATE() , CURRENT_TIMESTAMP : 오늘 현시각을 YYYY-MM-DD HH:MM:SS나 YYYYMMDDHHMMSS 형식으로 반환합니다. 
DATE_FORMAT(date,format) : 입력된 date를 format 형식으로 반환합니다.
PERIOD_DIFF(p1,p2) : YYMM이나 YYYYMM으로 표기되는 p1과 p2의 차이 개월을 반환합니다.

