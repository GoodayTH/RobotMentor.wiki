## 목차

* [C string <-> C++ Sting](#C-string-<->-C++-Sting) : `std::string(const char *)`, `string.c_str()`
* [문자열 복사](#문자열-복사) : `(c) strcpy`
* [문자 검색](#문자-검색) : `(c) memchr`, `(cpp) string.find()`
* [문자열 검색](#문자열-검색) : `(c) strstr`, `(cpp) string.find()`
* [시작/끝 문자 추가](#시작/끝-문자-추가) : `(c) strncat`
* [중간 문자 추가](#중간-문자-추가) : `(c) memmove`, `(cpp) string.insert()`
* [문자열 비교](#문자열-비교) : `(c) strcmp`, `(cpp) string.compare()`
* [문자 교체](#문자-교체) : 함수로 구현함
* [문자열 파싱](#문자열-파싱) : `(c) strtok`, `(cpp) string.substr()`

## 추가사항

* [sstream](#sstream에-관하여)
* [mem 함수](#mem-function) : memchr, memcmp, memcpy, memmove, memset
* [str 함수](#str-function) : 많아서 몇가지만 정리

---

### C / C++ Style

* C - `char *`
* C++ = `std::string`

```c
// include 공통사항
#include <stdio.h>      // for printf ...
#include <iostream>     // for cout ...
#include <string.h>     // for std::string ...
```

#### C string <-> C++ Sting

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

if(result_char != NULL) {
  cout << result_char;
}
else {
  cout << "Can't find";
}

// den Diary

// C++
char * search_str = "hello";
std::string cppstr = "hello cpp";
std::size_t found = cppstr.find(search_str);
if(found != string::npos) {
    // world!라는 문자열을 찾았을 경우
}
else {
  cout << Can't find";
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

#### 시작/끝 문자 추가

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

#### 중간 문자 추가

```c
// C - 문자삽입
#include <string.h>

char cstr[100] = "1234567890";
char findc = '5';
char *result_cstr;
int n;

if (result_cstr = index(cstr,findc)) {
    n = strlen(result_cstr + 1) + 1;
    memmove(result_cstr + 2, result_cstr + 1, n);
    *(result_cstr+1) = 'a';
}

printf("cstr = %s\n", cstr);
// 12345a67890
```

```c
// C
void insert(char * m, char * s, int n) {
    memmove(m+n+strlen(s), m+n+1, strlen(s));
    memmove(m+n, s, strlen(s));
}
char cstr1[20] = "hello c";
char cstr2[20] = "hello c2";
insert(cstr1, cstr2, 5);

cout << cstr1;
// hellohello c2c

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
    // 다름, 사전상 아래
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
#include <string.h>

char cstr[100] = "12345e67890";
char findc = 'e';
char *result_cstr;

if (result_cstr = index(cstr,findc)) {
    *result_cstr = ' ';
}

printf("cstr = %s\n", cstr);
// 12345 67890

// C++
string replaceAll(const string &str, const string& pattern, const string &replace) {
    string result = str;
    string::size_type pos = 0;
    string::size_type offset = 0;

    while(pos = result.find(pattern, offset)!=string::npos) {
        result.replace(result.begin() + pos, result.begin() + pos + pattern.size(), replace);
        offset = pos + replace.size();
    }

    return result;
}

cout << replaceAll("aaabbbaaa", "aaa", "1");
// 1bbb1
```

### 문자열 교체

```c
// C
char *replaceAll(char *s, const char *olds, const char *news) {
  char *result, *sr;
  size_t i, count = 0;
  size_t oldlen = strlen(olds); if (oldlen < 1) return s;
  size_t newlen = strlen(news);


  if (newlen != oldlen) {
    for (i = 0; s[i] != '\0';) {
      if (memcmp(&s[i], olds, oldlen) == 0) count++, i += oldlen;
      else i++;
    }
  } else i = strlen(s);


  result = (char *) malloc(i + 1 + count * (newlen - oldlen));
  if (result == NULL) return NULL;


  sr = result;
  while (*s) {
    if (memcmp(s, olds, oldlen) == 0) {
      memcpy(sr, news, newlen);
      sr += newlen;
      s  += oldlen;
    } else *sr++ = *s++;
  }
  *sr = '\0';

  return result;
}
char s[] = "봉숭아 학당! 봉숭아 학당! 봉숭아 학당! 봉숭아 학당!";
char *s2;

printf("원본: %s\n", s);

s2 = replaceAll(s, "봉숭아", "맹구");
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
// Or
string s = "C++ is an impressive language";
string::size_type pos = s.find_first_of(" .");

while(pos != string::npos) {
  pos = s.find_first_of(" .", pos + 1);
}
```

```c
// C++
#include <iostream>
#include <string>
#include <sstream>
using namespace std;
 
int main() {
	// your code goes here
	string s = "1 2 3 4 5";
	istringstream iss(s);
 
	do
	{
		string sub;
		iss >> sub;
		cout << sub << endl;
	} while(iss);
 
	return 0;
}
```

> * [참고사이트](https://hashcode.co.kr/questions/87/%EC%8A%A4%ED%8A%B8%EB%A7%81-%EA%B3%B5%EB%B0%B1%EC%9C%BC%EB%A1%9C-split-%ED%95%98%EA%B8%B0) 

```c
// C++
void LetterCount(string str) { 

  // code goes here   
  string str2;
  for(int i=0;i<str.length();i++)
  {
    // 알파벳과 공백을 제외한 문제 제거
    if(isalpha(str[i])||str[i]==' ')
    {
      str2.append(str.substr(i,1));
    }
  }
  char* ch = (char*)str2.c_str();
  int repeats = 1;
  for(const char* pch=strtok(ch," ");pch;pch=strtok(NULL," "))
  {
    // do anything
    // pch에 파싱된 문자 순차적 출력
  }    
}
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

### mem function

> * [참고사이트](http://www.cplusplus.com/reference/cstring/memchr/)

* `memchr` : 메모리에 해당 캐릭터가 있는지 확인

```c
/* memchr example */
#include <stdio.h>
#include <string.h>

int main ()
{
  char * pch;
  char str[] = "Example string";
  pch = (char*) memchr (str, 'p', strlen(str));
  if (pch!=NULL)
    printf ("'p' found at position %d.\n", pch-str+1);
  else
    printf ("'p' not found.\n");
  return 0;
}
```

> `'p' found at position 5.`

* `memcmp` : 문자열을 비교

```c
/* memcmp example */
#include <stdio.h>
#include <string.h>

int main ()
{
  char buffer1[] = "DWgaOtP12df0";
  char buffer2[] = "DWGAOTP12DF0";

  int n;

  n=memcmp ( buffer1, buffer2, sizeof(buffer1) );

  if (n>0) printf ("'%s' is greater than '%s'.\n",buffer1,buffer2);
  else if (n<0) printf ("'%s' is less than '%s'.\n",buffer1,buffer2);
  else printf ("'%s' is the same as '%s'.\n",buffer1,buffer2);

  return 0;
}
```

> `'DWgaOtP12df0' is greater than 'DWGAOTP12DF0'.`

* `memcpy` : 메모리복사
* `memmove` : 메모리잘라내기
* `memset` : 특정 값으로 메모리 세팅

```c
/* memset example */
#include <stdio.h>
#include <string.h>

int main ()
{
  char str[] = "almost every programmer should know memset!";
  memset (str,'-',6);
  puts (str);
  return 0;
}
```

> `------ every programmer should know memset!`

---

### str function

* `strcat` : 뒤로 스트링 복사

```c
/* strcat example */
#include <stdio.h>
#include <string.h>

int main ()
{
  char str[80];
  strcpy (str,"these ");
  strcat (str,"strings ");
  strcat (str,"are ");
  strcat (str,"concatenated.");
  puts (str);
  return 0;
}
```

> `these strings are concatenated.`

* `strchr` : 특정 문자 검색

```c
/* strchr example */
#include <stdio.h>
#include <string.h>

int main ()
{
  char str[] = "This is a sample string";
  char * pch;
  printf ("Looking for the 's' character in \"%s\"...\n",str);
  pch=strchr(str,'s');
  while (pch!=NULL)
  {
    printf ("found at %d\n",pch-str+1);
    pch=strchr(pch+1,'s');
  }
  return 0;
}
```

> ```
> Looking for the 's' character in "This is a sample string"...
> found at 4
> found at 7
> found at 11
> found at 18
> ```

* `strcmp` : 문자열 비교

```c
#include <stdio.h>
#include <string.h>

int main ()
{
  char key[] = "apple";
  char buffer[80];
  do {
     printf ("Guess my favorite fruit? ");
     fflush (stdout);
     scanf ("%79s",buffer);
  } while (strcmp (key,buffer) != 0);
  puts ("Correct answer!");
  return 0;
}
```

> ```
> Guess my favourite fruit? orange
> Guess my favourite fruit? apple
> Correct answer!
> ```

* `strcpy` : 스트링 복사

```c
/* strcpy example */
#include <stdio.h>
#include <string.h>

int main ()
{
  char str1[]="Sample string";
  char str2[40];
  char str3[40];
  strcpy (str2,str1);
  strcpy (str3,"copy successful");
  printf ("str1: %s\nstr2: %s\nstr3: %s\n",str1,str2,str3);
  return 0;
}
```

> ```
> str1: Sample string
> str2: Sample string
> str3: copy successful
> ```

