* vector가 속도 측면에서 더 빠르기에 vector를 쓰지 list를 쓰지는 않는다.

![이미지](cpp_list_image_01.png)

* operator[]가 없고
* 양쪽 끝에서 삽입/제거 가능하다.

---

```c
#include <list>

int main() {
    std::list<int> scores;
    scores.push_front(10);  // 10
    scores.push_front(20);  // 20, 10
    scores.push_back(30);   // 20, 10, 30
}
```

---

### list 장/단점

#### 장점

* 삽입과 제거에 걸리는 시간이 O(1)
* 어느 위치든 삽입/제거 가능

#### 단점

* 탐색이 느린 편
* 임의적으로 접근 불가
* 메모리가 불연속적