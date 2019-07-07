### 정의

> 관련 있는 객체의 생성을 가상화 할 수 있다.

---

### 예시로 설명

```c
int main() {
    BikeFactory factory = new GtBikeFactory();
    // BikeFactory factory = new SamBikeFactory();
    // 하고 싶은게 이런 것 factory를 두고 원하는 메모리를 선언해가며 오브젝트를 생성하고 싶다

    Body body = factory->createBody();
    Wheel wheel = factory->creatWheel();
}
```

```c
class BikeFactory {
public:
    virtual Body createBody();
    virtual Wheel createWheel();
};

class Body {
public:
    // interface로 구현
};

class Wheel {
public:
    // interface로 구현
};
```

```c
class SamFactory : public BikeFactory{
public:
    Body createBody() {
        return new SamBody();
    }
    Wheel createWheel() {
        return new SamWheel();
    }
};

class SamBody : public Body {
    // 구현
};

class SamWheel : public Wheel {
    // 구현
};
```

---

### 어떻게 쓰나?

```c
int main() {
    GuiFac fac = FactoryInstance.getGuiFac();
    // 어떤 OS에서도 코드수정없이 사용가능.

    Button button = fac->creatButton();
    TextArea area = fac->createTextArea();

    button.click();
    // 등등...
}
```

```c
class FactoryInstance {
public:
    GuiFac getGuiFac() {
        switch(OS.ver) {
        case 0:
            return new MacGuiFac();
        case 1:
            return new LinuxGuiFac();
        case 2:
            return new WindowsGuiFac();
        }
    }
};

class MacGuiFac : public GuiFac {
    // 구현
};

class LinuxGuiFac : public GuiFac {
    // 구현
};

class WindowsGuiFac : public GuiFac {
    // 구현
};
```

```c
class GuiFac {
public:
    virtual Button createButton();
    virtual TextArea createTextArea();
};
```

---

### 참고사이트

* [유투부1](https://www.youtube.com/watch?v=qXcxySA-Qes&list=PLGgiK7igwYTtmZo9jOLp6kIQ9W-YiznII&index=11&t=1s)
* [유투부2](https://www.youtube.com/watch?v=soV1C6j9kkg&list=PLGgiK7igwYTtmZo9jOLp6kIQ9W-YiznII&index=11)