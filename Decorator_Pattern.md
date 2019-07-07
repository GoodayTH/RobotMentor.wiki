### 정의

> 동적으로 책임 추가가 필요할 때 데코레이터 패턴을 사용할 수 있다.

---

### 예시로 설명

> 예제 - 커피 제조 방법
> 
> 커피의 값을 측정하고 싶다.
> 
> 에스프레소 : 커피의 기본<br>
> 아메리카노 : 에스프레소 + 물<br>
> 카페라떼 : 에스프레소 + 스팀밀크<br>
> 헤이즐넛 : 아메리카노 + 헤이즐넛 시럽<br>
> 카페모카 : 카페라떼 + 초코릿<br>
> 캬라멜 마끼아또 : 카페라떼 + 카라멜 시럽<br>

```c
void main() {
    Scanner * sc = new Scanner();   // 사용자 input을 받음

    IBeverage * beverage = new Base();
    bool done = false;

    while(!done) {
        printf("현재 음료의 가격 : %d", beverage->getTotalPrice());
        printf("선택 : 1 샷 추가 / 2 우유 추가");
        switch(sc->input()) {
        case 0:
            done = true;
            break;
        case 1:
            beverage = new Espresso(beverage);
            break;
        case 2:
            beverage = new Milk(beverage);
            break;
        default:
            break;
        }
    }
}
```

> 다음과 같이 한 오브젝트에 지속적으로 메뉴를 추가하고 싶다.

```c
class IBeverage {
public:
    virtual int getTotalPrice();
};
```

```c
class AbstAdding : public IBeverage {
private:
    IBeverage* base;
public:
    AbstAdding(IBeverage* _base) { this->base = _base; }
    int getTotalPrice() {
        return base->getTotalPrice();
    }
protected:
    IBeverage* getBase() {
        return base;
    }
};
```

```c
class Espresso : public AbstAdding {
protected:
    int espressoCount = 0;
public:
    Espresso(IBeverage * base) : AbstAdding(base) {}
private:
    int getAddPrice() {
        espressoCount += 1;
        int addPrice = 100;
        if(espressoCount > 1) {
            addPrice = 70;
        }
        return addPrice;
    }
};
```

```c
class Milk : public AbstAdding {
public:
    Milk(IBeverage* material) : AbstAdding(material) {}
};
```

---

### 참고사이트

* [유투부](https://www.youtube.com/watch?v=VL9OAohbjzI&t=0s&list=PLGgiK7igwYTtmZo9jOLp6kIQ9W-YiznII&index=15)<br>
* [참고사이트](https://jdm.kr/blog/78)<br>