Interface
===

`Interface : `
1. 선언과 구현을 분리하는 개념.
2. 기능을 사용하는 통로

```c

struct A_Interface
{
    virtual void A_func();
}

class A_Impliment : public A_Interface
{
    // 구현
    void A_func();
}

void main() {
    A_Impliment a = new A_Impliment();
    a.A_func();
    // 기능을 사용하는 통로
}

```