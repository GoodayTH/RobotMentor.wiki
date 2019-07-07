### 정의

> 하고싶은 것이 구현부와 사용부를 나눠서 구현부를 간단한 메모리 변경만으로 바꿔사용하고 싶다.

---

### 예시로 설명

```c
int main() {
    PrintMorseCode code = new PrintMorseCode(new FlashMCF);
    //PrintMorseCode code = new PrintMorseCode(new DefaultMCF);

    code->g();
    code->a();
    code->r();
    code->a();
    code->m();
}
```

```c
class MorseCode {
public:
    private MorseCodeFunction* function;
public:
    MosseCode(MorseCodeFunction* function {
        this->function = function;
    }

    void setFunction(MorseCodeFunction* function) {
        this->function = function;
    }

    void dot() {
        function->dot();
    }

    void dash() {
        function->dash();
    }

    void space() {
        function->space();
    }
};
```

```c
class MorseCodeFunction {
public:
    virtual void dot();
    virtual void dash();
    virtual void space();
};
```

> 실제 구현은 여기서 함.

```c
class FlashMCF : public MorseCodeFunction {
public:
    void dot() {
        printf("번쩍");
    }

    void dath() {
        printf("반짝");
    }

    void space() {
        printf("-");
    }
};
```

---

### 참고사이트

* [SourceCode](https://bitbucket.org/garampark/java-design-pattern/src/ed39c43449f60428450e8c647d05f77f2f642ef1/Chapter09-BridgePattern/src/?at=master)
* [유투부](https://www.youtube.com/watch?v=qXcxySA-Qes&index=10&list=PLGgiK7igwYTtmZo9jOLp6kIQ9W-YiznII)