cpp_cpp11_static_assert
===

### ASSERT?

```c
#include <cassert>

const Student* Class::GetStudentInfo(const char* name)
{
    assert(name != NULL);
}
```

* 오직 디버그 빌드시에 동작
* 릴리즈에서는 사라지기에 성능에 영향을 주지는 않는다.

---

### static_assert

* 컴파일 중에 어서션 평가
* 컴파일러가 assert조건이 참인지 아닌지 안다.
* 실패하면 컴파일러는 컴파일 에러를 뱉는다.
* 많은 경우에 유용
* C++11의 최고의 기능이 아닐까?

```c
static_assert(sizeof(Student) == 74, "Error MSG");
```

```c
// 배열의 길이 확인
static_assert(sizeof(mScores)/sizeof(mScores[0])==MAX_SCORES, "Error MSG");
```

---

### 정리

* 최대한 assert보다 static_assert를 사용
* assert는 여전히 프로그램을 실행시켜야 확인가능
* 마치 컴파일러 처럼 생각하는데 도움이 된다.