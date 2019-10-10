cpp_unordered_map
===

* (중요) map과 unordered_map의 차이점은 map은 정렬을 하고(이진트리에 따라서) unordered_map은 hash map에 따라 정렬을 한다는 점.
* (중요2) 다시 말해서 unordered_map이라고 해도 넣는데로 저장되는게 아니라는 말이다

> 그냥 map을 보자

```c
#include <iosream>
#include <map>
#include <string>

int main() {
    std::map<std::string, int> scores;

    scores["nono"] = 60;
    scores["Mocha"] = 70;
    scores["coco"] = 100;

    for(auto it = scores.begin(); it != scores.end(); ++it)
    {
        std::cout << it->first << " : " << it->second << std::endl;
    }

    // 정렬이 된 상태로 나타난다.

    return 0;
}
```

---

### unordered_map Example

```c
#include <iosream>
#include <unordered_map>
#include <string>

int main() {
    std::unordered_map<std::string, int> scores;

    scores["nono"] = 60;
    scores["Mocha"] = 70;
    scores["coco"] = 100;

    for(auto it = scores.begin(); it != scores.end(); ++it)
    {
        std::cout << it->first << " : " << it->second << std::endl;
    }

    return 0;
}
```

---

### 주의 이렇게 쓰면 정렬됨.

```c
#include <iostream>
#include <unordered_map>
using namespace std;

int main() {
	// your code goes here
	unordered_map<int, int> my_map;
	
	my_map.insert(pair<int, int>(5, 1));
	my_map.insert(pair<int, int>(4, 1));
	
	unordered_map<int, int>::iterator it = my_map.begin();
	for(; it != my_map.end(); it++) {
		cout << it->first << endl;
	}
	
	return 0;
}
```

> 출력
>
> 4
> 
> 5

---

### 내부 내용 보여주기

```c
#include <iosream>
#include <unordered_map>
#include <string>

int main() {
    std::unordered_map<std::string, int> scores;

    scores["nono"] = 60;
    scores["Mocha"] = 70;
    scores["coco"] = 100;
    scores["ari"] = 40;
    scores["chris"] = 90;

    for(size_t i = 0; scores.bucket_count(); ++i)
    {
        std::cout << "Bucket #" << i << ": ";
        for(auto it = scores.begin(i); it != scores.end(i); ++it)
        {
            std::cout << " " << it->first << ":" << it->second;
        }

        std::cout << std::endl;
    }

    /*
    Bucket #0:
    Bucket #1: Ari:40 CoCo:100 NaNa60
    Bucket #2:
    Bucket #3:
    Bucket #4:
    Bucket #5: chris:90
    Bucket #6: mocha:70
    Bucket #7:
    */
   // 중복되게 저장이 되기도 한다.

    return 0;
}
```

---

### map VS unordered_map

#### map

* 자동으로 정렬되는 컨테이너
* 키-값 쌍들을 저장
* 이진 탐색 트리
* 탐색시간 O(logn)
* 삽입과 제거가 빈번하면 느리다

#### unordered_map

* 자동으로 정렬되지 않는 컨테이너
* 키-값을 쌍들 저장
* 해쉬 테이블
* 탐색시간 :
    * O(1) 해쉬 충돌이 없는 경우
    * O(n) 최악의 경우
* 버킷 때문에 메모리 사용량 증가

---

