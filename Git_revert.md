* [참고사이트](https://opentutorials.org/course/2708/15210)

---

> 두 가지만 기억하자

* `$ git reset --hard "버전id"`
* `$ git revert "버전id`

---

```s
$ git log
```

> commit2를 최신버전으로 올려보자

```
commit 48074337d1358310b84211e20f51d981088f332b
Author: kimtaehyung <taehyeong77@naver.com>
Date:   Wed May 22 16:34:23 2019 +0900

    commit4

commit 384f87dfc91b79be4f6b84743fbd283e5ddde2ab
Author: kimtaehyung <taehyeong77@naver.com>
Date:   Wed May 22 16:32:32 2019 +0900

    commit3

commit c2f6ce95fa753650f56e6aae56a3b81a409b60ac
Author: kimtaehyung <taehyeong77@naver.com>
Date:   Wed May 22 16:28:20 2019 +0900

    commit2

commit 62b69aa02ff8f01947601a3a6faed136568510f4
Author: kimtaehyung <taehyeong77@naver.com>
Date:   Wed May 22 16:25:48 2019 +0900

    message
```

```s
$ git revert c2f6ce95fa753650f56e6aae56a3b81a409b60ac
$ git log -p
```

```
commit 2db387bd0f69336e1cb1ce3e8a5dd5062e351a6b
Author: kimtaehyung <taehyeong77@naver.com>
Date:   Wed May 22 16:38:40 2019 +0900

    xRevert "commit2"
    
    This reverts commit c2f6ce95fa753650f56e6aae56a3b81a409b60ac.

diff --git a/f1.txt b/f1.txt
index bae42c5..a5bce3f 100644
--- a/f1.txt
+++ b/f1.txt
@@ -1,2 +1 @@
 test1
-test2
```

### 추적되지 않는 파일 깔끔하게 삭제하기

* [참고사이트](https://gmlwjd9405.github.io/2018/05/25/git-add-cancle.html)

> 하지만 과거 commit된 파일들의 경우 삭제가 안됨...
>
> 아마 계속 추적이 되는 듯...? -> **당연하지 ... commit을 추가한 개념이니깐?**

```s
$ git clean -f
# 디렉터리를 제외한 파일들만 삭제
$ git clean -f -d
# 디렉터리까지 삭제
$ git clean -f -d -x
# 무시된 파일까지 삭제
```

---

> 아에 commit2로 돌아가자
>
> **파일까지 모두 삭제되기에 주의해야함!**

```s
$ git reset --hard c2f6ce95fa753650f56e6aae56a3b81a409b60ac
$ git log -p
```

```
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