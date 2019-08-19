### C / C++ Style

* C - `char *`
* C++ = `std::string`

```c
// include 공통사항
#include <stdio.h>      // for printf ...
#include <iostream>     // for cout ...
#include <string.h>     // for std::string ...
```

#### C to C++ (char * to string ) OR C++ to C (string to char *)

```c
// C to C++
const char * cstr = "hello c";
std::string cppstr;
cppstr = std::string(cstr);

cout << cppstr.c_str();
// hello c

// C++ to C
std::string cppstr = "hello cpp";
const char * cstr =cppstr.c_str();

cout << cstr;
// hello cpp
```

#### 문자열 복사

```c
// C
char cstr1[20] = "hello c";
char cstr2[20];
strcpy(cstr2, cstr1);

cout << cstr2;
// hello c

// C++
std::string cppstr1 = "hello cpp";
std::string cppstr2;
cppstr2 = cppstr1;

cout << cppstr2;
// hello cpp
```

---

### 문자 검색

```c
// C
#include <string.h>         // for memchr
char search_char = 'h';
char * result_char;
char cstr[] = "hello cpp";
result_char = (char*)memchr(cstr, search_char, strlen(cstr));

if(result_char != NULL) {
    printf("'p' found at position %d.\n", result_char - cstr);
    // 'p' found at position 0
    // printf("%d\n", p);               // 찾은 문자의 주소값을 리턴
}

// C++
char search_char = 'h';
std::string cppstr = "hello cpp";
std::size_t found = cppstr.find(search_char);

cout << found;
// 0
```

#### 개행문자 검색

```c
// C
char search_char = '\n';
char * result_char;
char cstr[] = "hello\n cpp\n";
result_char = (char*)memchr(cstr, search_char, strlen(cstr));

if(result_char != NULL) {
    printf("'p' found at position %d.\n", result_char - cstr);
    // 'p' found at position 5
    // printf("%d\n", p);               // 찾은 문자의 주소값을 리턴
}

// C++
char search_char = '\n';
std::string cppstr = "hello\n cpp\n";
std::size_t found = cppstr.find(search_char);

if(found != string::npos) {
    cout << found;
    // 5
}
```

---

### 문자열 검색

```c
// C
#include <string.h>         // for strstr
char cstr[] = "A Garden Diary";
char find_str[] = "den";
char * result_char = strstr(cstr, find_str);

cout << result_char;
// den Diary

// C++
char * search_str = "hello";
std::string cppstr = "hello cpp";
std::size_t found = cppstr.find(search_str);
if(found != string::npos) {
    // world!라는 문자열을 찾았을 경우
}
```

---

### 문자열 덧붙이기

```c
// C
char cstr1[20] = "hello c";
char cstr2[20] = "hello c2";
strcat(cstr1, cstr2);

cout << cstr1;
// hello chello c2

// C++
std::string cppstr1 = "hello cpp";
std::string cppstr2 = "hello cpp2";
cppstr1 += cppstr2;

cout << cppstr1.c_str();
// hello cpphello cpp2

// Or
cppstr1.append(cppstr2);
// hello cpphello cpp2
```

---

### 시작/중간/끝 문자 추가

#### 시작/끝

```c
// C
char cstr1[20] = "hello c";
char cstr2[20] = "hello c2";
char cresult[40];
snprintf(cresult, 40, "%s %s", cstr1, cstr2);

cout << cresult;
// hello c hello c2

// Or
char cstr1[20] = "hello c";
char cstr2[20] = "hello c2";
strncat(cstr1, cstr2, strlen(cstr2));

cout << cstr1;
// hello chello c2

// C++
std::string cppstr1 = "hello cpp";
std::string cppstr2 = "hello cpp2";
std::string cppresult;
cppresult = cppstr1 + " " + cppstr2;

cout << cppresult;
// hello cpp hello cpp2
```

> 여기까지 작성

#### 중간

```c
// C - 문자삽입
char s[100] = "abcdefghijk";
char *c;
int n;

if (c = index(s,'c')) {
    n = strlen(c+1)+1;
    memmove(c+2, c+1, n);
    *(c+1) = 'q';
}

printf("s = %s\n", s);
```

```c
// C
void insert(char * m, char * s, int n) {
    int memcount = strlen(m+n+1)+1;
    memmove(m+strlen(s), m+n+1, memcount);
    memmove(m+strlen(s), s, strlen(s));
}
char cstr1[20] = "hello c";
char cstr2[20] = "hello c2";
insert(cstr1, cstr2, strlen(cstr2));

cout << cstr1;

// C++
std::string str="to be question";
std::string str2="the ";
std::string str3="or not to be";
std::string::iterator it;

// used in the same order as described above:
str.insert(6,str2);                 // to be (the )question
str.insert(6,str3,3,4);             // to be (not )the question
str.insert(10,"that is cool",8);    // to be not (that is )the question
str.insert(10,"to be ");            // to be not (to be )that is the question
str.insert(15,1,':');               // to be not to be(:) that is the question
it = str.insert(str.begin()+5,','); // to be(,) not to be: that is the question
str.insert (str.end(),3,'.');       // to be, not to be: that is the question(...)
str.insert (it+2,str3.begin(),str3.begin()+3); // (or )
```

---

### 문자열 비교

```c
// C
char cstr1[20] = "hello c";
char cstr2[20] = "hello c2";
if(strcmp(cstr1, cstr2) == 0)
{
    // 같음
}
if(strcmp(cstr1, cstr2) > 0)
{
    // 사전상의 순서 비교
}

// C++
std::string cppstr1 = "hello cpp";
std::string cppstr2 = "hello cpp2";
if(cppstr1 == cppstr2)
{
    // 같음
}
if(cppstr1 > cppstr2)
{
    // 사전상의 순서가 뒤
}
// Or
if(cppstr1.compare(cppstr2) == 0)
{
    // 같음
}
if(cppstr1.compare(cppstr2) < 0)
{
    // 사전상의 순서가 앞
}
```

---

### 문자 교체

```c
// C

// C++

```

---

### 문자열 교체

```c
// C

// C++

```

---

### 문자열 파싱

```c
// C
char cstr[30] = "The Little Prince";
char * ptr = strtok(cstr, " ");

while(ptr != NULL) {
    printf("%s\n", ptr);
    ptr = strtok(NULL, " ");
}

// C++
std::string cppstr1 = "hello cpp";
std::string cppresult = cppstr1.substr(0, cppstr.find(' '));    // hello
```

---

### sstream에 관하여

```c
#include <string>       // for std::string
#include <sstream>      // for std::stringstream
#include <iostream>     // for cout

std::stringstream ss;

ss << 100 << ' ' << 200;

int foo, bar;
ss >> foo >> bar;

std::cout << "foo : " << foo << '\n';        // foo : 100
std::cout << "bar : " << bar << '\n';        // bar : 200

// ...

ss.str("Example string");
std::string cppstr = ss.str();
std::cout << cppstr << '\n';
```

---

### 추가

