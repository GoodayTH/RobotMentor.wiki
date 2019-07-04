cpp_weak_ptr
===

> 순환참조의 문제를 해결해보자.

---

### 약한(weak) 참조

* 약한 참조는 원시 포인터 해제에 영향을 미치지 않는다.
* 약한 참조 카운트는 약한 참조의 수를 저장하는 데 사용된다
* 약한 참조로 참조되는 개체는 강한 참조 카운트가 0이 될 때 소멸된다.
* 순환 참조 문제를 해결!

---

### Example

```c
#include <memory>
#include "Person.h"

int main() {
    std::shared_ptr<Person> owner = std::make_shared<Person>("Pope");
    std::weak_ptr<Person> weakOwner = owner;

    // strong ref 1, weak ref 1이 된다.

    return 0;
}
```

---

### 약한 포인터 사용하기

```c
#include <memory>
#include "Person.h"

int main() {
    std::shared_ptr<Person> owner = std::make_shared<Person>("Pope");
    std::weak_ptr<Person> weakOwner = owner;

    std::shared_ptr<Person> lockedOwner = weakOwer.lock();
    // 사용시에는 shared_ptr로 사용해야하고 lock함수를 써서 share_ptr로 전달

    return 0;
}
```

> 이렇게 쓰는 이유는 멀티 스레딩 환경에서 weak_ptr로 쓰는 중에 다른 스레드에서 해당 포인터를 지워버릴까봐 안전장치를 두는 것

---

### 공유 포인터가 존재하는지 확인 1

```c
#include <memory>
#include "Person.h"

int main() {
    std::shared_ptr<Person> owner = std::make_shared<Person>("Pope");
    std::weak_ptr<Person> weakOwner = owner;

    auto ptr = weakOwner.lock();

    if(ptr == nullptr)
    {
        // 이미 지워졌으면 여기로 들오겠지?
    }
}
```

---

### 공유 포인터가 존재하는지 확인 2

```c
#include <memory>
#include "Person.h"

int main() {
    std::shared_ptr<Person> owner = std::make_shared<Person>("Pope");
    std::weak_ptr<Person> weakOwner = owner;

    if(weakOwner.expired())     // false
```

```c
#include <memory>
#include "Person.h"

int main() {
    std::shared_ptr<Person> owner = std::make_shared<Person>("Pope");
    std::weak_ptr<Person> weakOwner = owner;

    owner = nullptr;

    if(weakOwner.expired())     // true
```

---

### 약한 포인터로 순호나 참조를 해결해보자

```c
// 둘 중 하나는 약한참조를 갖자
class Pet
{
public:
    void SetPet(const std::shared_ptr<Pet>& pet);
    // ...
private:
    std::shared_ptr<Pet> mPet;
}
```

```c
class Person
{
public:
    void SetOwner(const std::shared_ptr<Person>& owner);
    // ...
private:
    std::weak_ptr<Person> mOwner;
}
```
