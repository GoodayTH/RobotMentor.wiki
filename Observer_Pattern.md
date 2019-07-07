### 정의

> 한 객체의 상태가 바뀌면 그 객체에 의존하는 다른 객체들 모두에게 연락이 가고 자동으로 내용이 갱신되는 패턴
>
> 일방적 통지(Broadcast) 방식의 패턴

---

![이미지](Observer_Pattern_image.jpg)<br>

```c
int main() {
    방송사_인터페이트* pSubject = new 코리아방송;

    옵저버_인터페이스* pObserver1 = new 시청자("홍길동");
    옵저버_인터페이스* pObserver2 = new 시청자("태평양");
    옵저버_인터페이스* pObserver3 = new 시청자("비둘기");

    pSubject->방송시청등록(pObserver1);
    pSubject->방송시청등록(pObserver2);
    pSubject->방송시청등록(pObserver3);

    pSubject->뉴스("날씨를 말씀드리겠습니다.");

    pSubject->방송시청해제(pObserver1);
    pSubject->방송시청해제(pObserver2);

    delete pSubject;
    delete pObserver1;
    delete pObserver2;
    delete pObserver3;
    
    return 0;
}
```

```c
class 옵저버_인터페이스 {
public:
    virtual void 방송시청(const TCHAR* new) = 0;
    virtual const TCHAR* 이름() const = 0;
};

class 시청자 : public 옵저버_인터페이트 {
public:
    시청자(const TCHAR* name) : mName(name) {}

     방송시청(const TCHAR* news) override { cout << mName << " : " << news << endl; }
    const TCHAR* 이름() const { return mName.c_str(); }
private:
    tsring mName;
};
```

```c
class 방송사_인터페이스
{
public:
    void 방송시청등록(옵저버_인터페이스* o) { mList.AddTail(o); cout << "방송 신청 : " << o->이름() << endl; }
    void 방송시청해제(옵저버_인터페이스* o) { mList.RemoveAt(mList.Find(o));  cout << "방송 해지 : " << o->이름() << endl; }
 
protected:
    void 송출(const TCHAR* news)
    {
        POSITION pos = mList.GetHeadPosition();
        while (pos != NULL)
            mList.GetNext(pos)->방송시청(news);
    }
 
public:
    virtual void 뉴스(const TCHAR* news) = 0;
 
private:
    CAtlList<옵저버_인터페이스*> mList;
};
```

```c
class 코리아방송 : public 방송사_인터페이스
{
public:
    void 뉴스(const TCHAR* news) override { 송출(news); }
};
```

---

### 참고사이트

[참고사이트](http://copynull.tistory.com/140?category=139133)<br>