cpp_array
===

> 사실 중요성이 크게 떨어진다... 알아만 두자...
>
> 단순 C스타일 배열을 추상화

---

```c
#include <array>

std::array<int, 3> numbers;

numbers[0] = 1;

std::cout << numbers.size() << std::endl;       // 3
std::cout << numbers.max_size() << std::end;    // 3
```

* 요소 수를 기억하지 않는다.

* std::algorithm이나 반복자를 쓰고 싶을때 쓰게 된다.

---

