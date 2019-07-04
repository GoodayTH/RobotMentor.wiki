cpp_unique_pointer
===

### 기준포인터의 문제점

* 더 이상 포인터가 필요하지 않을 때 메모리를 해제해야한다.

> 가비지 컬렉터 보다 빠르고 직접 메모리 해제를 하고 싶지 않다 -> 스마트 포인터

---

### unique_ptr이란?

```c
#include <memory>
#include "Vector.h"

int main() {
    std::unique_ptr<Vector> myVector(new Vector(10.f, 30.f));
    // 포인터 부호(*)가 없음

    myVector->Print();
    // 포인터 처럼 사용

    // delete가 없음

    return 0;
}
```

* 포인터(기존에 쓰던)를 단독으로 소유한다.
* 원시 포인터는 누구하고도 공유되지 않는다.
* 복사나 대입이 불가능!
* unique_ptr이 범위를 벗어난다면 원시 포인터는 지워(delete)진다.

```c
std::unique_ptr<Vector> myVector(new Vector(10.f, 30.f));

std::unique_ptr<Vector> copiedVector1 = myVector;       // Error
std::unique_ptr<Vector> copiedVector2(myVector);        // Error
```

---

### 어디에 쓰나??

#### 클래스에서 생성자/소멸자

```c
class Player
{
private:
    Vector* mLocation;
};

Player::Player(std::string name) :
    mLocation(new Vector())
{
}

Player::~Player(){
    // 매번 적어줘야함.
    delete mLocation;
}
```

```c
class Player
{
private:
    std::unique<Vector> mLocation;
};

Player::Player(std::string name) :
    mLocation(new Vector())
{
}

// delete생략 가능!
```

---

#### (엄청 큰) 지역 변수 사용

```c
int main() {
    Vector* vector = new Vector(10.f, 30.f);

    delete vector;

    return 0;
}
```

```c
int main() {
    std::unique_ptr<Vector> myVector(new Vector(10.f, 30.f));

    return 0;
}
```

---

#### STL 벡터에 포인터 저장

```c
#include <vector>

int main() {
    std::vector<Player*> players;

    players.push_back(new Player("Lulu"));
    players.push_back(new Player("Coco"));

    for(int i = 0; i < players.size(); ++i)
    {
        delete players[i];
    }

    players.clear();
}
```

```c
#include <vector>

int main() {
    std::vector<std::unique_ptr<Player>> playerList;

    playerList.push_back(std::unique_ptr<Player>(new Player("Lulu")));
    playerList.push_back(std::unique_ptr<Player>(new Player("Coco")));

    playerList.clear();
}
```

---

### reset()

> 선언한 포인터를 reset하고 싶다

```c
int main() {
    std::unique_ptr<Vector> vector = std::make_unique<Vector>(10.f, 30.f);

    vector.reset(new Vector(20.f, 40.f));
    vector.reset(); // nullptr
}
```

> nullptr이 가독성이 높기에 `vector = nullptr`쓸 것.

---

### get() : 원시포인터 전달

```c
void Vector::Add(const Vector* other)
{
    //
}

// main
std::unique_ptr<Vector> vector = std::make_unique<Vector>(10.f, 30.f);
std::unique_ptr<Vector> anotherVector = std::make_unique<Vector>(20.f, 40.f);

vector->Add(anotherVector.get());
```

---

### release() : 원시포이터 전달 후 스마트포인터 삭제

```c
// main
std::unique_ptr<Vector> vector = std::make_unique<Vector>(10.f, 30.f);
Vector* vectorPtr = vector.release();
```

> 사실 쓸 일이 그리 없음!

---

### 포인터 소유권 옮기기

```c
#include <memory>
#include "Vector.h"

int main() {
    std::unique_ptr<Vector> vector = std::make_unique<Vecor>(10.f, 30.f);
    std::unique_ptr<Vector> anotherVector(std::move(vector));
}
```

* 개체 A의 모든 멤버를 포기하고 그 소유권을 B에게 주는 방법
* 메모리 할당과 해제가 일어나지는 않는다.
* 간단하게, A에 있는 모든 포인터를 B에 대입하고 A에는 nullptr을 넣는다고 생각
* r-value와 move생성자를 배우면 어떻게 동작하는지 이해할 수 있다.

---

* 이제 모두 unique_ptr을 사용
* 직접 메모리 관리하는 것 만큼 빠르다.
* RAII원칙에 잘 들어맞음
    * 자원 할당은 개채의 수명과 연관
    * 생성자에서 new, 소멸자에서 delete
* 실수하기 어려움
* 모든곳에 쓰자!

---

### Sample

```c
// 기본 자료형까지도 유니크 포인터로 쓸 수 있다.
unique_ptr<int> num1 = make_unique<int>(10);
uniquq_ptr<char> char1 = make_unique<char>('d');

cout << *num1 << endl;
cout << *char1 << endl;

// 개체로 unique ptr
unique_ptr<MyVector> myVector = make_unique<MyVector>(3, 5);

cout << "X : " << myVector->GetX() << ", Y :" << myVector->GetY() << endl;

// 소유권 이전
unique_ptr<char> char2(move(char1));
//cout << "char1 :" << *char1 << endl;        // Error
cout << "char2 :" << *char2 << endl;
```