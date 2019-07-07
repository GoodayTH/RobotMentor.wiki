### 정의

> 객체의 상태에 따라 각각의 행위를 변경할 수 있게 캡슐화 한다.
> 
> 동적으로 행동을 교체할 수 있다.

---

### 예시로 설명

> 몬스터라는 오브젝트가 있고 그 상태를 상태 패턴으로 관리 하고 싶다.

![이미지](State_Pattern_image.jpg)<br>

```c
int main() {
    몬스터* pMonster = new 몬스터(new 이동());
    pMonster->처리();

    pMonster->상태변경(new 공격());
    pMonster->처리();

    pMonster->상태변경(new 아이템줍기());
    pMonster->처리();

    delete pMonster;

    return 0;
}
```

```c
class 몬스터 {
public:
    몬스터(상태_인터페이스* state) : pState(state) {}
    ~몬스터{ if(pState delete pState; )}

    void 상태변경(상태_인터페이스* state) {if(pState) delete pState; pState = state;}
    void 처리() {pState->처리();}

private:
    상태_인터페이스* pState;
};
```

```c
// 상태 인터페이스 클래스
class 상태_인터페이스
{
public:
    virtual void 처리() = 0;
};
 
//------------------------------------------------------------------
// 이동 클래스
class 이동 : public 상태_인터페이스
{
public:
    void 처리() override { cout << "이동" << endl; }
};
 
//------------------------------------------------------------------
// 공격 클래스
class 공격 : public 상태_인터페이스
{
public:
    void 처리() override { cout << "공격" << endl; }
};
 
//------------------------------------------------------------------
// 아이템 줍기 클래스
class 아이템줍기 : public 상태_인터페이스
{
public:
    void 처리() override { cout << "아이템줍기" << endl; }
};
```

---

### 참고사이트

* [참고사이트](http://copynull.tistory.com/128?category=139133)