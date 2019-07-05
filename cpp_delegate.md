Delegate
===

기능의 구현을 위임하다.

콜백함수정도라 생각하면 되겠다. 말로 설명은 역시 힘드니 아래 코드를 확인하자.

```c

#include <iostream>

using namespace std;

class Animal;

// Delegate 구현
class AnimalDelegate {
public :
    virtual void onSound(Animal* pSender) = 0;
    virtual void onWalk(Animal* pSender) = 0;
};

class Animal {
private :
    AnimalDelegate* delegate;

public :
    Animal() {
        this->delegate = NULL;
    }

    void setDelegate(AnimalDelegate* delegate) {
        this->delegate = delegate;
    }

    void sound() {
        if(this->delegate) {
            this->delegate->onSound(this);
        }
    }

    void walk() {
        if(this->delegate) {
            this->delegate->onWalk(this);
        }
    }
}

// 개 delegate 구현
class Dog : public Animal, public AnimalDelegate {
public:
    Dog() {
        this->setDelegate(this);
    }

    void onSound(Animal* pSender) {
        cout << "Dog 멍멍" << endl;
    }

    void onWalk(Animal* pSender) {
        cout << "Dog 가 걷는다 " endl;
    }
};

void main() {
    Dog dog;

    dog.sound();
    dog.walk();
}

```

[참고사이트(30)](http://ospace.tistory.com/224)<br>
[참고사이트(99)](http://plming.tistory.com/79)<br>