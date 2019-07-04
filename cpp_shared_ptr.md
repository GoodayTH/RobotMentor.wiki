cpp_shared_ptr
===

### 자동 메모리 관리

> 자동 메모리 관리에는 두 가지 방법이 있다.
>
> 1. 가비지 컬렉션(Java, C#)
> 2. 참조 카운팅(Switf, Objective-C)

---

### 가비지 컬렉션

* 보통 트레이싱 가비지 컬렉션(Tracing Garbage Collection)을 의미
* 메모리 누수를 막으려는 시도
* 주기적으로 컬렉션 실행
* 충분한 여유 메모리가 없을 때 컬렉션이 실행됨
* 개체를 변수로 갖고 있는지 확인
* 매 주기마다 GC는 루트(root)를 확인함
    * 전역 변수
    * 스택
    * 레지스터
* 힙에 있는 개체에 루트를 통해 접근할 수 있는지 판단
* 접근할 수 없다면, 가비지로 간주해서 해제

---

### 가비지 컬렉션의 문제점?

* 사용되지 않는 메모리를 즉시 정리하지 않는다.
* GC가 메모리를 해제해야 하는지 판단하는 동안 어플리케이션이 멈추거나 버벅일 수 있다.

---

### 참조 카운팅

* 가비지 컬렉션 처럼, 개체에 대한 참조가 없을 때 개체가 해제된다.
* 언제든 참조 횟수를 활용해서 특정 개체가 몇 번이나 참조되고 있는지 판단 가능

* shared_ptr

---

### 강한 참조

* 강한 참조란 개체 A가 개체 B를 참조할 때, 개체 B는 절대 소멸되지 않는다.
* 강한 참조의 수를 저장하기 위해 강한 참조 카운트를 사용
* 일반적으로 새 인스턴스, 즉 개체에 대한 참조를 만들 때 가한 참조 횟수가 늘어남
* 강한 참조 횟수가 0이 될 때 해당 개체는 소멸

---

### 참조 카운팅의 문제점

* 참조 횟수는 너무 자주 바뀜
    * 멀티 쓰레드 환경에서 안전하려면 lock, atomic연산이 필요
* 순환 참조
    * A가 B를 참조 후 B가 A를 다시 참조하는 경우

---

### 가비지 컬렉션 vs 참조 카운팅

#### 가비지 컬렉션

* 사용하기 쉬움
* 실시간 또는 고성능 프로그램에 적합하지 않음

#### 참조 카운팅

* 사용하기 쉬움
* 실시간 또는 고성능 프로그램에 적합
* 멀티 스레딩 환경에서 순수 포인터보다 훨씬 느림

---

### shared_ptr

```c
#include <memory>
#include "Vector.h"

int main() {
    std::stared_ptr<Vector> vector = std::make_shared<Vector>(10.f, 30.f);
    // ...
}
```

* shared_ptr은 두 개의 포인터를 소유
    * 원시 포인터를 가리키는 포인터
    * 제어 블록을 가리키는 포인터
* 참조 카운팅 기반
* 원시 포인터는 어떠한 shared_ptr에게도 참조되지 않을 때 소멸된다.

---

### 포인터 공유하기

```c
std::shared_ptr<Vector> vector = std::make_shared<Vector>(10.f, 30.f);
std::shared_ptr<Vector> copiedVector = vector;
```

---

### 포인터 공유 끊기

```c
std::shared_ptr<Vector> vector = std::make_shared<Vector>(10.f, 30.f);
std::shared_ptr<Vector> copiedVector = vector;
vector.reset(); // nullptr
// strong ref가 1개 줄어든다.
```

---

### 참조 횟수 구해오기(use_count())

```c
#include <memory>
#include "Vector.h"

int main() {
    std::shared_ptr<Vector> vector = std::make_shared<Vector>(10.f, 30.f);
    std::cout << "vector : " << vector.use_count() << std::endl;

    std::shared_ptr<Vector> copiedVector = vector;
    std::cout << "vector : " << vector.use_count() << std::endl;
    std::cout << "copiedVector : " << copitedVector.use_count() << std::endl;

    return 0;
}
```

---

### 순환 참조 예시

```c
class Person
{
public:
    void SetPet(const std::shared_ptr<Pet>& pet);
    // ...

private:
    std::shared_ptr<Pet> mPet;
};
```

```c
class Pet
{
public:
    void SetOwner(const std::shared_ptr<Person>& owner);
    // ...

private:
    std::shared_ptr<Person> mOwner;
};
```

```c
// main
std::shared_ptr<Person> owner = std::make_shared<Person>("Pope");
std::shared_prt<Pet> pet = std::make_shared<Pet>("Coco");

owner->SetPet(pet);
pet->SetOwner(owner);
```

> 순환 참조가 되어 죽지 않는 좀비가 된다.

---

### 순환참조 해결?

> std::weak_ptr

---

### Sample

```c

```