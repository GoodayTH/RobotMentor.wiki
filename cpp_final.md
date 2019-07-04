cpp_cpp11_final
===

> 상속 안 해줄꺼야!

---

### 상속 막기

```c
class Animal final
{
public:
    virtual void SetWeight(int weight);
};

// ...
class Dog : public Animal   // Error
```

---

### 상속 받지만 상속 막기

```c
class Dog final : public Animal
```

---

### 함수의 상속 막기(재 정의 막기)

```c
virtual void SetWeight(float weight) final;
```

---

* 클래스나 가상 함수를 파생 클래스에서 오버라이딩 못 하도록 하려면 사용
* 컴파일 도중에 확인함
* 당연히 가상 함수가 아니면 쓸 수 없겠지?