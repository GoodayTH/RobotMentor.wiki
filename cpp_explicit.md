explicit
===

## explicit

정의 : 명시적호출만 허용 <br>
- 좀 더 자세히 설명하자면... C++ 컴파일러는 함수의 인자로 들어오는 값을 알아서 타입에 맞게 바꿀 수 있다. 예제로 보자.

```c
class Foo {
public:
  int m_foo;
  Foo( int foo ) : m_foo(foo) {}
};

void printM_foo( Foo foo ) {
  cout << foo.m_foo << endl;
}

int main() {
  int num = 43;
  printM_foo(num);
}
// 안될꺼 같지만 잘 된다. 컴파일러 자체에서 변수를 바꿔주기 때문이다.
```

혹시나 모를 버그방지를 위해서 explicit을 통해서 막아보자.

```c
class Foo {
public:
  int m_foo;
  explicit Foo( int foo ) : m_foo(foo) {}
};
// 생성자 선언을 할 시 명시적 선언이 필요.

void printM_foo( Foo foo ) {
  cout << foo.m_foo << endl;
}

int main() {
  int num = 43;
  printM_foo(num);
}
```