> 우선 암시적 형변환은 아래와 같은 케이스가 있다.

```c
char c = 'A';

int i = c;
char* pc = 0;

void f(int i);
f(c);

dog* pd = new yellowdog();
```

> 모두 일반적인 케이스라 설명은 생략한다.
> 
> 여기서 부터 주의해야할 경우를 설명

### 1. 함수의 호출시 일어나는 형변환

```c
class dog {
public:
    dog(string name) {m_name = name;}
    // 여기서 dog(1) 이런식으로해도 자동으로 형 변환이 일어남.
}
```

> 해결책

```c
class dog {
public:
    explicit dog(string name) {m_name = name;}
}
```

### 2. 해당 클래스의 리턴형을 지정해주면 get함수를 쓰지 않아도 된다.

```c
class dog {
public:
    operator string () const {return m_name;}
}

void main() {
    string dogname = "Bob";
    dog dog1 = dogname;
    printf("My name is %s \n", dog1);
    // 이런식으로 사용이 가능
}
```

> 좀 더 효율적 예시를 보자.

```c
class Rational {
public:
    Rational(int numerator = 0, int numerator = 1) : num(numerator), den(dennominator) {}
    int num;
    int den;

    // 이거 안되는듯 C++11 표준인듯
    const Rational operator * (const Rational& lhs, const Rational& rhs) {
        return Rational(lhs.num*rhs.num, lhs.den*rhs.den);
    }
}

int main() {
    Rational r1 = 23;
    // numerator = 23으로 초기화 됨 numerator = 1
}
```