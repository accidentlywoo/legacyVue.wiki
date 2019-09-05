ipconfig getifaddr en0 : 내 로컬 ip주소 확인 방법

du -sh* : 파일 용량을 확인할 수 있는 명령어

pwd : 현제 디렉토리의 경로를 표시

ls -la : 현제 디렉토리 안에 있는 파일들 목록들을 보여준다.(-la 생략가능)

ll : 현제 디렉토리 안에 파일들 목록들을 보여준다.

cp : 원본복사

ex) cp web/bin : web 폴더를 /bin에 복사한다.

mv : 원본이동

ex) mv web/bin : web 폴더를 /bin에 이동한다.

ex) mv test11/~/desktop : 'test11' 폴더를 desktop으로 이동한다.

mkdir :  폴더 생성 

ex) mkdir web : "web" 폴더(Directory)를 현제 경로에 생성

ex) mkdir tdt so aa test : 2개이상의 Directory를 연속으로 생성

touch : 파일만들기

ex) touch index.html
ex) touch js/app.js

grep : 다른 세션에서 실행되고 있는 프로세스도 찾을 수 있고, 명령행 전체를 옵션으로 참고할 수도 있다.

ln : 링크 ?

who : 현제 접속 또는 로그인중인 모든 사용자를 찾는다.

ps(옵션) : 현재 실행중인 모든 프로세서 표시

ps -ax : 현재 실행중잉 모든 모든 프로세스 리스트(PID, TTY, TIME CMD) 

ps -ax | grep <application name> : 구체적인 프로세스 보기

ex) ps -ax | grep tomcat

cf) ps -ef | grep tomcat

-> 차이점 구분쓰


kill 프로세서명 : 프로세서를 강제 종료 한다.

killall -9 <process name> : 프로세스명이 일치하는 경우 : -9는 kill신호를 보내라는 뜻.

옵션들 : -e : 로그 출력, -f : 명령행 전체 참조, -9 옵션을 다른 옵션과 따로 지정해야 하는 점에 주의

kill -9 PID : 프로세스 ID(PID)로만 종료할 프로세스를 지정할 수 있다.

ps | grep -> pgrep : 단축표현 가능.

find (파일명~) : 파일명~ 찾는다.

sudo : root 권한.

~ : home directory 이동

exit/logout :  터미널을 안전하게 종료한다.

rm/rm -r : 원본 삭제

rmdir : 폴더삭제 : 폴더안에 파일이없어야한다.

---
## 서버 킬링 방법

➜  ohprint-batch git:(develop) ps -ef | grep tomcat

  501  2585     1   0  3:04PM ??         0:29.59 /Library/Java/JavaVirtualMachines/jdk1.8.0_221.jdk/Contents/Home/bin/java -Djava.util.logging.config.file=/Users/green/Library/Caches/IntelliJIdea2016.3/tomcat/Unnamed_ohprint-batch_2/conf/logging.properties -Djava.util.logging.manager=org.apache.juli.ClassLoaderLogManager -Dspring.profiles.active=kor -Ddeploy=local -Dserver.type=web -Dcom.sun.management.jmxremote= -Dcom.sun.management.jmxremote.port=1099 -Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.authenticate=false -Djava.rmi.server.hostname=127.0.0.1 -Djdk.tls.ephemeralDHKeySize=2048 -Djava.protocol.handler.pkgs=org.apache.catalina.webresources -Dignore.endorsed.dirs= -classpath /Users/green/Dev/servers/apache-tomcat-8.0.51/bin/bootstrap.jar:/Users/green/Dev/servers/apache-tomcat-8.0.51/bin/tomcat-juli.jar -Dcatalina.base=/Users/green/Library/Caches/IntelliJIdea2016.3/tomcat/Unnamed_ohprint-batch_2 -Dcatalina.home=/Users/green/Dev/servers/apache-tomcat-8.0.51 -Djava.io.tmpdir=/Users/green/Dev/servers/apache-tomcat-8.0.51/temp org.apache.catalina.startup.Bootstrap start
  501  3114     1   0  3:15PM ??         0:28.20 /Library/Java/JavaVirtualMachines/jdk1.8.0_221.jdk/Contents/Home/bin/java -Djava.util.logging.config.file=/Users/green/Library/Caches/IntelliJIdea2016.3/tomcat/Unnamed_ohprint-batch_3/conf/logging.properties -Djava.util.logging.manager=org.apache.juli.ClassLoaderLogManager -Dspring.profiles.active=kor -Ddeploy=local -Dserver.type=web -Dcom.sun.management.jmxremote= -Dcom.sun.management.jmxremote.port=1098 -Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.authenticate=false -Djava.rmi.server.hostname=127.0.0.1 -Djdk.tls.ephemeralDHKeySize=2048 -Djava.protocol.handler.pkgs=org.apache.catalina.webresources -Dignore.endorsed.dirs= -classpath /Users/green/Dev/servers/apache-tomcat-8.0.51/bin/bootstrap.jar:/Users/green/Dev/servers/apache-tomcat-8.0.51/bin/tomcat-juli.jar -Dcatalina.base=/Users/green/Library/Caches/IntelliJIdea2016.3/tomcat/Unnamed_ohprint-batch_3 -Dcatalina.home=/Users/green/Dev/servers/apache-tomcat-8.0.51 -Djava.io.tmpdir=/Users/green/Dev/servers
/apache-tomcat-8.0.51/temp org.apache.catalina.startup.Bootstrap start
  501  3160     1   0  3:22PM ??         0:26.28 /Library/Java/JavaVirtualMachines/jdk1.8.0_221.jdk/Contents/Home/bin/java -Djava.util.logging.config.file=/Users/green/Library/Caches/IntelliJIdea2016.3/tomcat/Unnamed_ohprint-batch_3/conf/logging.properties -Djava.util.logging.manager=org.apache.juli.ClassLoaderLogManager -agentlib:jdwp=transport=dt_socket,address=127.0.0.1:54613,suspend=y,server=n -Dspring.profiles.active=kor -Ddeploy=local -Dserver.type=web -Dcom.sun.management.jmxremote= -Dcom.sun.management.jmxremote.port=1097 -Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.authenticate=false -Djava.rmi.server.hostname=127.0.0.1 -Djdk.tls.ephemeralDHKeySize=2048 -Djava.protocol.handler.pkgs=org.apache.catalina.webresources -Dignore.endorsed.dirs= -classpath /Users/green/Dev/servers/apache-tomcat-8.0.51/bin/bootstrap.jar:/Users/green/Dev/servers/apache-tomcat-8.0.51/bin/tomcat-juli.jar -Dcatalina.base=/Users/green/Library/Caches/IntelliJIdea2016.3/tomcat/Unnamed_ohprint-batch_3 -Dcatalina.home=/Users/green/Dev/servers/apache-tomcat-8.0.51 -Djava.io.tmpdir=/Users/green/Dev/servers/apache-tomcat-8.0.51/temp org.apache.catalina.startup.Bootstrap start
  501  3770  3740   0  3:32PM ttys001    0:00.00 grep --color=auto --exclude-dir=.bzr --exclude-dir=CVS --exclude-dir=.git --exclude-dir=.hg --exclude-dir=.svn tomcat

➜  ohprint-batch git:(develop) kill -9 2585

➜  ohprint-batch git:(develop) kill -9 3114

➜  ohprint-batch git:(develop) kill -9 3160

➜  ohprint-batch git:(develop) ps -ef | grep tomcat

  501  3806  3740   0  3:33PM ttys001    0:00.00 grep --color=auto --exclude-dir=.bzr --exclude-dir=CVS --exclude-dir=.git --exclude-dir=.hg --exclude-dir=.svn tomcat

➜  ohprint-batch git:(develop) kill -9 3806 
       
kill: kill 3806 failed: no such process

➜  ohprint-batch git:(develop) ps -ef | grep tomcat

  501  3824  3740   0  3:33PM ttys001    0:00.00 grep --color=auto --exclude-dir=.bzr --exclude-dir=CVS --exclude-dir=.git --exclude-dir=.hg --exclude-dir=.svn tomcat

➜  ohprint-batch git:(develop) kill -9 3824        

kill: kill 3824 failed: no such process
