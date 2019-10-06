C언어와 C++의 string처리 차이점을 배워본다.

* C - `char *`로 문자열(string) 처리
* C++ - 'std::string'으로 문자열(string) 처리

좀 더 자세히 알아보자.

---

C 에는 아래와 같은 문제점이 있었음.

```
const int LINE_SIZE = 256;

char line[LINE_SIZE];
cin.getline(line, LINE_SIZE);
```

1. 아무것도 읽지 못했을 때
2. 한 줄에 문자가 256자 이상일때(버퍼가 충분하지 않을 때)

C++ 은 std::string을 이용하여 해결

```
#include <string>

std::string firstName;
std::cin >> firstName;
```

* 언제든 길이가 증가할 수 있다.

---

### 기본적 함수

---

### string 배열 문자열 길이 찾아내기

```c
string A[] = {"1011","0010"};

cout << sizeof(A);      // 64 (전체 문자열)
cout << sizeof(*A);     // 32 (8*4)

int size = sizeof(*A)/sizeof(A);
```

---

#### size(), length()

길이를 반환

#### c_str()

C스타일(const char*)로 string반환

---

### 대입과 덧붙이기

```c
// C

char firstName[20] = "POPE"l
char fullName[20];

// 대입 - 안전하지 않다.
strcpy(fullName, firstName);

// 덧붙이기 - 안전하지 않다.
strcat(fullName, " KIM");
```

```c
// C++
string firstName = "POPE";
string fullName = "John Doe";

// 대입
fullName = firstName;

// 덧붙이기
fullName += " KIM";
```

---

### 문자열 합치기

```c
// C
char firstName[20] = "POPE";
char lastName[20] = "KIM";
char fullName[40];

snprintf(fullName, 40, "%s %s", firstName, lastName);
```

```c
// C++
string firstName = "POPE";
string lastName = "KIM";
string fullName;

fullName = firstName + " " + lastName;
```

---

### 비교연산

```c
// C
if (strcmp(firstName1, firstName2) == 0)
{
}
if (strcmp(firstName1, firstName2) > 0)
{
}
```

```c
// C++
if (firstName1 == firstName2)
{
}
if (firstName1 > firstName2)
{
    // 사전상의 순서를 비교한다.
}
```

---

### sstream(string stream)에 관해서

* std::istringstream
    * cin과 비슷, 키보드를 대신 string으로 부터 읽어온다.
    * sscanf()와 비슷(cf. scanf는 콘솔로부터 읽어오고 sscanf는 string으로 부터 읽어온다.)

* std::ostringstream
    * cout과 비슷, 콘솔 대신 string에 출력한다.
    * sprintf와 비슷

* cout, cin도 스트림

---

### 그래서 string이 더 좋은가??

문자 배열 길이에 관해 고민할 필요가 없다 -> 어떻게 돌아가는지를 확인해보자.

> 간단하게 정리하자면 : 힙에 메모리가 할당되고(추가적으로 할당을 위해서) 포인터로 첫 메모리를 가리키고 있는다.(참고로 c_str()은 시작메모리 주소(const char*)를 넘겨주는 함수이다.)

* 힙 메모리 할당은 속도가 느리다.
* 메모리 단편화 문제가 발생할 수 있다.
* 내부 버퍼의 증가는 멀티 쓰레드 환경에서 안전하지 않을 수 있다.
* 어떤 분야에서 쓸 것인가를 고민해서 선택해야한다.
* 따라서 sprintf와 함께 char[]를 매우 많이 사용한다. -> 메모리 관리문제에서 유리하다.

---


#### 사용하기

```c
// include header
#include <string>
```

#### 생성자
```c
// 생성자 1
string myString = "abcd";

// 생성자 2
string mySTring;
mySTring = "abcd";
```

#### 확장, 문자열 추가

```c
// 확장, 문자열 추가1
string base = "hello world!";
base += "x";

// 확장, 문자열 추가2
string base = "hellow world!";
base.append("appended!");
```

#### 문자열 복사

```c
string src = "I am source :";
string dst;

dst = src;
```

#### 길이 확인

```c
string base = "hello world!";
base.length();      // 13
base.size();        // 13
```

> length와 size는 같은 기능을 한다.

#### capacity()

```c
string base = "hello world!";
base.capacity();            // 해당 string에 할당된 메모리를 출력, 만약 문자열이 늘어날 경우 해당 capacity보다 클 경우 메모리를 재 할당하게 된다.
```

#### max_size()

```c
string base = "hello world!";
base.max_size();            // 최대 할당가능한 메모리 사이즈 리턴
```

#### 특정위치의 문자 받기(charAt)

```c
string base = "hello world!";
base.at(0);         // h
base.at(1);         // e
```

#### 특정 문자 검색

```c
string base = "hello world!";
base.find("world!");

if(base.find("world!)!=string::npos) {
    // world!라는 문자열을 찾았을 경우
}
```

> 추가) 문자열이 완전히 동일하지 않아도 검색이 가능함.
> ```c
> string base = "hello world!";
> 
> if(base.find("world!")!=string::npos) {
>     printf("find world!\n");
> }
> 
> if(base.find("wor")!=string::npos) {
>     printf("find wor\n");
> }
> return 0;
> ```

#### string 간의 문자열 비교

```c
string a = "I am string one!");
string b = "string"

if(a.compare(b)==0) {
    // 두 문자열이 같음
}
else if(a.compare(b)<0) {
    // a가 b보다 사전순으로 앞일 때
}
else if(a.compare(b)>0) {
    // a가 b보다 사전순으로 뒤일 때
}
```

`추가적인 사항은 참고사이트를 확인하자`

* [참고사이트](https://makerj.tistory.com/127)
* [참고사이트(CppReference)](http://www.cplusplus.com/reference/string/string/?kw=string)

---

### const char* to string

```c
char *cStr = "C++";
std::string Str = std::string(cStr);
```

* [참고사이트](http://www.cplusplus.com/forum/general/41912/)