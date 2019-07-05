cpp_lambda
===

> 이름없는 함수~~
>
> 언제쓸지 보자

```c
// 벡터 정렬하기 1

#include <algorithm>
#include <vector>

struct Comparer
{
    bool operator()(float a, float b)
    {
        return (a > b);
    }
};

int main() {
    std::vector<float> scores;

    scores.push_back(50.f);
    scores.push_back(88.5f);
    scores.push_back(70.f);

    Comparer comparer;
    std::sort(scores.begin(), scores.end(), comparer);

    return 0;
}
```

```c
// 벡터 정렬하기 2

#include <algorithm>
#include <vector>

bool Sort(float a, float b)
{
    return (a > b);
}

int main() {
    std::vector<float> scores;

    scores.push_back(50.f);
    scores.push_back(88.5f);
    scores.push_back(70.f);

    Comparer comparer;
    std::sort(scores.begin(), scores.end(), Sort);

    return 0;
}
```

> 보통은 위 두 가지 방법 중 하나를 사용!
>
> 재활용 하지 않을 함수를 생성하는 것이 맞는 건가??? -> lambda 도입!

---


```c
// 람다식 예시

int main() {
    std::vector<float> scores;

    scores.push_back(50.f);
    scores.push_back(88.5f);
    scores.push_back(70.f);

    Comparer comparer;
    std::sort(scores.begin(), scores.end(), [](float a, float b){return (a > b)}]);

    return 0;
}
```

* 이름이 없는 함수 개체
* 내포되는 함수

---

### 람다 식

```c
[<captures>](<parameters>) <specifiers> -> <return_type>
{
    <body>
}
```

* captures : 캡처 블록
* parameters : 매개변수 목록
* specifiers : 지정자
* return_type : 반환형

> 하나도 모르겠네... 자세한 설명은 아래서...

---

### captures

* 람다 식을 품은 범위 안에 있는 변수를 람다 식에 넘겨줄때 사용

#### 캡처의 종류

* [] : 비어 있음, 캡처하지 않음
* [=] : 값에 의한 캡처, 모든 외부 변수를 캡처한다. (단, 람다식 내에서 수정불가)
* [&] : 참조에 의한 캡처, 모든 외부 변수를 캡처
* [<변수 이름>] : 특정 변수를 값으로 캡처 (역시, 람다식내에서 수정불가)
* [&<변수 이름>] : 특정 변수를 참조로 캡처

```c
// 캡처를 하지 않는 경우 []
// 방법 1
auto noCapture = []() { std::cout << "No capture" << std::endl; };
noCapture();        // 호출은 요렇게

// 방법 2
[]{ std::cout << "No capture2" << std::endl; };
```

```c
// 값에 의한 캡처 [=]
float score1 = 80.f;
float score2 = 20.f;

auto max = [=]() { return score1 > score2 ? score1 : score2; };

max();
```

```c
// 참조에 의한 캡처 [&]
float score1 = 80.f;
float score2 = 20.f;

auto max = [&]() { score1 = 60.f; };

max();
```

```c
// 특저 변수 캡처 [<변수 이름>]
float score1 = 80.f;
float score2 = 20.f;

auto max = [score1]() { return score1 > score2 ? score1 : score2; };
// Compile Error
```

```c
// 특저 변수 참조 캡처 [&<변수 이름>]
float score1 = 80.f;
float score2 = 20.f;

auto max = [&score1]() { score1 = 10.f; };
// Compile Error
```

```c
// 캡처 옵션 섞기

auto changeValue = [=, &score1]() {};
```

---

### parameters

* 선택사항이고
* () 자체를 생략도 할 수 있다.

```c
int main() {
    int score1 = 70;
    int score2 = 85;

    auto add = [](int a, int b) {
        return a+b;
    };

    std::cout << add(score1, score2) << std::endl;
}
```

```c
// 정렬하기에 딱 적합!
int main() {
    std::vector<float> scores;

    scores.push_back(50.f);
    scores.push_back(88.5f);
    scores.push_back(70.f);

    Comparer comparer;
    std::sort(scores.begin(), scores.end(), [](float a, float b){return (a > b)}]);

    return 0;
}
```

---

### specifiers

* 선택사항
* mutable
    * 값에 의해 캡처된 개체를 수정할 수 있게함
    * 괜찮은 언어 디자인, 허나 C++에 너무 늦게 들어옴.

```c
int main() {
    int value = 100;

    auto foo = [value]() mutable {
        std::cout << ++value << std::endl;
    };

    foo();
}
```

---

### return_type

* 선택 사항
* 반환 형을 적지 않으면 반환문을 통해 유추 (가독성을 해칠 수 있다.)

```c

```

---

### 람다 식의 단점

* 함수 재사용성이 낮다
* 사람들은 보통 함수를 새로 만들기 전에 클래스에 있는 기존함수를 찾는다.
* 람다 함수는 눈에 잘 띄지 않아서 못 찾을 가능성이 높고
* 코드의 중복을 야기한다.

---

### 언제쓰나?

* 기본적으로 이름이 있는 함수를 선호
* 자잘한 함수는 람다식으로 표현! (한 줄짜리 함수라든지?)
* 정렬 함수 처럼 STL 컨테이너에 매개변수로 전달할 함수들이 좋은 후보!