### 정의

> 복잡한 단계가 필요한 인스턴스 생성을 빌더 패턴을 통해서 구현할 수 있다.
> 
> `복잡한 단계를 거쳐야 생성되는 객체의 구현을 서브 클래스에게 넘겨주는 패턴`

---

### 예시로 설명

```c
class Computer {
private:
    string cpu;
    string gpu;
    string memory;

public:
    Computer(string _cpu, string _gpu, string _memory) {cpu = _cpu; gpu = _gpu; memory = _memory;}
    void setCPU(string _cpu) { cpu = _cpu; }
    void setGPU(string _gpu) { gpu = _gpu; }
    void setMEMORY(string _memory) { memory = _memory; }
    string getCPU() {return cpu;}
    string getGPU() {return gpu;}
    string getMEMORY() {return memory;}

    string printComputer() {
        return cpu + gpu + memory;
    }
}
```

```c
int main() {
    Computer * cp = new Computer("i7", "1060", "16G");
    printf("%s \n", cp->printComputer());
}
```

> 하지만 컴퓨터의 성능이 변경될 시 main함수에서 항상 new Computer("i7" ... 이 부분을 변경해줘야 하나?? 해결책은 없는가?

```c
// 다음과 같이 선언시 좀 더 깔끔하게 선언가능.
int main() {
    ComputerFactory * factory = new ComputerFactory());
    factory->setBlueprint(new LGgramBluePrint());
    Computer * cp = factory->makeAndget();

    // main에서 수정하는 것이아니라 factory오브젝트에서 디테일한 사항을 수정한다.
}
```

> 그렇다면 Factory 클래스는 어떻게 구성할까?

```c
class BluePrint {
public:
    virtual void setCpu();
    virtual void setMemory();
    virtual void setGpu();
};

class LGgramBluePrint : public BluePrint {
public:
    // 구현
    void setCpu();
    void setMemory();
    void setGpu();
private:
    Computer* computer;
}
```

---

### 좀 더 현실적인 빌더 패턴 사용 예제

```c
int main() {

    // 우선 빌더 패턴을 사용하는 이유는 아래와 같은 실수를 방지하기 위해서이다.
    Computer * cp = new Computer("i7", "", "16G");
    // main에서 모두 관리할 시 실수가 나오기 마련

    Computer * cp = new ComputerBuilder();
    cp->start();
    cp->setCpu("i7");
    cp->setRam("16G");
    cp->Storage("256ssd")
    cp->build();
    // 다음과 같이 하고 싶다

    return 0;
}
```

```c
class ComputerBuilder {
private:
    Computer * computer;
    ComputerBuilder() {
        computer = new Computer("default", "default", "default");
    }

public:
    static ComputerBuilder start() {
        return new ComputerBuilder();
    }

    // getter, setter
}
```

---

### 참고사이트

* [유투부1](https://www.youtube.com/watch?v=SWbW5ZzeARU&index=9&list=PLGgiK7igwYTtmZo9jOLp6kIQ9W-YiznII&t=0s)