### 정의

* 키와 값의 쌍들을 저장
* 키는 중복될 수 없음
* **C++ 맵은 자동 정렬되는 컨테이너이다. (주의)**
* 이진 탐색 트리 기반이기에 오름차순이다. (키 기준)

---

### 목차

* [맵 만들기](#맵-만들기)
* [중복된 키를 삽입 한다면??](#중복된-키를-삽입-한다면??)
* [자동정렬](#자동정렬)
* [요소 찾기](#요소-찾기)
* [swap, clear](#swap,-clear)
* [erase](#erase)
* [개체를 키로 사용하기](#개체를-키로-사용하기)
* [장/단점](#장/단점)

---

### 맵 만들기

```c
#include <map>

int main() {
    std::map<std::string, int> simpleScoreMap;

    simpleScoreMap.insert(std::pair<std::string, int>("Mocha", 100));
    simpleScoreMap.insert(std::pair<std::string, int>("CoCo", 50));

    simpleScoreMap["Mocha"] = 0;

    std::cout << "Current size: " << simpleScoreMap.size() << std::endl;
}
```

---

### 중복된 키를 삽입 한다면??

```c
// 함수의 원형은 다음과 같다.
std::pair<iterator, bool> insert(const value_type& value)
```

```c
// <iterator, true> 반환
simpleScoreMap.insert(std::pair<std::string, int>("Mocha", 100));

// <iterator, false> 반환
simpleScoreMap.insert(std::pair<std::string, int>("Mocha", 50));
```

> 다르게 넣는 좋은 방법이 없을까?
> 
> `operator[]`를 이용
> 
> * key에 대응하는 값을 참조로 반환
> * map에 키가 없으면 새 요소를 삽입
> * **map에 키가 이미 있으면 그 값을 덮어씀**

```c
std::map<std::string, int> simpleScoreMap;

simpleScoreMap["CoCo"] = 10;        // 새 요소 삽입
simpleScoreMap["CoCo"] = 50;        // "CoCo" 변경
```

> 너무 좋은데??
>
> 역시 단점은 존재

```c
value = simpleScoreMap["CoCo"];
// 다음과 같이 불러온다면 CoCo란 값이 있으면 불러와 지지만 없으면 기본값이 삽입되어 리턴된다.
```

---

### 자동정렬


```c
simpleScoreMap.insert(std::pair<std::string, int>("Mocha", 100));
simpleScoreMap.insert(std::pair<std::string, int>("CoCo", 50));

for(std::map<std::string, int>::iterator it = simpleSocreMap.begin(); it != simpleSocreMap.end(); ++it)
{
    std::cout << "(" << it->first << "," << it->second << ")" << std::endl;
}
```

CoCo, 50

Mocha, 100

순으로 저장됨

---

### 요소 찾기

```c
#include <map>

int main() {
    std::map<std::string, int> simpleScoreMap;
    simpleScoreMap.insert(std::pair<std::string, int>("Mocha", 100));

    std::map<std::string, int>::iterator it = simpleScoreMap.find("Mocha");
    if(it!=simpleScoreMap.end())
    {
        it->second = 80;
    }
    return 0;
}
```

> 찾은 결과를 참조로 반환함을 기억하자.

---

### swap, clear

* swap : 두 map의 키와 값을 서로 맞바꾼다.
* clear : map을 비운다.

```c
std::map<std::string, int> scoreMap;
std::map<std::string, int> anotherScoreMap;

scoreMap.swap(anotherScoreMap);

anotherScoreMap.clear();
```

---

### erase

```c
std::map<std::string, int>::iterator foundIt = SimpleScoreMap.find("CoCo");
SimpleScoreMap.erase(foundIt);

SimpleScoreMap.erase("CoCo");
```

---

### 개체를 키로 사용하기


```c
class StudentInfo
{
public:
    // 생성자
private:
    std::string mName;
    std::string mStuentID;
}
```

```c
int main() {
    std::map<StudentInfo, int> Scores;

    Scores.insert(std::pair<StudentInfo, int>(StudentInfo("Poppoy", "a556"), 30));
}
```

> 빌드에러가 발생
>
> Key가 정렬되기 위해서는 `Operator<()`의 정의가 필요하다.

```c
bool StudentInfo::opertor<(const StudentInfo& other) const
{
    if(mName == other.mName)
    {
        // 이름이 같은경우는 학번으로 정렬
        return mStudentID < other.mStudentID;
    }

    // 디폴트는 이름으로 정렬
    return mName < other.mName;
}
```

> 위 방법을 못 쓸때면? (예를들어 내가만든 코드가 아니라던지?)

```c
struct StudentInfoComaparer
{
    bool operator()(const StudentInfo& left, const StudentInfo& right) const
    {
        return (left.getName() < right.getName());
    }
};

std::map<StudentInfo, int, StudentInfoComparer> Scores;
```

---

### 장/단점

#### 장점

* `std::list`나 `std::vector`보다 탐색 속도가 더 빠름

#### 단점

* 자동으로 정렬됨
* 해쉬맵이 아니기에 검색속도가 O(1)


* C++11에 해결책이 있음