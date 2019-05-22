* [참고사이트](https://opentutorials.org/course/2708/15170)

---

### 깃 생성

```s
$ mkdir gitfth
$ cd gitfth
$ git init
```

> 이러면 `.git`이 생성됨

### 파일 git에 스테이징(추가)해 보기

```s
$ gedit f1.txt
# 아무 문자나 추가
$ git add f1.txt 
# Or `$ git add *` 도 가능
$ git status
```

> 아마 아래와 같은 결과가 나올 것.
>
> 말인 즉... f1.txt을 깃에 스테이징 했다는 말

```
현재 브랜치 master

최초 커밋

커밋할 변경 사항:
  (스테이지 해제하려면 "git rm --cached <파일>..."을 사용하십시오)

	새 파일:       f1.txt
```

### 사용자 정보 추가

> 커밋을 위해서 필요하다고 생각

```s
$ git config --global user.name "name"
$ git config --global user.email "email"
```

### 커밋

```s
$ git commit -m "message"
$ git status
```

> 결과는 아래와 같고

```
현재 브랜치 master
커밋할 사항 없음, 작업 폴더 깨끗함
```

```s
$ git log
```

> 커밋 결과를 볼 수 있다.

```
commit 62b69aa02ff8f01947601a3a6faed136568510f4
Author: kimtaehyung <taehyeong77@naver.com>
Date:   Wed May 22 16:25:48 2019 +0900

    message
```

### 변경사항 확인하기

```s
$ gedit f1.txt
# test1
# test2
$ git add *
$ git commit -m "commit2"
$ git log -p
```

> 결과의 해석이 필요하다.

```
commit c2f6ce95fa753650f56e6aae56a3b81a409b60ac
Author: kimtaehyung <taehyeong77@naver.com>
Date:   Wed May 22 16:28:20 2019 +0900

    commit2

diff --git a/f1.txt b/f1.txt
# a/f1.txt대비 b/f1.txt의 차이점을 보자
# 참고로 a는 직전버전을 의미한다. b는 현재버전이겠지?

index a5bce3f..bae42c5 100644
--- a/f1.txt
+++ b/f1.txt
# a/f1.txt에는 없고 b/f1.txt에는 추가된 사항이 있는데

@@ -1 +1,2 @@
 test1
+test2
# 요녀석이다.

commit 62b69aa02ff8f01947601a3a6faed136568510f4
Author: kimtaehyung <taehyeong77@naver.com>
Date:   Wed May 22 16:25:48 2019 +0900

    message

diff --git a/f1.txt b/f1.txt
new file mode 100644
index 0000000..a5bce3f
--- /dev/null
+++ b/f1.txt
@@ -0,0 +1 @@
+test1
```

```s
$ gedit f2.txt
# test3
$ git add *
$ git commit -m "commit3"
$ git log -p
```

```
Author: kimtaehyung <taehyeong77@naver.com>
Date:   Wed May 22 16:32:32 2019 +0900

    commit3

diff --git a/f2.txt b/f2.txt
new file mode 100644
index 0000000..df6b0d2
--- /dev/null
+++ b/f2.txt
@@ -0,0 +1 @@
+test3

commit c2f6ce95fa753650f56e6aae56a3b81a409b60ac
Author: kimtaehyung <taehyeong77@naver.com>
Date:   Wed May 22 16:28:20 2019 +0900

    commit2

diff --git a/f1.txt b/f1.txt
index a5bce3f..bae42c5 100644
--- a/f1.txt
+++ b/f1.txt
@@ -1 +1,2 @@
 test1
+test2

commit 62b69aa02ff8f01947601a3a6faed136568510f4
Author: kimtaehyung <taehyeong77@naver.com>
Date:   Wed May 22 16:25:48 2019 +0900

    message

diff --git a/f1.txt b/f1.txt
new file mode 100644
index 0000000..a5bce3f
--- /dev/null
+++ b/f1.txt
@@ -0,0 +1 @@
+test1
```

```s
$ gedit f2.txt
# test3
# test4
$ gedit f3.txt
# test5
$ git add *
$ git commit -m "commit4"
$ git log -p
```

```
Author: kimtaehyung <taehyeong77@naver.com>
Date:   Wed May 22 16:34:23 2019 +0900

    commit4

diff --git a/f2.txt b/f2.txt
index df6b0d2..aff86f2 100644
--- a/f2.txt
+++ b/f2.txt
@@ -1 +1,2 @@
 test3
+test4
diff --git a/f3.txt b/f3.txt
new file mode 100644
index 0000000..4f346f1
--- /dev/null
+++ b/f3.txt
@@ -0,0 +1 @@
+test5
```

### 서버로 올리기

```s
$ git push origin master
```