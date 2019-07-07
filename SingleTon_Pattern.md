> SingleTon은 쉽기에 바로 코드로 설명

---

```c
class System {
private:
    System instance;
    System();

public:
    static System getInstance() {
        if(instance == null) {
            instane = new System();
        }

        return instance;
    }
}
```

```c
int main()
{
    // System * ss = new System();
    // Compile Error

    System * ss = ss.getInstance();
    System * ss2 = ss.getInstance();
}
```

---

### 참고사이트

* [유투부](https://www.youtube.com/watch?v=5jgpu9-ywtY&t=0s&index=6&list=PLGgiK7igwYTtmZo9jOLp6kIQ9W-YiznII)<br>