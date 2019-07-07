### 정의

> 요청을 처리할 수 있는 기회를 하나 이상의 객체에 부여함으로써 요청하는 객체와 처리하는 객체 사이의 결합도를 없애는 패턴
> 
> 요청을 해결할 객체를 만날 때까지 객체 고리를 따라서 요청을 전달
> 
> 일반적으로 처리할 수 있는 모든 객체들을 고리로 묶고 맨처음 객체에게 요청을 전달하여 처리하지 못하면 다음 객체로 넘기는 방식으로 진행

---

### 예시로 설명

![이미지1](Chain_of_Responsibility_Pattern_image1.jpg)<br>

```c
void main() {
    문의자* pUser = new 고등학생();
    상담문의* pHandler = new 초등문의(new 중등문의(new 고등문의(NULL)));
    // 체인을 구성

    pHandler->상담문의시작(pUser);

    delete pHandler;
    delete pUser;

    return 0;
}
```

```c
class 문의자 {
public:
    virtual const TCHAR* Class() = 0;
};

class 초등학생 : public 문의자 {
public:
    const TCHAR* Class() { return "초등학생"; }
};

class 중학생 : public 문의자 {
public:
    const TCHAR* Class() { return "중학생"; }
};

class 고등학생 : public 문의자 {
public:
    const TCHAR* Class() { return "고등학생"; }
};
```

```c
class 상담문의 {
public:
    상담문의(상담문의* pHandle) : pHandler(pHandle) {}
    ~상담문의() { if(pHandler) delete pHandler; }

    virtual void 상담문의시작(문의자* pUser)
    {
        if(pHandler != NULL)
            pHandler->상담문의시작(pUser);
    }

private:
    상담문의* pHandler;
};

class 초등상담 : public 상담문의
{
public:
    초등상담(상담문의* pHandle) : 상담문의(pHandle) {}
 
public:
    void 상담문의시작(문의자* pUser) override
    {
        if (dynamic_cast<초등학생*>(pUser) != NULL)
            cout << "초등학생 문의 상담입니다." << endl;
        else
            상담문의::상담문의시작(pUser);
    }
};

class 중등상담 : public 상담문의
{
public:
    중등상담(상담문의* pHandle) : 상담문의(pHandle) {}
 
public:
    void 상담문의시작(문의자* pUser) override
    {
        if (dynamic_cast<중학생*>(pUser) != NULL)
            cout << "중학생 문의 상담입니다." << endl;
        else
            상담문의::상담문의시작(pUser);
    }
};

class 고등상담 : public 상담문의
{
public:
    고등상담(상담문의* pHandle) : 상담문의(pHandle) {}
 
public:
    void 상담문의시작(문의자* pUser) override
    {
        if (dynamic_cast<고등학생*>(pUser) != NULL)
            cout << "고등학생 문의 상담입니다." << endl;
        else
            상담문의::상담문의시작(pUser);
    }
};
```

---

### 중복을 피하고 싶다면?

```c
//------------------------------------------------------------------
// 수학상담 템플릿 클래스
template<typename T>
class 수학상담템플릿 : public 수학상담문의
{
public:
    수학상담템플릿(수학상담문의* pHandle) : 수학상담문의(pHandle) {}
 
public:
    void 상담문의(문의자* pUser) override
    {
        if (dynamic_cast<T*>(pUser) != NULL)
            cout << pUser->Class() << " 문의 상담입니다." << endl;
        else
            수학상담문의::상담문의(pUser);
    }
};
 
//------------------------------------------------------------------
// Main
int _tmain(int argc, _TCHAR* argv[])
{
    문의자* pUser = new 고등학생();
    수학상담문의* pHandler = new 수학상담템플릿<초등학생>(new 수학상담템플릿<중학생>(new 수학상담템플릿<고등학생>(NULL)));
 
    pHandler->상담문의(pUser);
 
    delete pHandler;
    delete pUser;
 
    return 0;
}
```

---

### 참고사이트

[참고사이트](http://copynull.tistory.com/143?category=139133)<br>