### static

* 범위의 제한을 받는 전역 변수(핵심은 전역변수로서 지워지지 않는 다는점~)
* 범위?
    * 파일 속
    * 네임스페이스 속
    * 클래스 속
    * 함수 속

---

### extern은 뭔데?

* 다른 파일의 전역변수에 접근을 가능하게 해준다.
* extern으로 되어 있다면? 컴파일러는 이렇게 생각한다. 내가 갖은 gloval value는 아니지만 어딘가 선언이 되어 있다. 찾아보자.

```c
// ExternTest.h
extern int globalValue; // 어디엔가 선언이 되어 있다고 알린다.

void IncreaseValue();

// ExternTest.cpp
int globalValue = 2;

void IncreaseValue() {
    globalValue++;
}
```

---

### static은 extern을 막는데 사용되기도 한다.

```c
// ExternTest.h
extern int globalValue;

void IncreaseValue();

// ExternTest.cpp
static int globalValue = 2;     // 외부에서 호출시 링크에러가 발생, static은 범위를 제한한 전역 변수이기 때문이다.

void IncreaseValue() {
    globalValue++;
}
```

---

### static의 사용 1 - 함수 속 Static

```c
void Accumulate(int number)
{
    static int result = 0;
    result += number;           // 함수에 들어올때마다 누적된다.

    std::cout << "result = " << result << std::endl;
}

// main
result = 1; // 접근 자체가 불가능
```

---

### static의 사용 2 - 정적 멤버 변수

```c
class Cat {
public:
    Cat();
private:
    static int mCount;
};

// Cat.cpp
int Cat::mCount = 0;    // 접근 가능
```

* 함수안에서 정적변수를 넣지말 것

    > 클래스 안에서 넣자.

* 전역변수 대신 정적 멤버변수를 쓰자.
* C스타일의 정적변수를 쓸 이유가 없음.

---

### 질문

> 아래코드의 메모리에 존재하는 mCount변수가 몇개 일까?<br>
> mCount의 값은??<br>
> new로 메모리 할당함을 기억해보자<br>

```c
class Cat {
public:
    Cat(int age, const string& name);
private:
    static int mCount;
};

// Cat.cpp
int Cat::mCount = 0;
Cat::Cat(int age, const string& name) {
    ++mCount;
}


// Main
Cat* myCat = new Cat(2, "Coco1");
Cat* yoursCat = new Cat(5, "Coco2");
Cat* hisCat = new Cat(7, "Coco3");
Cat* herCat = new Cat(9, "Coco4");
```

> 답은 4개 메모리는 1개<br>
> 메모리를 할당해서 선언하더라도 결국은 static임을 기억하자~<br>

---

### static의 사용 3 - 정적 멤버 함수

* 논리적 범위에 제한 된 전역 함수
* 해당 클래스의 정적 멤버에만 접근 가능
* 개체가 없이도 정적함수를 호출 할 수 있다.(이걸위해서 쓴다.)

`Math::Square(10);`

```c
class Math {
public:
    static int Square(int number);
};

// Math.cpp
int Math::Square(int number) {
    return number * number;
}
```

---

### 이런경우는 어떻게 되나??

```c
class Cat {
public:
    Cat(const std::string& name);
    static const char* GetName();       // 정적 멤버 함수 등록
private:
    char* mName;
    static int mCount;
};

// Cat.cpp
const char* Cat::GetName() {
    return mName;                       // ?? mName은 static이 아닌데? 리턴이 가능한가 ??
}
```

> 우선 컴파일 에러가 발생!<br>
> 컴파일러에 따라서 오류메시지가 다를 수 있으니 주의할 것!<br>

---

### Example

```c
// Math.h
class Math {
    // ...
    static int Ceil(float value);
    static int Floor(float value);
    static float Power(float value);
    static int Round(float value);
}
```

---

## static 사용

> ### static 변수:<br>
> * **같은 클래스 형으로 선언된 여러 객체들이 동일한 하나의 자료를 공유하게 해준다.**
> * 사용은 클래스 정의 시 멤버를 static이란 키워드로 정의한다.
> * 클래스 내에 선언된 정정멤버는 **정적멤버가 선언된 클래스로 사용 영역이 제한된 전역변수라 생각하자.**
> * 클래스 내에서 정적멤버를 선언할 때 정적 멤버 자체가 정의되는 것은 아니기 때문에 클래스 밖에서 정적 멤버를 정의하는 선은은 필요하다.
> * 모든 정적멤버 변수는 특별히 초기값을 명시하지 않는 한 0으로 초기화 된다.

```c
class Person {
  char name[20];
  int age;
  int count; // Person 객체가 몇개가 생성되는지 count하고 싶음

  Person() {
    count++;  // 목적은 요것.
```

해결방법은...

```c
class Person {
  char name[20];
  int age;
  static int count; // Person 객체가 몇개가 생성되는지 count하고 싶음

  Person() {
    count++;  // 목적은 요것.
```

static 함수:<br>

[참고사이트](http://wgkang80.tistory.com/105)<br>
[참고사이트](http://www.parkjonghyuk.net/lecture/program2/chap06.pdf)
