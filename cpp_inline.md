### 함수를 호출할때 아래와 같은 메모리 접근이 발생한다.

1. 변수들을 스택에 푸쉬
2. 함수 주소로 점프
3. 함수를 실행
4. 호출자 함수로 다시 점프
5. 1번 단계에 넣어뒀던 변수들을 팝

* 위 단계가 많기에 성능저하에 영향을 준다.
* CPU 캐시에 최적이 아닐 수 있다.
* 모던 CPU 아키텍처에서는 더 느리다.

* 따라서 모든 것을 함수로 만드는 것은 위험한 생각일 수 있다.

---

### 그럼 함수로 만들면 안되나? 무조건 나쁜가?

> 물론, 가독성을 위해서 함수로 만드는 것이 좋은 케이스가 있다.

```c
Vector result = v1.Add(v2);

// Add
Vector result;
result.mX = v1.mX + v2.mX;
result.mY = v1.mY + v2.mY;
```

> 이런 상황을 대비해서 inline함수가 나왔다.

---

### 예제로 보자

```c
// Animal.h
class Animal {
public:
    Animal(int age);
    inline int GetAge() const;
};

int Animal::GetAge() const
{
    return mAge;
}
```

> 위와 같은 방법으로 사용하면되고,,,<br>
> 컴파일러는 함수를 호출하는 것이 아니라 코드를 복사/붙여넣기 해준다.<br>
> 마치 MACRO(#define)와 같은 역할<br>
> 단, 매크로는 콜스택에 함수 이름이 보이지 않고, 브레이크포인트도 안잡힌다.<br>

---

### inline의 주의점

* inline은 컴파일러에게 코드를 복사/붙여넣기 해달라 조언을 할 뿐 강요하는 것이 아니기에 컴파일러가 inline을 적용하지 않을 수 있다.

> 추가로 `__forceinline`을 하면 강제로 할 수 있을 것 같지만 안됨...

* 인라인 함수 구현이 헤더 파일에 위치해야한다.
* 간단한 함수에 적합(getter, seeter)
* 실행파일의 크기가 증가하기가 쉬움. 남용하지 말 것, 실행파일이 작을 수록 CPU 캐시하고 잘 동작

---

### Example

```c
// getter, setter
inline int GetX() const;
inline void SetX(int x);

inline int GetY() const;
inline void SetY(int y);

// 간단한 수학함수
inline void Scale(const Vector& v);

// 연산자
inline operator==(const Vector& rhs);
```