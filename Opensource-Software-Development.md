## Opensource Software Development

***

### 오픈소스 프로젝트는 어떻게 개발이 이루어질까?
> 각종 오픈소스(OS, framework, lib)의 기술내용이 아닌 개발 매커니즘(오픈소스 개발방식)

* Git은 History 관리
* Git은 Collaboration Tool
* Hello world 찍을 때, Git이 Needs인 세상 == 오픈소스 프로젝트

### Not Github
* Apache
* Linux kernel
* GNU
* Webkit

### Github
* NodeJS

### 오픈소스 프로젝트 uftrace : 간단한 소개

* Pull request - 내 커밋을 남의 레파지토리에 제출

* 리뷰와 디스커션이 가능한 단위별로 커밋을 나누는 것이 좋다.버그 트래킹을 할 때 용이하다.
> 블래임을 뜰때 조심해야하는 것은, 블래임은 최신버전으로 덮어 진다.

* 리뷰와 디스커션이이 중심이되어야 오픈소스라고 할 수 있다.

* Issue / Disscusion 과정

### git 협업하기!
> 충돌 방지 3단계 이해하기 'rebase' 


```
$git remote add upstream https://github.com/team/a.git
$git fetch upstream master
$git rebase upstream/master

$git push origin master -f
```

### branch
* 같은 폴더인데 가상화를 한번 더 해서 사용 .git에 저장
```
git diff  <- 수정분
git checkout 브랜치명 <- 파일단위로 핸들링 가능하다.
``` 