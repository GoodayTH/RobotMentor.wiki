cpp_cpp11_num
===

* 아래 자료형들의 바이트 크기는?
    * char, short, long, long long, int

> 다 외우고 있어야해??

---

### 그래서 우리가 준비했습니다.

* C++11에서 지원되는 고정 폭 정수형
    * int8_t / uint8_t
    * int16_t / uint16_t
    * int32_t / uint32_t
    * int64_t / uint64_t
    * intptr_t / uintptr_t

[더 많은 자료는 여기](http://en.cppreference.com/w/cpp/types/integer)

* 가독성 향상을 위해 낡은 기존 자료형보다 이것을 쓰자!

`int8_t scores = student->getScore();`