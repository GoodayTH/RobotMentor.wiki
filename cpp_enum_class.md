cpp_cpp11_enum_class
===

### 문제 C스타일 Enum

```c
enum eScoreType {
    Assignment1,
    Assignment2,
    Assignment3,
    Midternm,
    Count,
};

enum eStudyType {
    Fulltime,
    Halftime,
};

// main
int main() {
    eScoreType type = Midterm;
    eStudyType studyType = Fulltime;

    // 아래와 같은 경우가 문제다.
    int num = Assignment3;
    if(type == Fulltime)
}
```

> 이런 문제가 발생하는 이유는 enum이 하나의 int형이기에 접근이 쉽다

---


```c
enum class eScoreType {
    Assignment1,
    Assignment2,
    Assignment3,
    Midternm,
    Count,
};

enum class eStudyType {
    Fulltime,
    Halftime,
};

// main
int main() {
    eScoreType type = eScoreType::Midterm;
    eStudyType studyType = eStudyType::Fulltime;

    int num = eScoreType::Assignment3;      // Error
    if(type == eScoreType::Fulltime)                    // Error
}
```