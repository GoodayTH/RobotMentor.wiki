### Main 함수는 ...

```
#include A.h

void main()
{
    _a.Func();
    // A.h를 inlcude하는 것 만으로 사용이 가능!
}
```

```
// A.h
class A
{
    void Func();
};

extern A _a;
```

```
// A.cpp
#include "A.h"

void A::Func()
{
    std::cout << "print A Func";
}

A _a;
```

---

