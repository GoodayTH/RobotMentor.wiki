### 정의

> 사전적으로 Adapter란 기계,기구 등을 다목적으로 사용하기 위한 부가기구이다. 
> 
> 여기서 생각해아할게 기계,기구는 있고 부가적으로 사용을 위한 부가기구임을 기억하자

> 역시 코드로 설명해야 이해가 될 듯.
> 
> 핵심은 `알고리즘을 요구사항에 맞게 추가 기능을 추가할 수 있다.`

---

### 예시로 설명

> 요구사항 :
> 
> 두 수에 대한 다음 연산을 수행하는 객체를 만들어 주세요
> 1. 수의 두 배의 수를 반환 : twiceOf(Float):Float
> 2. 수의 반(1/2)의 수를 반환 : halfOf(Float):Float
> 
> 구현 객체 이름은 'Adapter'으로 해주세요
> 
> Math 클래스에서 두 배와 절반을 구하는 함수는 이미 구현되어있습니다.

```c
// Math에서 두 배와 절반을 구현하는 함수는 구현되어 있음.
// 단, double로 받고 double로 리턴 float으로 고치고 싶다면?
class Math {
public:
    double twoTime(double num) { return num * 2; }
    double half(double num) { return num/2; }
}
```

> 해결책

```c
class I_Adapter {
public:
    // 원하는 기능
    virtual float twiceOf(float f);
    virtual float halfOf(float f);
}

class Adapter_impliment : public I_Adapter {
// (참고) 형변환은 JAVA로 구현 형변환은 알아서 고려할 것.
public:
    Math math;
    float twiceOf(float f) {
        return math.twoTime(f.doubleValue()).floatValue();
    }

    float halfOf(float f) {
        return math.half(f.doubleValue()).floatValue();
    }
}
```

```c
void main() {
    I_Adapter adapter = new Adapter_impliment();

    adapter.twiceOf(100);
    adapter.haleOf(100);
}
```

> `장점은 느껴지겠지만 함수에 추가 기능을 부가 할 수 있음.`

---

### 참고사이트

* [유투브](https://www.youtube.com/watch?v=gJDZ7pcvlAU)<br>