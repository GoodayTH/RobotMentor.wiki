cpp_cpp11_auto
===

### auto란?

* 자료형을 추론
* 다른 언어의 auto자료형은 실행 중 자료형이 결정
* 실제 자료형은 컴파일하는 동안 결정
* 반드시 auto 변수를 초기화해야한다.

```c
auto x;             // Error
auto x = "Chris";   // Ok
```

---

### auto로 포인터와 참조 받기

* auto를 사용하여 포인터와 참조를 받을 수 있다.
    * 포인터를 받을 때 auto 또는 auto* (포인터는 알아서 추론을 해준다.)
    * 참조를 받을 때 auto& (참조형은 반드시 참조형으로 받아야한다.)

```c
// Example

Cat* myCat = new Cat("coco", 2);
auto myCatPtr = myCat;      // 가능? -> Ok! 가능하다
```

#### 어떻게 포인터와 값 둘 다 auto로 받을까?

* 컴파일러가 어느 형인지 알아낼 수 있다.
* 가독성이 좋지 못함
`auto name = object.GetName(); // 포인터인가?`
* 포인터형을 받을 때는 auto* 를 써주도록 하자

```c
Cat myCat("CoCo", 2);
Cat& myCatRef = myCat;
auto anotherMyCatRef = myCatRef;        // 가능? -> 불가능... 참조는 참조로 받자
```

#### 아니 불편하게 왜 이렇게 만들었어? 그냥 다 받게 해주지??

* auto로 참조도 받을 수 있다면 받는게 참조인지 아닌지 컴파일러가 어떠헥 구분해??

```c
auto a = b; // 참조하란말이야 복사하란말이야?
```

* 그래서 당연히 &를 붙여야한다.

#### auto로 const받기

```c
const int b = 1;
auto& a = b;        // const를 유지한채 받는 것이 가능? -> 가능
```

> 이건 좋은 생각일까?

`auto& name = object.GetName();`

위는 const게 아니게??

역시 좋지 못하다.

```c
const auto& name = object.GetName();
```

위와 같이 정확하게 const를 명시해주자.

---

### auto를 함수 반환형으로?

* auto 키워드는 함수가 반환하는 걸 저장하는 데 때론 유용
* 함수 반환형이 변해도 auto는 그대로
* 허나 이런 일이 자주 발생할까??

```c
// auto로 리턴을 받기에 모두 가능
// double Add(double a, double b) {
float Add(float a, float b) {
    return a + b;
}

int main() {
    auto result = Add(10.0, 30.0);

    retern 0;
}
```

---

### auto는 무조건 좋나?

* auto 키워드가 타이핑을 좀 줄여주긴한다.
* 하지만 가독성이 떨어지는 것은 사실...
* auto보다는 실제 자료형을 선호하는것이 사실이긴하다.
* 단, 아래의 몇가지 상황을 제외하곤?

---

### auto를 쓰는 경우 1 : 반복자

* 반복자에는 auto키워드가 매우 유용

```c
// 흐미 줄이 왜이리 길어...
for(std::vector<int>::const_itherator it = v.begin(); it != v.end(); ++it)
{
    // do
}
```

```c
for(auto it = v.begin(); it != v.end(); ++it)
{
    // do
}
```

---

### auto를 쓰는 경우 2 : auto로 템플릿형 받기

```c
MyArray<int>* a = new MyArray<int>(10);

// 아는걸 또 적고 싶지는 않아
auto* a = new MyArray<int>(10);
```

---

### 일반적 auto 코딩 표준

* auto보다 실제 자료형을 권장
* auto보다는 auto* 로 포인터 명시
* const일 경우 const를 꼭 적어준다.