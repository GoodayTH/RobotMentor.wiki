### 정의 

> 객체의 상태 정보를 저장 및 복원하는 패턴
> 
> 객체의 내부 상태정보만 가지는 클래스를 따로 생성하여 관리하는 구조, 저장할 상태정보가 많을 경우 문제가 될 수 있다. 
> 
> 대표적인 예로 바둑, 장기 등 기보 되살리기, 바둑 물리기 기능등을 꼽을 수 있다.

---

![이미지1](Memeto_Pattern_image1.jpg)<br>

```c
void main() {
    Caretaker mCaretaker;
    Originator* originator = new Originator();

    originator->setState(_T("state1"));
    mCaretaker.pushMemento(originator->createMemento());

    originator->setState(_T("state2"));
    mCaretaker.pushMemento(originator->createMemento());

    originator->setMemeto(mCaretaker.popMemento());
    originator->setMemeto(mCaretaker.popMemento());

    delete originator;
}
```

```c
//------------------------------------------------------------------
// Caretaker 클래스 (Memento 관리)
class Caretaker
{
public:
    void pushMemento(Memento* m) { mStack.push(m); }
    Memento* popMemento() { Memento* m = mStack.top(); mStack.pop(); return m; }
 
private:
    stack<Memento*> mStack;
};
```


```c
// Originator 클래스
class Originator
{
public:
    void setState(tstring _state) 
    { 
        state = _state;
        wcout << _T("Originator: Setting state to ") << state << endl;
    }
 
public:
    void setMemento(Memento *m) 
    {
        if (m) 
        {
            state = m->getState(); 
            delete m; 
            wcout << _T("Originator: State after restoring from Memento ") << state << endl; 
        } 
    }
 
    Memento* createMemento() 
    {
        wcout << _T("Originator: Create to Memento ") << state << endl;
        return new Memento(state); 
    }
 
private:
    tstring state;
};
```

```c
// Memento 클래스
class Memento
{
public:
    Memento(tstring _state) { state = _state; }
 
public:
    tstring getState() const { return state; }
 
private:
    tstring state;
};
```

---

### 참고사이트

* [참고사이트](http://copynull.tistory.com/139?category=139133)
* [유튜부](https://www.youtube.com/watch?v=LA4__iGMXKA&list=PLGgiK7igwYTtmZo9jOLp6kIQ9W-YiznII&index=25&t=0s)