cpp_class_template
===

> 클래스도 템플릿을 만들 수 있나요?

---

```c
class MyIntArray
{
public:
    bool Add(int data);
    MyIntArray();

private:
    enum { MAX = 3 };       // 이런식으로 초기 Array의 개수를 선언(장점이 있는데 강의서 들을 것.)
    int mSize;
    int mArray[MAX];
};

// main
#include "MyIntArray.h"

int main() {
    MyIntArray scores;

    scores.Add(10);     // true
    scores.Add(20);     // true
    scores.Add(30);     // true
    scores.Add(40);     // false
}
```

> Add에 int형만 가능하게 할 것인가?

---

> 주의할 점은 클래스 템플릿의 경우 헤더파일에 선언부도 들어가야한다는 점
>
> 그렇지 않을 시 컴파일 에러 발생

```c
// MyArray.h
#pragma once
template<typename T>
class MyArray {
public:
    bool Add(T data);
    MyArray();
private:
    enum { MAX = 3 };
    int mSize;
    T mArray[MAX];
};

template<typename T>
bool MyArray<T>::Add(T data)
{
    // do something
}

template<typename T>
MyArray<T>::MyArray() : 
    mSize(0)
{
    
}
```

```c
// main
MyArray<int> scores;        // OK
MyArray scores;             // Error
```

---

### 클래스 템플릿 트릭

> Vector의 크기를 내가 지정하고 싶다.(FixedVector)

```c
// FixedVector.h
template<typename T, size_t N>
class FixedVector
{
public:
    //
private:
    T mArray[N];
};

template<typename T, size_t N>
FixedVector<T, N>::FixedVector() :
    mSize(0)
{
}

// others
```

```c
// main.cpp
FixedVector<int, 16> number;
```

---

