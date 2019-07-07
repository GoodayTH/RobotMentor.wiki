### 정의

> 통일된 인터페이스를 통해 복잡한 서브시스템들을 간단히 사용하도록 만든 패턴
>
> 매우 간단

---

### 예시로 설명

```c
class BIOS
{
public:
    void operation() { cout << "\t-BIOS Loading..." << endl; }
};
 
class CPU
{
public:
    void operation() { cout << "\t-CPU Processing..." << endl; }
};
 
class MEMORY
{
public:
    void operation() { cout << "\t-Memory Loading..." << endl; }
};
 
class HDD
{
public:
    void operation() { cout << "\t-Hard Disk Loading..." << endl; }
};
 
class Computer
{
public:
    Computer(BIOS *a, CPU *b, MEMORY* c, HDD* d) : mBios(a), mCpu(b), mMemory(c), mHdd(d) {}
 
public:
    void Booting() 
    {
        cout << "+Computer Booting Start" << endl;
        
        mBios->operation();
        mCpu->operation();
        mMemory->operation();
        mHdd->operation();
 
        cout << "+Computer Booting Complete" << endl;
    }
 
private:
    BIOS* mBios;
    CPU* mCpu;
    MEMORY* mMemory;
    HDD* mHdd;
};
 
//------------------------------------------------------------------
// Main
int _tmain(int argc, _TCHAR* argv[])
{
    BIOS bios;
    CPU cpu;
    MEMORY memory;
    HDD hdd;
 
    Computer mComputer(&bios, &cpu, &memory, &hdd);
    mComputer.Booting();
 
    getchar();
 
    return 0;
}
```

---

### 참고사이트

* [참고사이트](http://copynull.tistory.com/138?category=139133)<br>