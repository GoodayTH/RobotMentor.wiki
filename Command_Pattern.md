### 정의

> 알고리즘을 객체의 형태로 캡슐화하는 목적의 패턴
> 
> 특정한 일을 하는 기능들을 따로따로 객체화 하여 요청의 종류와는 무관하게 프로그램 작성이 가능하게 만들어준다.

---

### 예시로 설명

![이미지1](Command_Pattern_image1.jpg)

```c
int _tmain(int argc, _TCHAR* argv[])
{
    // 하고싶은 것이 알고리즘을 구현하는 부분과 실행하는 부분을 나누고 싶어한다.
    처리자 pInvoker;
    파일생성 pFileNew;
    파일생성명령 pCommand;
 
    pCommand.리시버설정(&pFileNew);
    pInvoker.명령지정(&pCommand);
    pInvoker.명령실행();
 
    return 0;
}
```

```c
// 처리자 클래스
class 처리자
{
public:
    void 명령지정(Command* pCmd) { pCommand = pCmd; }
    void 명령실행() { pCommand->실행(); }
 
private:
    Command* pCommand;
};
```

```c
// Command 인터페이스
class Command
{
public:
    virtual void 실행() = 0;
};

// 파일 생성 명령 클래스
class 파일생성명령 : public Command
{ 
public:
    void 리시버설정(Receiver* r) { pReceiver = r; }
    void 실행() { pReceiver->실행(); }
 
private:
    Receiver* pReceiver;
};
 
//------------------------------------------------------------------
// 파일 저장 명령 클래스
class 파일저장명령 : public Command
{
public:
    void 리시버설정(Receiver* r) { pReceiver = r; }
    void 실행() { pReceiver->실행(); }
 
private:
    Receiver* pReceiver;
};
 
//------------------------------------------------------------------
// 파일 닫기 명령 클래스
class 파일닫기명령 : public Command
{
public:
    void 리시버설정(Receiver* r) { pReceiver = r; }
    void 실행() { pReceiver->실행(); }
 
private:
    Receiver* pReceiver;
};
```

```c
// Receiver 인터페이스
class Receiver
{
public:
    virtual void 실행() = 0;
};
 
//------------------------------------------------------------------
// 파일생성 클래스
class 파일생성 : public Receiver
{
public:
    virtual void 실행() override { cout << "파일 생성" << endl; }
};
 
//------------------------------------------------------------------
// 파일저장 클래스
class 파일저장 : public Receiver
{
public:
    virtual void 실행() override { cout << "파일 저장" << endl; }
};
 
//------------------------------------------------------------------
// 파일닫기 클래스
class 파일닫기 : public Receiver
{
public:
    virtual void 실행() override { cout << "파일 닫기" << endl; }
};
```

---

### 참고사이트

* [참고사이트](http://copynull.tistory.com/142?category=139133)<br>