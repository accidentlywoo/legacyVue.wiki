# Linux

## 디렉토리와 파일
pws : 현재 디렉토리 경로

mkdir : 디렉토리 생성

mkdir -p : 부모디렉토리를 생성하고 자식디렉토리를 한번에 만들때
```
$mkdir -p dir1/dir2/dir3/dir4
```

= mkdir --parents dir1/dir2/dir3/dir4

ls : 현재 디렉토리의 항목들을 보여줌

touch : (안중요쓰~) 파일 만들기

ls -l : (list)디렉토리를 상세하게 볼수 있다.

-> -l : option, parameter

-> 리스트에서 맨 첫글자가 'd'~~ 라고 표현되어있으면 파일이 아니다라는 의미

ls -a : (all)모든 파일 목록

ls -al : 감춰진 파일 + 자세히 보기

-> .~~ 파일들은 감춰진 파일들이다. ls -a로 감춰진 파일까지 볼 수 있다.

cd : (change directory) ..-> 뒤로가기, 상대경로/절대경로 사용가능.

rm : (remove)

rm -r : (recursive) 순차적으로 삭제

rm --help /--man

* 대소문자 구분을 한다. 대소문자 구분에 주의를 하자


 