cpp_func_template
===

* 템플릿이란 자료형마다 중복된 코드를 방지하기 위한 목적
* STL 컨테이너 또한 템플릿이다.

```c
#include <vector>

int main() {
    // <int> 라는 템플릿
    std::vector<int> scores;

    scores.push_back(10);
    scores.push_back(50);

    return 0;
}
```

---

```c
template<typename T>
T Add(T a, T b)
{
    return a + b;
}

Add<int>(3, 10);
Add<float>(3.14f, 10.14f);
```

---

### typename, class 차이는?

* 사실상 차이가 없다
* 그냥 보기편하게 typename을 쓰자

---

