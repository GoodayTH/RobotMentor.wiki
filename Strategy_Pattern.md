### 정의

> 여러 알고리즘을 하나의 추상적인 접근점을 만들어 접근 점에서 서로 교환 가능하도록 하는 패턴.

---

### 예시로 설명

> 요구사항이 다음과 같다고 가정해보자.
>
> 신작 게임에서 케릭터와 무기를 구현하려한다.
>
> 무기는 두 가지 종류가 있다. 칼, 검

```c
class I_Weapon {
public:
    virtual void attack();
};

class Knife : public I_Weapon {
    void attack() {
        // 구현
    }
};

class Sword : public I_Weapon {
    void attack() {
        // 구현
    }
};

class GameCharacter {
private:
    // 접근점
    I_Weapon weapon;

public:
    // 교환을 위한 set
    void setWeapon(I_Weapon weapon) {
        this.weapon = weapon;
    }

    void attack() {
        // 델리게이트의 개념(실행을 이임함.)
        weapon.attack();
    }
}
```

---

### 장점이 뭔데?

> 무기가 추가되었다고 생각해보자.

```c
// 요거면 끝!
class Ax : public I_Weapon {
    void attack() {
        // 구현
    }
};
```

![Pattern](strategyP.PNG)<br>

---

### 다시설명

> 여러 알고리즘을 하나의 추상적인 접근점(Weapon)을 만들어 접근 점에서 서로 교환(무기류) 가능하도록 하는 패턴.

---

### 참고사이트

* [유투브](https://www.youtube.com/watch?v=UEjsbd3IZvA)<br>