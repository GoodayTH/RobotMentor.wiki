> friend는 위험... 최대한 쓰지말자

### friend 사용

```cpp
// X.h
class X {
    friend class Y;
private:
    int mPrivateInt;
};
```

```cpp
// Y.h
#include "x.h"
class Y {
public:
    void Foo(X& x) {x.mPrivateInt += 10;}
};
```

---

### 전역 함수에서 friend 사용하기

```cpp
// X.h
class X {
    friend void Foo(X& x);
private:
    int mPrivateInt;
};
```


```cpp 
// Global
void Foo(X& x)
```