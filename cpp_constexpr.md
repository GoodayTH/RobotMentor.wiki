cpp_constexpr
===

> constexpr설명에 앞서 아래 예시를 먼저 보자

```c
// 템플릿 메타프로그래밍
template <int T>
struct Fibonacci
{
    enum { value = (Fibonacci<T-1>::value + Fibonacci<T-2>::value) };
}

// 이 템플릿 메타프로그래밍에는 조건문이 없다.
// 그 대신 구조체 오버로딩 같은 방법을 사용하여 
// 0, 1, 2와 같은 특수 케이스를 처리한다.

template <>
struct Fibonacci<0>
{
    enum { value =  1 };
};

template <>
struct Fibonacci<1>
{
    enum { value = 1 };
}

template <>
struct Fibonacci<2>
{
    enum { value = 1 };
}
```

```c
// Main
int x = Fibonacci<45>::value;
cout << x << endl;
```

* 이렇게 한 이유는 실행시 상수값으로 넣기위함인데 ... 그에 따른 단점은
* 코드를 보기 힘들고
* `Fibonacci<45>::value;` 가 함수인가 싶음

---

### 그래서 constexpr로 어떻게 해결하는데?

> constexpr : 컴파일러야 할 수 있다면 니가 최종 적으로 이 값을 상수로 바꿔줘
>
> 할 수 없다면 함수로!

```c
constexpr unsigend int fibonacci(unsigned int i)
{
    return (i <= 1u) ? i : (fibonacci(i-1) + fibonacci(i-2));
}
```

* 컴파일 시에 값 평가를 강제하기 위해서 탬플릿 메타프로그래밍을 남용!
* 이러지 않아도 컴파일러가 자발적으로 그렇게 해주는 경우도 있기는 함
* constexpr가 프로그래머의 의도를 보여주는 더 나은 방법!

* 우리의 의도는 컴파일 도중에 값을 평가하는 것!
* 컴파일러가 컴파일 도중에 변수들을 결정지어 준다.
* 함수는 최대한 결정지어주려 노력!

---

### 그래서 언제되고 언제안되는데??

```c
constexpr int Factorial(int n)
{
    return n <= 1 ? 1 : n * Factorial(n-1);
}

// Main
int value = 3;
int result1 = Factorial(value);             // Ok
constexpr int result2 = Factorial(value);       
// Compile Error : value가 변수이기에 컴파일러 입장에서는 값을 정해주지 못한다.
constexpr int result3 = Factorial(3);           // Ok
```

> 추가적으로 Factorial(30)등 계산이 많아지면 constexpr을 못쓰게 막는다.
>
> `constexpr int result3 = Factorial(30);` 는 컴파일 에러임

---

### const VS constexpr (변수)

#### const

* 변경을 불허한다.

#### constexpr

* 컴파일 시에 평가해주었으면 좋겠다.

> 흐미...? 역시 예시로 설명

```c
const int num = 1;          // Ok
num = 10;                   // Comfile Error

constexpr int num1 = 2;     // Ok
num1 = 10;                  // Comfile Error

int num2 = 3;
constexpr int num3 = num2;  // Comfile Error

const int num4 = 4;
constexpr int num5 = num4;  // Ok

constexpr int num6 = 6;  // Ok
constexpr int num7 = num6;  // Ok
```

---

### const VS constexpr (함수)

#### const

* 멤버 함수에만 사용 가능
* 멤버 변수를 바꿀 수 없음

#### constexpr

* 멤버와 비멤버 함수에 둘다 사용가능
* C++14부터는 멤버 변수를 바꿀 수 있음

```c
constexpr int Fibonacci(int i) {}       // Ok
int Fibonacci(int i) {} const           // Comfile Error : 저 위치에 const있다는 자체가 컴파일 에러임

constexpr int Champion::GetWinCount()   // Ok (C++14)
{
    mWinCount = 10;
    return mWinCount;
}

constexpr int Champion::GetWinCount() const
{
    mWinCount = 10;                     // Comfile Error
    return mWinCount;
}
```

---

### Example : 배열의 길이 정하기

```c
class FixedArray
{
public:
    // ...
private:
    enum { MAX = 10 };
    int mArray[MAX];
}
```

```c
class FixedArray
{
public:
    // ...
private:
    static constexpr int MAX = 10;
    int mArray[MAX];
}
```

> 하지만 ... enum이 더 깔끔하지 않나? 
>
> 특별한 이유가 없다면 enum쓰자
