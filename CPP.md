### 목차

* [01. C++문법](#C++문법)
> * [smart pointer(스마트 포인터)](#smart-pointer(스마트-포인터))
* [02. 강의정리](#강의정리)
* [03. 책정리](#책정리)
* [04. Coding Quiz](#Coding-Quiz) : Coding-Quize 필요한 부분 정리
* [05. 예제코드](#예제코드)

---
---

### 책정리

* [Modern Effective C++](Modern_Effective_C)

---

### 강의정리

* [2D 게임만들기](2D_game_pro)
* [High Performance Applications with C++](HPA)

---

### smart pointer(스마트 포인터)

* [(C++11) unique_pointer](cpp_unique_pointer) : 범위를 벗어난다면 원시 포인터는 지워(delete) 준다.
* [(C++11) shared_ptr](cpp_shared_ptr) : unique_ptr과 동일하게 범위를 벗어나면 포인터는 지워(delete) 준다. 단, unique_ptr과는 달리 포인터를 공유(share) 할 수 있다.
* [(C++11) weak_ptr](cpp_week_ptr) : shared_ptr의 순환참조의 문제를 해결하기 위해 탄생, 강한 참조가 0이되면 약한 참조는 자동으로 지워(delete)된다.

---

### Coding Quiz

* [string calculator](cpp_string_cc)

---

### 예제코드

* [C/C++ 스타일 문자열 파싱 정리](C_CPP_STRING_PARSE) 
* [char* to string] : `std::string Str = std::string(char);`
* [자료형 변환](cpp_Change_data) :
* [C 스타일 문자열 가르기](cpp_strtok) : `strtok()`
    ```c
    char s1[30] = "The Little Prince";
    char* ptr = strok(s1, " ");
    while(ptr != NULL) {
        printf("%s\n", ptr);        // The / Little / Prince
        ptr = strtok(NULL, " ");
    }
    ```
* [함수의 입출력 코딩표준](cpp_in_out_fn)
* [클래스 생성자 예시](cpp_class_fn)
* 배열 메모리 소멸시 주의 사항 : `delete[] Array;`
* [상속의 clone 함수 예시](cpp_clone)
* [Virtual Destructor](cpp_VD)
* [Interface](cpp_Interface) : 선언과 구현을 분리해보자
* [TCP Send/Receive 설명 및 코드 예시](TCPSendRecv)
* [UART 코드 예시](cpp_uart)
* [CSV 파일 생성 fn](cpp_make_csv)
* [진수변환 : 10 to 2](cpp_10_2)
* [진수변환 : 2 to 10](cpp_2_10)
* [현재시간받기](cpp_recvtime)
* [Linux shell ctrl+c 막기](cpp_ctrl_c)
* [위/경도 거리 구하기](cpp_lat_lon_distance)

---

### C++문법

#### A

* [복사대입연산자(AssignmentOperator)](cpp_AssignmentO)
* [(C++11) auto](cpp_auto)

    ```c
    // 1. 반복자
    for(auto it = v.begin(); it != v.end(); ++it)
    {
        // do
    }

    // 2. 템플릿 받기
    MyArray<int>* a = new MyArray<int>(10);

    // 아는걸 또 적고 싶지는 않아
    auto* a = new MyArray<int>(10);
    ```

* [(C++11) array](cpp_array)

---

#### C

* [C++에서 제공하는 생성자 4개(Constructor)](cpp_Constructor) : Copy, Copy Assignment, Desturctor, Default constructor
* [cout](cpp_cout)
* [const](cpp_const)
* [extern "C"](cpp_externC) : C에서 C++함수 호출
* [(C++11) constexpr](cpp_constexpr) : 컴파일시에 const를 결정하고 싶다

---

#### D

* [delegate](cpp_delegate) : 왜쓰는진 잘;;;
* [Deep and Shallow Copy(깊은복사/얕은복사)](cpp_deep_shallow)
* [Default and Delete](cpp_default_delete)

---

#### E

* [explicit](cpp_explicit)
* [exception](cpp_exception) : C++에서 적절한 예외처리 하는법
* [(C++11) enum class](cpp_enum_class) : enum을 좀 더 명확하게 써보자.

---

#### F

* [Fiasco Problem](cpp_Fiasco)
* [friend](cpp_friend) : 외부에서 private접근 가능
* [파일 입출력 fstream](cpp_fstream) : fstream, istream, ostream 사용법
* [(C++11) Final](cpp_final)
* [(C++11) foreach](cpp_foreach)
* [(C++17) filesystem](cpp_filesystem)

---

#### G

* [getopt](cpp_getopt)

---

#### I

* [inline function](cpp_inline) : 빌드과정에서 코드를 복/붙!
* [암시적 형변환 (Implicit Type Conversion)](cpp_Implicit_Conversion)

---

#### L

* [list](cpp_list) : vector와 유사(=그냥 vector쓰자)
* [(C++11) Lambda](cpp_lambda)

---

#### M

* [Math.h](cpp_math) : round, floor, ceil, trunc 사용해보기
* [Map](cpp_map)
    * 장 - list, vector보다 탐색 속도 빠름
    * 단 - 자동정렬, 검색속도 O(1)
* [(C++11) unordered_map](cpp_unordered_map)

---

#### N

* [(C++11) Nullptr](cpp_nullptr)

---

#### O

* [Overloading(연산자오버로딩)](cpp_overloading)
* [(C++11) Override](cpp_override) : 가상함수의 오버라이드를 구체적으로 정의해보자.
* [(C++11) Offset](cpp_offset) : 멤버의 주소값 위치를 출력

---

#### Q

* [queue](cpp_queue) : FIFO 구조의 컨테이너

---

#### R

* [RAII](cpp_RAII) : 메모리 누수를 방지하기 위해서 메모리 할당을 한 곳에서 해지까지 모두하자
* [(C++11) R-value](cpp_r_value)
* [(C++11) R value reference](cpp_r_value_reference)

---

#### S

* [C에서 Sleep 사용하기](cpp_sleep) : `#include <unistd.h>`
* [string에 관하여](cpp_string) : string에 관한 설명
    * [string - 문자열 검색](cpp_string_find) : `string.find("~") != string::npos;`
* [struct](cpp_struct) : 구조체는 이렇게 쓰자
* [static](cpp_static) : 범위의 제한을 받는 전역변수
    * [static global 차이점](cpp_static_global)
* [STL Algorithm](cpp_STL_algorithm) : sort, find ...
* [STL 컨테이너 문제점](cpp_STL) : 그냥 Array를 쓰는것이 좋을때도 있다...
* [stack](cpp_stack) : LIFO 구조의 컨테이너
* [set](cpp_set) : Key만 있는 Map
* [(C++11) static_assert](cpp_static_assert) : 컴파일 시에 에러확인
* [(C++11) shared_ptr](cpp_shared_ptr)

---

#### T

* [함수 템플릿](cpp_func_template)
* [클래스 템플릿](cpp_class_template)
* [템플릿 특수화](cpp_specialization)
* [(C++11) Thread and Mutex](cpp_Thread_Mutex)
* [(C++11) Thread and 조건변수(Conditional Variables)](cpp_Thread_CV)
* [pthread](cpp_pthread)

---

#### U

* [Unit Test(with Visual Studio)](cpp_Unit_Test)
* [Up/Down Casting](cpp_up_down_C)
* [(C++11) unique_pointer](cpp_unique_pointer)

---

#### V

* [vector](cpp_vector) : 
    * 장 - 원소임의접근 가능, 마지막 요소 삽입삭제빠름
    * 단 - 중간요소 삽입 삭제 느림, 재할당 속도 느림

---

#### W

* [(C++11) weak_ptr](cpp_week_ptr)

---

#### ㄱ

* [(C++11) 고정 정수형](cpp_고정정수형)
* [(C++11) 가변 인자](cpp_가변인자) : 매개변수를 가변적으로 조정가능

---

#### ㄷ

* [시스템 별 데이터 바이트 수](cpp_data_byte)

---

#### ㅁ

* [명시적 형 변환(Explicit casting)](cpp_Explicit_Casting)

---

#### ㅂ

* [복사생성자](cpp_복사생성자)

---

#### ㅅ

* [숫자표현법](cpp_num)
* [상속](cpp_상속)
* [삼항연산자(ternary condition)](cpp_ternary)

---

#### ㅈ

* [접근제어자(Access Modifier)](cpp_AM)