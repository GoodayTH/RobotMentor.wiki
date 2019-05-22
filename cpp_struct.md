* C++ 구조체를 클래스처럼 사용가능 하나, 그렇게 쓰지말자
* 어떻게 쓸까 그럼? -> 순수데이터만 넣어서 사용 왜? -> memcpy를 이용해서 간단하게 복사하여 쓸 수 있게 만들어줘!
* 복사생성자 예시

```cpp
class Vector {
public:
    Vector(const Vector& other);
private:
    int mX;
    int mY;
};
```

```cpp
Vector::Vector(const Vector& other) : 
    mX(other.mX), mY(other.mY) {}
    
// main
Vector A;
Vector B(A);
```