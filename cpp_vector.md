### Vector란?

* 어떤 자료형도 넣을 수 있는 동적배열(메모리를 자동으로 늘려준다.)
    * 기본 데이터
    * 클래스
    * 포인터
* 그 안에 저장된 모든 요소들이 연속된 메모리 공간에 위치
* 요소 수가 증가함에 따라 자동으로 메모리를 관리해 줌
* 어떤 요소에도 임의로 접근 가능

> 메모리크기를 자동으로 조정해주는 배열이라 생각하자.

---

### 목차

* [Example](#Example)
* [용량(capacity)와 크기(size)의 차이?](#용량(capacity)와-크기(size)의-차이?)
* [용량늘리기(reserve)](#용량늘리기(reserve))
* [요소하나에 접근하기](#요소하나에-접근하기)
* [Example2](#Example2)
* [iterator에서 begin/end](#iterator에서-begin/end)
* [역방향 iterator](#역방향-iterator)
* [특정 위치에 요소 삽입](#특정-위치에-요소-삽입)
* [특정 위치에 있는 요소 삭제](#특정-위치에-있는-요소-삭제)
* [벡터 교환하기](#벡터-교환하기)
* [벡터 축소하기](#벡터-축소하기)
* [벡터의 모든 요소 제거하기](#벡터의-모든-요소-제거하기)
* [개체를 직접 보관하는 벡터의 문제점](#개체를-직접-보관하는-벡터의-문제점)
* [개체 직접 보관 벡터의 해결책은 없나?](#개체-직접-보관-벡터의-해결책은-없나?)
* [2차원 vector 사용하기](#2차원-vector-사용하기)
* [for(int i = 0; i < my2vector.size(); i++) {
        for(int j = 0; j < my2vector[i].size(); j++)
            cout << my2vector[i][j] << " ";
        cout << endl;
    }](#요소-교체하기)
* [벡터의 장점과 단점](#벡터의-장점과-단점)

---

### Example

```c
#include <iostream>
#include <vector>

int main(){
    std::vector<int> scores;
    scores.reserve(2);          // 2개의 공간을 잡아달라.

    scores.push_back(30);
    scores.push_back(50);

    scores.pop_back();

    std::vector<int> scores1(scores);       // 복사 생성자의 활동도 가능
}
```

---

### 용량(capacity)와 크기(size)의 차이?

* capacity : vector에 할당된 요소 공간 수
* size : vector에 실제로 들어 있는 요소 수

![이미지](cpp_vector_image_01.png)

---

### 용량늘리기(reserve)

```cpp
.reserve
```

* 용량이 증가해야 하면 새로운 저장공간을 재할당하고 기존요소들을 모두 새 공간으로 복사해준다.
* 불필요한 재할당을 막기 위해 vector를 생성한 직후에 이 함수를 호출하는 것을 추천한다.

---

### 요소하나에 접근하기

```cpp
operator[](size_t n)
// OR
scores[i]
```

#### Example2

```c
#include <iostream>
#include <vector>

int main(){
    std::vector<int> scores;
    scores.reserve(2);          // 2개의 공간을 잡아달라.

    scores.push_back(30);
    scores.push_back(50);

    for(size_t i = 0; i < scores.size(); ++i)
    {
        std::cout << scores[i] << " ";
    }
}
```

> 단, 위 방식은 vector에만 사용이 가능하다. <br>
> 그 이외의 컨테이너는 iterator를 사용하게 된다.!<br>

> ```c
> for(std::vector<int>::iterator iter = scores.begin(); iter != scores.end(); ++iter)
> {
>    std::cout << *iter << " ";
> }
> ```

---

### iterator에서 begin/end

* begin : vector의 첫 번째 요소를 가리키는 반복자
* end : vector의 마지막 요소 바로 뒤의 요소를 가리키는 반복자 반환

![이미지](cpp_vector_image_02.PNG)

---

### 역방향 iterator

* rbegin(), rend() 이용

![이미지](cpp_vector_image_03.PNG)

---

### 특정 위치에 요소 삽입

```c
std::vector<int> scores;

scores.reserve(4);
scores.push_back(10);
scores.push_back(50);
scores.push_back(38);
scores.push_back(100);

std::vector<int>::iterator it = scores.begin();

// 10, 50, 38, 100
it = scroes.insert(it, 80);
// 80, 10, 50, 38, 100

// it위치에 insert하라는 말.
```

> 단, 복사의 문제가 발생한다. 메모리를 하나씩 다 밀어줘야한다.
>
> 더 큰 문제는 메모리 재할당이 발생했을때가 더 큰 문제이다.

---

### 특정 위치에 있는 요소 삭제

```c
std::vector<int> scores;

scores.reserve(4);
scores.push_back(10);
scores.push_back(50);
scores.push_back(38);
scores.push_back(100);

std::vector<int>::iterator it = scores.begin();

// 10, 50, 38, 100
it = scores.erase(it);
// 50, 38, 100
```

---

### 벡터 교환하기

```c
vector<int> scores;
scores.reserve(2);

scores.push_back(85);
scores.push_back(73);

vector<int> anotherScores;
anotherScores.assign(7, 100);       // 100, 100, 100, 100, 100, 100, 100

scores.swap(anotherSores);
// scores : 100, 100 ...
// anotherScores : 85, 73
```

> swap연산은 컴퓨팅 파워가 그리 큰 연산은 아니다.<br>
> vector는 메모리 공간으로 할당되어 있기에 메모리 주소 교환과 capacity, size정도만 복사하기 때문이다.<br>

---

### 벡터 축소하기

```c
.resize(2);
```

---

### 벡터의 모든 요소 제거하기

```c
.clear();
```

---

### 개체를 직접 보관하는 벡터의 문제점

```c
vecor<Score> scores;

scores.reserve(1);
scores.push_back(Score(10, "C++"));

scores.push_back(Score(41, "Android"));
```

> * 위와 같이 메모리 재 할당이 일어나면 Score라는 객체를 복사해서 메모리 재 할당을 해야한다.<br>
> * 위 예제는 객체의 크기가 작지만 객체의 크기가 크다면?? 엄청난 복잡도를 지니게 된다.<br>

---

### 개체 직접 보관 벡터의 해결책은 없나?

* 포인터의 사용

```c
vecor<Score> scores;

scores.reserve(1);
scores.push_back(new Score(10, "C++"));

scores.push_back(new Score(41, "Android"));

scores.clear();
```

> 흠... 뭔가 이상한데...?<br>
> new했다면? delete는??<br>

```c
vecor<Score> scores;

scores.reserve(1);
scores.push_back(new Score(10, "C++"));

scores.push_back(new Score(41, "Android"));

for(vector<Score*>::iterator iter = scores.begin(); iter != scores.end(); ++iter)
{
    delete *iter;
}

scores.clear();
```

---

### 2차원 vector 사용하기

```cpp
// 우선 간단하게는 다음과 같이 사용할 수 있다.
vector<vector<int>> my2vector{{1, 2, 3},
                            {4, 5, 6,},
                            {7, 8, 9,} };

for(int i = 0; i < my2vector.size(); i++) {
    for(int j = 0; j < my2vector[i].size(); j++)
        cout << my2vector[i][j] << " ";
    cout << endl;
}
```

```cpp
// 이렇게도 삽입이 가능.
vector<vector<int>> my2vector2;
my2vector2.reserve(3);

for(int i = 0; i < my2vector2.capacity(); i++) {
    my2vector2.push_back({1,2,3});
}

for(int i = 0; i < my2vector2.size(); i++) {
    for(int j = 0; j < my2vector2[i].size(); j++)
        cout << my2vector2[i][j] << " ";
    cout << endl;
}
```

---

### 요소 교체하기

```cpp
swap(my2vector[1][1], my2vector2[1][1]);
```

---

### 벡터의 장점과 단점

#### 장점

* 순서에 상관없이 요소의 임의적으로 접근이 가능
* 제일 마지막 위치에 요소를 빠르게 삽입 및 삭제 가능

#### 단점

* 중간에 요소 삽입 및 삭제가 느리다.
* 재할당 및 요소 복사에 드는 비용이 크다.