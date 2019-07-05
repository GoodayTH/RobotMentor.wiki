Virtual destructor 활용
===

`Virtual` : 자녀클래스에서 재 정의 되었음을 알린다. 호출시 자녀클래스 함수도 재 호출이 되는 효과!

```c
class Dog {
public:
    ~Dog() { cout << "Dog destroyed" << endl; }
};

class Yellowdog : public Dog {
public:
    ~Yellowdog() { cout << "Yellow dog destroyed." << endl; }
};

class DogFactory {
public:
    static Dog* createYellowDog() { return (new Yellowdog()); }
    // do others...
};

int main() {
    Dog* pd = DogFactory::createYellowDog();

    delete pd;
    // only Dog destructor Called!
    // 우리는 YellowDog destructor도 호출을 원한다.

    return 0;
}
```

해결책1 -> virtual destructor

```c

class Dog {
public:
    virtual ~Dog() { cout << "Dog destroyed" << endl; }
};

class Yellowdog : public Dog {
public:
    ~Yellowdog() { cout << "Yellow dog destroyed." << endl; }
};

class DogFactory {
public:
    static Dog* createYellowDog() { return (new Yellowdog()); }
    // do others...
};

int main() {
    Dog* pd = DogFactory::createYellowDog();

    delete pd;
    // YellowDog and Dog destructor Called!

    return 0;
}

```

해결책2 -> shared_ptr

(참고) unique_ptr은 오직 Dog만 선언이 가능하기에 사용안함.

```c

class Dog {
public:
    ~Dog() { cout << "Dog destroyed" << endl; }
};

class Yellowdog : public Dog {
public:
    ~Yellowdog() { cout << "Yellow dog destroyed." << endl; }
};

class DogFactory {
public:
    static shared_ptr<Dog> createYellowDog() { return shared_ptr<Yellowdog>(new Yellowdog()); }
    // do others...
};

int main() {
    shared_ptr<Dog> pd = DogFactory::createYellowDog();

    // delete pd;
    // Shared_ptr(스마트포인터)은 자동으로 소멸자 호출

    return 0;
}

```

/* All classes in STL have no virtual destructor, so be carefule inheriting from them. */

[참고사이트](http://hyacinth.byus.net/moniwiki/wiki.php/C%2B%2B/%EC%86%8C%EB%A9%B8%EC%9E%90%EC%97%90%20virtual%EC%9D%84%20%EC%93%B0%EB%8A%94%20%EC%9D%B4%EC%9C%A0)<br>
[유투브](https://www.youtube.com/watch?v=ZiNGWHg5Z-o&t=0s&index=7&list=PLE28375D4AC946CC3)<br>