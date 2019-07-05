DeepShallowCopy
===

얕은 복사(Shallow Copy) :

객체가 가진 멤버들의 값을 새로운 객체로 복사한다.

만약 객체가 참조타입의 멤버를 가지고 있다면 참조값만 복사가 된다.

코드로 예시를 보자.

```c

#include <iostream>
using namespace std;

class Person {
public:
    int age;
    char* name;

    Person(int _age, char* _name) {
        age = _age;
        name = new char[strlen(_name)+1];
        strcpy(name, _name);
    }

    // 얕은 복사 예시
    Person(const Person& s)
    {
        age = s.age;
        name = s.name;
    }

    // ...
};

void main() {
    Person A(32, "Hyeven");
    Person B = A; // 복사

    A.age = 28;
    strcpy(A.name, "wonjayk");

    A.printPerson();
    B.printPerson();
    // A를 바꿨지만 B의 name도 변경이 된다.
}

```

왜 B의 name도 변경이 되는지는 아래의 그림을 보자

![DeppShallow1](DeppShallow1.png)<br>

---

깊은 복사(Deep Copy) :

얕은 복사와는 달리 객체가 가진 모든 멤버(값과 참조형식 모두)를 복사하는 것을 말한다.

객체가 참조 타입의 멤버를 포함할 경우 참조값의 복사가 아닌 참조된 객체 자체가 복사되는 것을 깊은 복사라 한다.

```c

#include <iostream>
using namespace std;

class Person {
public:
    int age;
    char* name;

    Person(int _age, char* _name) {
        age = _age;
        name = new char[strlen(_name)+1];
        strcpy(name, _name);
    }

    // 얕은 복사 예시
    Person(const Person& s)
    {
        age = s.age;
        name = new char [strlen(s.name)+1];
        strcpy(name, s.name);
    }

    // ...
};

void main() {
    Person A(32, "Hyeven");
    Person B = A; // 복사

    A.age = 28;
    strcpy(A.name, "wonjayk");

    A.printPerson();
    B.printPerson();
    // B의 name은 변경이 되지 않는다.
}

```

![DeppShallow2](DeppShallow2.png)<br>

---

[참고사이트](http://wonjayk.tistory.com/256)<br>
[유투부](https://www.youtube.com/watch?v=GA3Oibn4zsg&list=PLGgiK7igwYTtmZo9jOLp6kIQ9W-YiznII&index=7)<br>