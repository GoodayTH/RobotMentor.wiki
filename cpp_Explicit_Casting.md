Explicit
===

## static_cast

```c

int i = 9;
float f = static_cast<float>(i);
// 유사한 다른형으로 변환

dog d1 = static_cast<dog>(string("Bob"));
// dog내의 string으로 형변환

dog* pd = static_cast<dog*>(new yellowdog());
// 관련된 오브젝트로 다운/업 캐스팅

```

---

## dynamic_cast

```c

dog* pd = new yellowdog();
yellowdog py = dynamic_cast<yellowdog*>(pd);
// 관련된 오브젝트로 다운/업 캐스팅
// 만약 실패시 런타임에서 NULL반환

```

---

## const_cast

```c

const char* str = "Hello, world";
char* modifiable = const_cast<char*>(str);
// 같은 타입에서만 가능
// 캐스팅 후 const제거 가능

```

---

## reinterpret_cast

```c

long p = 51110980;
dog* dd = reinterpret_cast<dog*>(p);
// 강제 형변환

```

---

## 추가> Example with dynamic_cast

아래 코드의 문제점이 뭘까?

```c

class dog {
public:
    virtual ~dog() {}
};

class yellowdog : public dog {
private:
    int age;

public:
    void bark() { cout << "woof. " << endl; }
};

int main() {
    dog* pd = new dog();
    //...
    yellowdog* py = dynamic_cast<yellowdog*>(pd);
    py->bark();
    cout << "py = " << py << endl;
    cout << "pd = " << pd << endl;
}

```

우선 출력은 다음과 같이 나온다.
woof.<br>
py = 0<br>
pd = 57873400<br>

문제점은 다음과 같다.

```c

yellowdog* py = dynamic_cast<yellowdog*>(pd);

```

모든 yellowdog는 dog라 할 수 있지만 모든 dog를 yellowdog라 할 순 없다.

따라서 dynamic_cast에서 0이 리턴이 된다.(Runtime)

그럼? woof가 출력된 이유는?

bark함수에서 따로 yellowdog의 데이터에 접근을 하지 않았기에 가능했다 만약에 bark코드가 다음과 같았다면 에러가 발생한다.

```c

class yellowdog : public dog {
private:
    int age;
    
public:
    void bark() { cout << "woof. " << age << endl; }
};

```

### 해결책은?

```c

class dog {
public:
    virtual ~dog() {}
};

class yellowdog : public dog {
private:
    int age;

public:
    void bark() { cout << "woof. " << endl; }
};

int main() {
    dog* pd = new dog();
    //...

    //yellowdog* py = static_cast<yellowdog*>(pd);
    // static_cast이용?? -> 더 위험

    yellowdog* py = dynamic_cast<yellowdog*>(pd);

    if(py)
        py->bark();
    // 조건문을 넣어서 사용하자

    cout << "py = " << py << endl;
    cout << "pd = " << pd << endl;
}

```

---

## const가 선언된 함수에서 데이터를 변경하고 싶다면?

```c

class dog {
public:
    std:string m_name;
    dog() : m_name("Bob") {}

    void bark() const {
        const_cast<dog*>(this)->m_name = "Henry";
    }
};

```

---

[유투부](https://www.youtube.com/watch?v=lglGKxNrLgM&index=17&t=0s&list=PLE28375D4AC946CC3)<br>
[유투부2](https://www.youtube.com/watch?v=UfrR1nNfoeY&list=PLE28375D4AC946CC3&t=0s&index=18)<br>