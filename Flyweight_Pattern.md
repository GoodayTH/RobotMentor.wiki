### 정의

> 데이터를 공유 사용하여 메모리를 절약할 수 있는 패턴
> 
> 일반적으로 공통으로 사용되는 객체는 새로 생성하여 사용하지 않고 공유를 통해 효율적으로 자원을 활용한다.
> 
> 한번 생성된 객체는 두 번 생성되지 않고, 풀에 의해서 관리 및 사용된다.
> 
> **실제로 가장 많이 사용되는 패턴 중에 하나이다.**

---

### 예시로 설명

![이미지1](Flyweight_Pattern_image1.jpg)

```c
int main() {
    Item* potion = ItemFactory::GetInstance()->GetItem<Potion>(1);
    Item* axe = ItemFactory::GetInstance()->GetItem<Axe>(2);
    Item* map = ItemFactory::GetInstance()->GetItem<Map>(3);

    potion->operation();
    axe->operation();
    map->operation();


    // 예를 들어 이렇게 쓰고 싶은 것임.
    Item* map2 = ItemFactory::GetInstance()->GetItem<Map>(3);
    map2->operation();

    // 새로운 맵을 생성해도 메모리를 새로 할당하지 않도록.
}
```


```c
class Item {
public:
    virtual void operation() = 0;
};

class Potion : public Item {
public:
    void operation() override { cout << "potion" << endl; }
};

class Axe : public Item {
public:
    void operation() override { cout << "Axe" << endl; }
};

class Map : public Item {
public:
    void operation() override { cout << "Map" << endl; }
};
```

```cpp
template<typename T>
class Singleton {
protected:
    Singleton() {}
    vitual ~Singleton() {}
    Singleton(const Singleton& s) {}

private:
    static void destroy() {delete m_pInstance;}

public:
    static T* GetInstance() {
        if(m_pInstance == NULL) {
            m_pInstance = new T();
            atexit(destroy);
        }
        return m_pInstance;
    }

private:
    static T* m_Instance;
};
```

```cpp
class ItemFactory : public Singleton<ItemFactory>
{
public:
    ~ItemFactory() {  }
 
public:
    template<typename T>
    Item* GetItem(int key)
    {
        if (mList.find(key) == mList.end())
        {
            mList[key] = new T;
        }
 
        return mList[key];
    }
 
private:
    map<int, Item*> mList;
};
```

---

### 참고사이트

> [참고사이트](http://copynull.tistory.com/137?category=139133)