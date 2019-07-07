### 정의

> `객체의 구조와 기능을 분리시키는 패턴`
> 
> 구조는 변하지 않으며 기능만 따로 추가되거나 확장되어야 할 경우 사용
> 
> 컴포지트 패턴과 연동되어 많이 사용된다.

---

### 다이어그램

![image](Visitor_Pattern_image.jpg)<br>

> 하고싶은게 Car라는 오브젝트에서 Wheel, Engine, Body를 관리하고
> 
> Visotor를 Car가 accept할 시 Visitor에서 관리하는 알고리즘대로 Car의 오브젝트 데이터를 이용하여 처리하고 싶다.

---

### 예시로 설명

> 자동차를 만드려고 한다.
> 
> 각각의 자동차 파트(Wheel, Body, Engine) 이 존재하고 컴포지트 패턴을 활용한 Car클래스를 구현,
> 
> Car 클래스에서는 각각의 파트 Element를 추가하여 accept 메서드를 호출하여 visitor 패턴을 호출하는 예제
> 
> `하고 싶은게 데이터 관리는 Car에서 Car의 함수(알고리즘) 관리는 Visitor에서 하고싶은 것.`

```c
int _tmain(int argc, _TCHAR* argv[])
{
    // 부품 생성
    Wheel mWheel[4] = { "front left", "front right", "back left", "back right" };
    Engine mEngine;
    Body mBody;
    Car mCar;
 
    // 파트 추가
    mCar.append(&mWheel[0]);
    mCar.append(&mWheel[1]);
    mCar.append(&mWheel[2]);
    mCar.append(&mWheel[3]);
    mCar.append(&mEngine);
    mCar.append(&mBody);
 
    // visitor 생성
    CarPrintVisitor mCarPrintVisitor;
    CarStartVisitor mCarStartVisitor;
 
    // visitor accept 처리
    mCar.accept(&mCarPrintVisitor);
    mCar.accept(&mCarStartVisitor);
 
    return 0;
}
```

```c
class Visitor;
class Element
{
public:
    virtual void accept(Visitor* v) = 0;
};
```

```c
class Wheel : public Element
{
public:
    Wheel(const TCHAR* name) : mName(name) {}
 
public:
    void accept(Visitor* v) override;
    const TCHAR* getName() const { return mName.c_str(); }
 
private:
    tstring mName;
};
```

```c
class Engine : public Element
{
public:
    void accept(Visitor* v) override;
};
```

```c
class Car : public Element 
{
public:
    void append(Element* e) { mList.push_back(e); }
    void accept(Visitor* v) override;
 
private:
    list<Element*> mList;
};
```

```c
// Visitor 인터페이스
class Visitor
{
public:
    virtual void visit(Wheel* e) = 0;
    virtual void visit(Engine* e) = 0;
    virtual void visit(Body* e) = 0;
    virtual void visit(Car* e) = 0;
};
 
//------------------------------------------------------------------
// CarPrintVisitor 상속 클래스
class CarPrintVisitor : public Visitor
{
public:
    void visit(Wheel* e) override { cout << "Visiting " << e->getName() << " Wheel" << endl; }
    void visit(Engine* e) override { cout << "Visiting engine" << endl; }
    void visit(Body* e) override { cout << "Visiting body" << endl; }
    void visit(Car* e) override { cout << "Visiting car" << endl; }
};
 
//------------------------------------------------------------------
// CarStartVisitor 상속 클래스
class CarStartVisitor : public Visitor
{
public:
    void visit(Wheel* e) override { cout << "Kicking my " << e->getName() << " Wheel" << endl; }
    void visit(Engine* e) override { cout << "Starting my engine" << endl; }
    void visit(Body* e) override { cout << "Moving my body" << endl; }
    void visit(Car* e) override { cout << "Starting my car" << endl; }
};
```


```c
// 전방 선언에 따른 하단 구현
void Wheel::accept(Visitor* v) { v->visit(this); }
void Engine::accept(Visitor* v) { v->visit(this); }
void Body::accept(Visitor* v) { v->visit(this); }

// 여기서 Car에서 accept를 할 시 Car가 관리하는 모든 오브젝트에 접근
void Car::accept(Visitor* v) { for (auto i = mList.begin(); i != mList.end(); ++i) (*i)->accept(v); v->visit(this); }
```

---

### 참고사이트

* [참고사이트](http://copynull.tistory.com/146)<br>
* [유투부](https://www.youtube.com/watch?v=YzFzLpwxSM4&list=PLGgiK7igwYTtmZo9jOLp6kIQ9W-YiznII&t=0s&index=16)<br>