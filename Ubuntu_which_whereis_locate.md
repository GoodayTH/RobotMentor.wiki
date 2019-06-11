* [참고사이트](https://webdir.tistory.com/158)

---

### which

> 명령어의 위치를 찾아주는 명령

```s
$ which find
# /bin/find
```

---

### whereis

> 명령어의 위치, 소스위치, man페이지 파일 위치를 찾아준다.

```s
$ whereis find
# find: /bin/find /usr/bin/find /usr/share/man1/find.1.gz
```

---

### locate

> 패턴의 파일을 찾을때 사용된다.

```s
$ locate *.bak
# or
$ locate -n 10 *.conf
# 10개의 *.conf파일의 위치를 찾아달라
```