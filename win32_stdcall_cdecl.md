* [참고사이트](http://www.tipssoft.com/bulletin/board.php?bo_table=FAQ&wr_id=625)

---

### 함수의 Caller와 Callee에 대해서

> 함수는 함수를 호출하는 Caller와 Callee로 구분된다.

```c
void main()
{
    Sum(3, 5);
    // Sum을 Call하는 main은 Caller가 된다.
}

void Sum(int param_a, int param_b)
{
    // 호출되는 Sum은 Callee가 된다.
}
```

---

### __stdcall, __cdecl

> 우선 각 차이점은 아래와 같다.

#### __stdcall

* 매개변수 전달 순서 : 오른쪽 -> 왼쪽
* 스택정리 책임 : Callee
* 호출 규정이 적용되는 함수 : 매개변수의 개수가 고정된 함수
* 이름 변환 규정 : "_함수명@인자목록바이트수"
* 실행 파일 크기 : 작다

#### __cdecl

* 매개변수 전달 순서 : 왼쪽 -> 오른쪽
* 스택정리 책임 : Caller
* 호출 규정이 적용되는 함수 : 매개변수의 개수가 가변적 함수
* 이름 변환 규정 : "_함수명"
* 실행 파일 크기 : 크다

> * (참고1) 매개변수의 개수가 가변적이라는 말은 printf, scanf를 떠올리면 될 것이다.
> * (참고2) 실행 파일의 크기에 차이가 있는 이유는 __stdcall은 매개변수의 크기가 고정이기에 한 번 함수를 생성하면 재 활용하여 사용, __cdecl은 매개변수가 매변 변경되기에 함수가 호출될 때마다 새로 코드를 생성한다.

---

### WIN32에서 이걸 쓴다고??? 난 본적이 없는데??

> 보통 아래와 같이 define되어 있다.

```c
#define     CALLBACK    __stdcall
#define     WINAPI      __stdcall
#define     WINAPIV     __cdecl
```

---

### _fastcall은 뭔가?

* 함수 호출 시 매개변수를 스택이 아닌 레지스터리에 저장
* 스택에 인자를 저장하지 않기에 코드가 간결하고 수행속도가 빠르다.