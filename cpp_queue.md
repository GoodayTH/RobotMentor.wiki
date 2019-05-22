### 큐란?

* 선입 선출(FIFO) 자료구조
* 구조상 삽입은 무조건 마지막에

![이미지](cpp_queue_image_01.png)

---

```c
#include <queue>

int main() {
    std::queue<std::string> studentNameQueue;
    studentNameQueue.push("CoCo");
    studentNameQueue.push("Mocha");

    while(!studentNameQueue.empty())        // queue가 비어있는지 확인
    {
        std::cout << "Waiting student : " << studentNameQueue.front() << std::endl;
        studentNameQueue.pop();
    }

    return 0;
}
```

---

### front(), back()

![이미지](cpp_queue_image_02.png)

---

### size(), empty()

* size() : queue에 들어 있는 요소의 수를 반환(일반적으로 잘 사용하지 않음. empty확인 후 처리)
* empty() : queue가 비어 있는지 확인(true : 비어있다. / false : 요소가 남아 있다.)

---