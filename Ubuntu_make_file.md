* [참고사이트1](https://bowbowbow.tistory.com/12) : make전반적 내용
* [참고사이트2](https://powergi.tistory.com/entry/%ED%8E%8C-Makefile%EC%9D%84-%EB%A7%8C%EB%93%A4%EC%96%B4%EB%B3%B4%EC%9E%90-1) : 심화
* [참고사이트3](http://blog.naver.com/PostView.nhn?blogId=muri1004&logNo=220683116239&parentCategoryNo=&categoryNo=&viewDate=&isShowPopularPosts=false&from=postView) : 좋은설명
* [-L, -I에 관하여](https://stackoverflow.com/questions/519342/what-is-the-difference-between-i-and-l-in-makefile)

---

### 예제

![이미지](Ubuntu_make_file_image_1.png)

> 위 그림대로 diary_exe를 만들어보고 싶다.

```s
$ gedit diary.h
```

```c
// diary.h
#include <stdio.h>

void memo();
void calendar();
```

```s
$ gedit memo.c
$ gedit calendar.c
$ gedit main.c
```

```c
// memo.c
#include "diary.h"

void memo(){
    printf("I'm function memo! \n");
}
```

```c
// calendar.c
#include "diary.h"

void calendar(){
    printf("I'm function Calendar() \n");
}
```

```c
// main.c
#include "diary.h"

int main(void) {
    memo();
    calendar();
    return 0;
}
```

> 컴파일은 아래와 같은 방법으로 해야한다.

```s
$ gcc -c -o memo.o memo.c
$ gcc -c -o calendar.o calendar.c
$ gcc -c -o main.o main.c
```

> -c : object파일을 생성하는 옵션<br>
> -o : 생성 될 파일의 이름을 지정하는 옵션<br>

```s
$ gcc -o diary_exe main.o memo.o claendar.o
```

> 매번이런식의 빌드가 쉽지 않다...

---

### makefile 구성

* 매크로
* 목적파일
* 의존성
* 명령어

![이미지](Ubuntu_make_file_image_2.png)

```s
$ gedit Makefile
```

```
diary_exe : memo.o calendar.o main.o
    gcc -o diary_exe memo.o calendar.o main.o

memo.o : memo.c
    gcc -c -o memo.o memo.c

calendar.o : calendar.c
    gcc -c -o calendar.o calendar.c

main.o : main.c
    gcc -c -o main.o main.c

clean :
    rm *.o diary_exe
```

> 명령어 창에서 

```s
$ make
```

> makefile을 실행해준다.

---

### 매크로 사용법

```
CC = gcc
CFLAGS = -W -WALL
TARGET = diary_exe

$(TARGET) : memo.o calendar.o main.o
    $(CC) $(CFLAGS) -o $(TARGET) memo.o claendar.o main.o

memo.o : momo.c
    $(CC) $(CFLAGS) -c -o memo.o memo.c

claendar.o : claendar.c
    $(CC) $(CFLAGS) -c -o claendar.o claendar.c

main.o : main.c
    $(CC) $(CFLAGS) -c -o main.o main.c

clean :
    rm *0. diary_exe
```

> -W -Wall 컴피일 시 컴파일 되지 않을 정도의 오류라도 모두 출력해달라(그냥 받아들이자)

### 좀 더 효율적으로 개선

```
CC = gcc
CFLAGS = -W -WALL
TARGET = diary_exe
OBJECTS = memo.o main.o calendar.o

all : $(TARGET)

$(TARGET) : $(OBJECTS)
    $(CC) $(CFLAGS) -o $@ $^

clean :
    rm *.o diary_exe
```

* `$@` : 현재 타겟의 이름
* `$^` : 현태 타겟의 종속 항목 리스트