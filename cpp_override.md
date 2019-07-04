cpp_cpp11_override
===

> 잘못된 가상 함수 오버라이딩을 어떻게 막을까?

---

```c
class Animal{
public:
    virtual void SetWeight(float weight);
};

class Dog : public Animal
{
public:
    virtual void SetWeight(int weight); 
    // float을 int로 오타내는 바람에
    // virtual void SetWeight(float weight);을 오버라이딩 하지 않는다!
};
```

---

```c
class Animal{
public:
    virtual void SetWeight(float weight);
};

class Dog : public Animal
{
public:
    virtual void SetWeight(float weight) override;
    // 부모의 함수를 재 정의 한다고 명시해준다.
};
```

---

### Quize

```c
class Animal {
public:
    virtual void SetWeight(float weight);
    void PrintAll();
};

// Main
class Dog : public Animal {
public:
    virutal void SetWeight(float weight) override;
    // Ok

    virutal void SetWeight(int weight) override;
    // 컴파일 에러 : 부모에 없음

    void PrintAll() override;
    // 컴파일 에러 : 가상 함수가 아님
};
```

---

* 잘못된 가상 함수 오버라이딩을 막으려면 override키워드 적극 사용
* 당연히 가상 함수가 아니면 못쓴다.
* 컴파일 도중에 검사한다.