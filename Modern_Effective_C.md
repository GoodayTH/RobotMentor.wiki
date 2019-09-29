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
* [Override (for virtual function)](#Override-(for-virtual-function))
* [final](#final)
* [Compiler Generated Default Constructor](#Compiler-Generated-Default-Constructor)
* [delete](#delete)
* [constexpr](#constexpr)
* [New String Literals](#New-String-Literals)
* [lambda function](#lambda-function)

## Effective Modern C++

* [Rvalue Reference](#Rvalue-Reference)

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

---

### Override (for virtual function)

```c
// C++ 03
class dog {
    virtual void fn_A(int);
    virtual void fn_B() const;
};

class yellowdog : public dog {
    virtual void fn_A(float);      // 새로운 함수가 생성됨
    virtual void fn_B();           // 역시 새로운 함수가 생성됨
};
```

```c
// C++ 11
class dog {
    virtual void fn_A(int);
    virtual void fn_B() const;
    void fn_C();
};

class yellowdog : public dog {
    virtual void fn_A(float) override;      // Error(no function to override)
    virtual void fn_B() override;           // Error
    void fn_C() override;                   // Error
};
```

---

### final

```c
class dog final {
    // no class can be derived from dog
};

class dog {
    virtual void bark() final;
    // No class can override bark()
}
```

---

### Compiler Generated Default Constructor

```c
// C++ 03
class dog {
    dog(int age) {}
};

dog d1;     // Error (compiler will not generate the default constructor)
```

```c
// C++ 11
class dog {
    dog(int age);
    dog() = defualt;
};
```

---

### delete

```c
// C++ 03
class dog {
    dog(int age) {}
};

dog a(2);
dog b(3.0);     // 3.0 is converted from double to int
a = b;          // Compiler generated assignment operator
```

```c
// C++ 11
class dog {
    dog(int age) {}
    dog(double) = delete;
    dog& operator=(const dog&) = delete;
};
```

---

### constexpr

```c
int arr[6];
int A() { return 3; }
int arr[A() + 3];       // Compile Error

// C++11
constexpr int A() { return 3; }
// Force the computation to happen at compile time.

int arr[A()+3];
// Create an array of size 6

// Write faster program with constexpr
constexpr int cubed(int x) { return x * x * x; }

int y = cubes(1789);
// computed at compile time
```

---

### New String Literals

```c
// C++ 03
char * a = "string";

// C++ 11
char * a = u8"string";       // to define an UTF-8 string
char16_t * b = u"string";    // to define an UTF-16 string
char32_t * c = U"string";    // to define an UTF-32 string
char * d = R"string \\";        // to define raw string.
```

> (참고) UTF-8 : 유니코드를 위한 문자 인코딩 방식 중 하나
>
> 한 문자를 나타내기 위해서 1~4bytes까지를 사용

> (참고2) 유니코드 vs 멀티바이트 :
>
> 유니코드 - 아스키 코드 뿐만 아니라 한글, 일어등을 모두 한 문자표로 표현
>
> 멀티바이트 - 아스키 코드 문자표에 추가하여 다른 문자표현
>
> * [자세한 사항은 여기로](mfc_mul_uni))

---

### lambda function

```c
cout << [](int x, int y{return x+y}(3,4)) << endl;
// Output : 7

auto f = [](int x, int y){return x+y;};
cout << f(3, 4) << endl;
// Output : 7 
```

> 함수를 매개변수로 넣을 수 있다.

```c
template<typename func>
void filter(func f, vector<int> arr) {
    for(auto i : arr) {
        if(f(i))
            cout << i << " ";
    }
}

int main() {
    vector<int> v = {1, 2, 3, 4, 5, 6};

    filter([](int x) {return (x>3);}, v);           // Output: 4 5 6
    filter([](int x) {return (x>2 && x<5);}, v);    // Output : 3 4

    int y = 4;
    filter([&](int x) {return (x>y);}, v);
    // Output : 5 6
    // Note : [&] tells compiler that we want variable capture(lambda can access local variable)
}
```

---

### Rvalue Reference

1. Moving semantics
2. Perfect forwarding

```c
// What is rvalue reference?
int main() {
    int a = 5;
    // a is a lvalue
    int& b = a;
    // b is a lvalue reference

    int&& c;
    // c is a rvalue reference
}
```

```c
void printInt(int& i) {cout << "lvalue reference: " << i << endl;}
void printInt(int&& i) {cout << "rvalue reference: " << i << endl;}

int a = 5;
printInt(a);        // Call lvalue reference : printInt(int& i)
printInt(5);        // Call rvalue reference : printInt(int&& i)
```

```c
class boVector {
    int size;
    double * arr_;
public:
    boVector(const boVector& rhs) {
        size = rhs.size;
        arr_ = new double[size];
        for(int i = 0; i < size; i++) { arr_[i] = rhs.arr_[i]; }
    }
    ~boVector() {delete arr_;}
};

void foo(boVector v);
void foo_by_ref(boVector& v);

boVector createBoVector();  // Creates a boVector

void main() {
    boVector reuseable = createBoVector();
    foo(resuable);
    // Copy constructor가 호출된다.

    foo_by_ref(createBoVector());
    // createBoVector()의 리턴은 r-value이다.
    // Move constructor가 호출된다.
    // r-value용 constructor가 필요하다.
}
```

```c
class boVector {
    int size;
    double * arr_;
public:
    boVector(const boVector& rhs) {
        size = rhs.size;
        arr_ = new double[size];
        for(int i = 0; i < size; i++) { arr_[i] = rhs.arr_[i]; }
    }
    boVector(const boVector&& rhs) {    // Move constructor
        size = rhs.size;
        arr_ = rhs.arr_;
        rhs.arr_ = nullptr;
    }
    ~boVector() {delete arr_;}
};
```

> 이렇게 하는 이유는 잘 생각해보면 알지만
>
> l-value 복사는 매번 메모리를 재 할당하며 자원의 소모가 있는 반면 r-value 복사는 메모리를 재 할당하지 않고 재활용하기에 자원의 소모가 덜 하다.

---