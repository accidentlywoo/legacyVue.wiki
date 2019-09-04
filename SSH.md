# SSH
Secure Shell은 네트워크 상의 다른 컴퓨터에 로그인하거나 원격 시스템에서 명령을 실행하고 다른 시스템으로 파일을 복사할 수 있도록 해주는 응용프로그램 또는 그  프로토콜을 가리킨다. 기존의 rsh, rlogin, 텔넷등을 대체하기 위해 설계되었으며, 강력한 인증 방법 및 안전하지 못한 네트워크에서 안전하게 통신을 할 수 있는 기능을 제공한다.기본적으로 22번 포트를 사용한다.
즉,시큐어쉘은 암호화된 네트워크 프로토콜로써, 일반적으로 암호화 하지 않은 네트워크 위에서 암호화된 접속 및 서비스 사용을 위해 사용된다. 시큐어쉘을 통한 모든것은 암호화 되어 동작하기 때문에 중간에 메세지를 가로채더라도 원문을 알 수가 없다.

tar : 여러개의 파일 및 디렉토리를 하나의 압축 파일로 묶음

1. 파일의 압축/해제
```
$tar cvfpz home.tar aa.html bb.html
```

aa.html과 bb.html을 home.tar로 묶음

풀기 -> ```$tar xvfpz home.tar```

2. 디렉토리 압축/해제

```
$tar cvfpz home.tar.gz public_html
```

풀기 -> ```tar xvfpz home.tar.gz```

vi : 간단한 파일 편집기(도스의 edit기능 $소스를 확인할 때 유용)

ex) vi abc.html

i/a : 입력모드

/단어명 : 해당 단어의 검색

:set nu : 편집중인 문서의 줄 번호를 보여줌

:set nonu : 편집중인 문서의 줄 번호를 보여주지 않음

:w : 저장

:wq,:x : 편집 중인 파일을 저장하고 종료

:wq!, :x! : 편집 중인 파일을 강제로 저장하고 종료(읽기전용 파일도 가능)

:q1 : 편집 중인 파일을 저장하지 않고 종료

mkdir : 디렉토리 생성하기

rmkdir : 디렉토리 삭제하기

### 기타 명령어

whois : 도메인의 정보를 확인

nslookup : 도메인의 IP확인

ex) 외부회선은 : ns.daum.net, ns.naver.com등이 있다.

ping : 도메인의 연결 상태 확인

ex) ping abc.co.kr

### MySQL 백업 및 복구관련

SSH로 접속 후 [root@web-XX~]# mysql -u DB아이디 -P DB명

Enter password : DB패스워드 입력

mysql> : 접속상태

---

백업 : mysqldump -u ID -p DB명 >file명.sql

Enter password : DB패스워드 입력

특정 테이블만 백업 : mysqldump -u root -p DB명 TABLE명 > TABLE명.sql

Enter password : DB패스워드 입력

복구 : mysql -u 아이디 -p 디비명<파일이름.sql

Enter password : DB패스워드 입력

mysql-V : mysql의 버전 확인




