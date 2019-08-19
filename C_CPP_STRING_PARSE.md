### C / C++ Style

* C - `char *`
* C++ = `std::string`

#### C to C++ (char * to string ) OR C++ to C (string to char *)

```c
// C to C++
const char * cstr = "hello c";
std::string cppstr;
cppstr = std::string(cstr);

// C++ to C
std::string cppstr = "hello cpp";
char * cstr;
cstr = cppstr.c_str();
```

#### 문자열 복사

```c
// C
char firstName[20] = "Kim";
char fullName[20];
strcpy(fullName, firstName);

// C++
std::string firstName = "Kim";
std::string fullName;
fullName = firstName;
```

---

### 문자 검색

```c
// C

// C++
char search_char = 'h';
std::string cppstr = "hello cpp";
for(int i = 0; i < cppstr.size(); i++){
    if(cppstr.at(i) == search_char)
    {
        // 찾음
    }
}
```

#### 개행문자 검색

---

### 문자열 검색

```c
// C

// C++
char * search_str = "hello";
std::string cppstr = "hello cpp";
if(cppstr.find(search_str) != string::npos) {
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

// C++
std::string cppstr1 = "hello cpp";
std::string cppstr2 = "hello cpp2";
cppstr1 += cppstr2;
// Or
cppstr1.append(cppstr2);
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

// C++
std::string cppstr1 = "hello cpp";
std::string cppstr2 = "hello cpp2";
std::string cppresult;
cppresult = cppstr1 + " " + cppstr2;
```

#### 중간

```c
// C

// C++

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

### sstream에 관하여

```c
// C

// C++

```