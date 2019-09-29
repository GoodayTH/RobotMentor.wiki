* [참고사이트](http://ajwmain.iptime.org/programming/book_summary/%5B03%5Deffective_modern_cpp/effective_modern_cpp.html#I01)
* [유투브](https://www.youtube.com/playlist?list=PL5jc9xFGsL8FWtnZBeTqZBbniyw0uHyaH)

> 참고사이트의 설명이 정말 좋음...
>
> 내가 필요한 부분만 별도로 정리함.

---

## Modern C++에 도입된 문법 정리

* [Initializer list](#Initializer-list)
* [auto type](#auto-type)
* [foreach](#foreach)
* [nullptr](#nullptr)
* [enum class](#enum-class)
* [static_assert](#static_assert)
* [Delegating Constructor](#Delegating-Constructor)

---

### Initializer list

```c
// C++03
int arr[4] = {3, 2, 4, 5};

vector<int> v;
v.push_back(3);
v.push_back(2);
v.push_back(4);
v.push_back(5);
// 매번 이렇게 선언하기 불편
```

```c
vector<int> v = {3, 4, 1, 9};
```

```c
// 내가 생성자를 만들 수 있다.
#include <initializer_list>
class boVector {
    vector<int> m_vec;
public:
    beVector(const initializer_list<int>& v) {
        for(initializer_list<int>::iterator itr = v.begin(); itr != v.end(); ++itr)
            m_vec.push_back(*itr);
    }
}

boVector v = {0, 2, 3, 4};
boVector v2{0, 2, 3, 4};
// 완벽하게 동일함.
```

---

### auto type

```c
std::vector<int> vec = {2, 3, 4, 5};

// C++ 03
for(std::vector<int>::iterator it = vec.begin(); it != vec.end(); it++)
    m_vec.push_back(*it);

// C++ 11
for(auto it = vec.begin(); it != vec.end(); it++) 
    m_vec.push_back(*it);
```

---

### foreach

```c
// C++ 03
for(vector<int>::iterator itr = v.begin(); itr != v.end(); itr++)
    cout << (*itr);

// C++ 11
for(int i : v) {
    cout << i;
}

for(auto& i : v) {
    i++;
}
```

---

### nullptr

```c
void foo(int i) { cout << "foo_int" << endl; }
void foo(char * pc) { cout << "foo_char*" << endl; }

int main() {
    // C++03
    foo(NULL);      // Ambiguity(모호)

    // C++11
    foo(nullptr);   // call foo(char*)
}
```

---

### enum class

```c
// C++ 03
enum apple {green_a, red_a};
enum orange {big_o, small_o};
apple a = green_a;
orange o = big_o;

if (a == o)
    cout << "오류"
else
    cout << "정상"
```

```c
// C++ 11
enum class apple {green, red};
enum class orange {big, small};
apple a = apple::green;
orange o = orange::big;
```

---

### static_assert

```c
// run-time assert
assert(myPointer != NULL)

// Compile time assert(C++11)
static_assert(sizeof(int) == 4);
```

---

### Delegating Constructor

```c
class dog {
public:
    dog() { ... }
    dog(int a) { dog(); doOtherThings(a); }
};

// C++ 03
class dog {
    init() { ... };
public:
    dog() { init(); }
    dog(int a) { init(); doOtherTings(); }
};
```

```c
// C++ 11
class dog {
public:
    dog() { ... }
    dog(int a) : dog() { doOtherTings(); }
};
```