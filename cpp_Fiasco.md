Fiasco
===

> 다음 코드의 문제점이 뭘까?

```c
// Dog, Cat을 다른데 구현하고 ...

using namespace std;

Dog d("Gunner");

int main() {
    d.bark();

    return 0;
}
```

```c
// Dog.cpp

Cat c("Smokey");

Dog::Dog(char name) {
    std::cout << "Constructing Dog " << name << std::endl;
    _name = name;
    c.meow();
}
```

> 문제가 뭘까?
> 
> Dog의 생성 시점보다 Cat의 생성시점이 느릴 경우 프로그램이 죽게 된다.

---

> 해결방법? :
> 
> Singleton Patern 이용

```c
class Dog;
class Cat;

class Singleton {
    static Dog* pd;
    static Cat* pc;

public:
    ~Singleton();
    static Dog* getDog();
    static Cat* getCat();
};

int main() {
    Singleton s;
    s.getCat->meow();
}
```

---

* [유투브](https://www.youtube.com/watch?v=hE77OSTE2J0&index=12&list=PLE28375D4AC946CC3&t=0s)<br>