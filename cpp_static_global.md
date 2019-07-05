static / global / extern 비교
===

`static`: 전역변수, 해당 소스파일내에서만 유효하게 쓰겠다.<br>
`extern` : 전역변수, 다른 소스에서도 인식할 수 있게 쓰겠다.

요점은 static 전역변수로 선언하면, 다른 소스파일에서는 그 변수를 직접 바꿀 수도, 알 수도 없다.

하지만 static 전역변수를 선언한 오브젝트에서 이 변수를 바꿀 수 있는 함수를 제공한다면, 다른 오브젝트에서 함수를 호출하는 방식으로 전역변수의 값을 바꿀 수 있다.

```c

// main.cpp
extern int global_var;

void main()
{
    global_var = 99;
    Sub s;

    printf("%d\n", global_var);
    // 100 출력
}

// sub.cpp
int global_var;
// 사용할때는 extern 사용금지

class Sub{
public:
    Sub() {
        global_var = 100;
    }
};

```

---

```c

// main.cpp
static int global_var;

void main()
{
    global_var = 99;
    Sub s;

    printf("%d\n", global_var);
    // 99 출력
}

// sub.cpp
int global_var;
// 사용할때는 extern 사용금지

class Sub{
public:
    Sub() {
        global_var = 100;
    }
};

```

[참고사이트](http://egloos.zum.com/rucaus/v/2364464)<br>