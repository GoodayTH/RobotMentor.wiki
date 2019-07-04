cpp_specialization
===

> 사실 그리 많이 쓰이지는 않는다. 알아두는 정도?

* 특정한 템플릿 매개변수를 받도록 템플릿 코드를 커스터마이즈할 수 있음

```c
template <class T, class Allocator>
class std::vector<T, Allocator> {} // 모든 형을 받는 제네릭 vector

template <class Allocator>
class std::vector<bool, Allocator> {} // bool 형을 받는 특수화 vector
// bool형이 들어오면 여기로 들어가라!
```

* `std::vector<bool>` 특수화는 가치가 좀 있음
    * 메모리가 쪼들리는 플랫폼이라면?

---

* 전체 템플릿 특수화

```c
template<typename VAL, typename EXP>
VAL Power(const VAL value, EXP exponent) {} // 모든형을 받음

template<>
float Power(flaot value, float exp)         // float을 받도록 특수화
```

* 부분 템플릿 특수화

```c
template<class Allocator>
class std::vector<bool, Allocator>
```