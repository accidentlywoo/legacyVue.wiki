## Big Data특강

***

### RDBMS의 한계

비정형데이터 처리 양을 처리할 수 없다.

Various advantages of RDBMS - Efficient, reliable, convenient, multi-user support

RDBMS는 ACID를 반드시 지킨다.(빅데이터에서는 불필요할 수도 있다.)

### NoSQL

 - Use the right system for the right job

 - NoRel(No Relational, Not only Relational)

 - SQL(혹은 관계형 모델)이 모든 경우에 대한 정답이 아님

### 좋은 분산 시스템이란?

* 항상 높은 질의 서비스를 에러없이 제공해야한다.

Design principals : ACL(Availability, Consistency, Latency)

### Availability(가용성)

Fault-tolerance is important

 - In distributed systems, more failures occur as clusters become larger.

### Fault-tolerance ( 고장 허용성 )

Replication

 - Same data are stored on multiple machines.

