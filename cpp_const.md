> ```c
> int GetX() const;
> // 해당 책체 안의 어떠한 것도 바꾸지 않겠다.
> ```

---

const
===

## const

const : 상수<br>
const <자료형> <변수명> : 변수를 상수화 한다.<br>
<자료형> const <변수명> : 변수의 주소값을 상수화 한다.<br>
```c
const double PI = 3.14;
PI = 3.14; // Compile Error
```

```c
int n = 10;
const int* pN = &n;
*pN = 20; // Compile Error
```

```c
int n1 = 10;
int n2 = 20;
int* const pN = &n1;
// 주소값을 const화 한다.
*pN = 20;
pN = &n2; // Compile Error
```

```c
// 멤버변수의 상수화
class Student {
  const int id;
  ...

public:
  Student(int _id, int _age, char* _name) {
    id = _id; // Compile Error
```

위의 문제를 해겨할 방안은??<br>

```c
// 멤버변수의 상수화
class Student {
  const int id;
  ...

public:
  Student(int _id, int _age, char* _name) : id(_id), age(_age) {
// 다음과 같은 방법으로 해결가능
```
> ## const 함수
> const <리턴형> <함수명> : 리턴을 상수화<br>
> <리턴형> const <함수명> : <br>
> <리턴형> <함수명> const : 멤버 함수의 상수화(아래참고)<br>
> ### 멤버 함수의 상수화 핵심
> * 함수 내부에서 멤버변수의 값을 변경할 수 없음
> * 이 함수 내에서 상수화 되지 않은 함수의 호출을 허용하지 않음
> * 멤버변수의 포인터의 리턴을 허용하지 않음.
> ```c
> void ShowData() const
> {
>   // 결국 중요한건 내부에서 수정을 금한다. + 상수이외의 사용을 금한다.
>   cout << "이름: " << name << endl;
>   cout << "나이: " << age << endl;
> }
> ```

```c
// Example 1
class Count
{
  int cnt;
public:
  Count() : cnt(0) {}
  int* GetPtr() const {
    return &cnt;  // Compile Error
    // const 멤버가 아닌 멤버를 사용할 수 없다.
  }
  
  void ShowData() const {
    ShowIntro(); // Compile Error
    // 상수화 되지 않은 함수를 호출 할 수 없다.

  void ShowIntro() {
    cout << "현재 count의 값 :" << endl;
```

어떻게 해결하나? <br>

```c
class Count
{
  int cnt;
public:
  Count() : cnt(0) {}
  const int* GetPtr() const {
    return &cnt;  // 상수는 리턴 가능하다.
  }
  
  void ShowData() const {
    ShowIntro(); // 상수 함수는 호출이 가능하다.

  void ShowIntro() const {
    cout << "현재 count의 값 :" << endl;
```

[참고사이트](http://www.parkjonghyuk.net/lecture/program2/chap06.pdf)

---

Advanced C++ const
===

## 변수의 const

` 다음은 C++의 규칙이기에 왜 그런지 고민할 필요가 없음 받아 들일 것 `

```c

int i = 1;

const int *p1 = &i;
// data(i)는 const 
// pointer(p1)은 value

int * const p2 = &i;
// data(i)는 value
// pointer(p1)은 const

const int * const p3 = &i;
// data(i)는 const 
// pointer(p1)은 const

int const * p4 = &i;
// data(i)는 const 
// pointer(p1)은 value

```

좀 더 쉽게 외우기 위해서는 * 왼쪽에 const가 있을 시 data가 const<br>
* 오른쪽에 const가 있을 시 pointer가 const<br>

---

## 함수의 const

```c

// const used with functions
class Dog {
   int age;
   string name;
public:
   Dog() { age = 3; name = "dummy"; }
   
   // const parameters
   // 함수 내부에서 매개변수를 변경하지 않음을 알림
   void setAge(const int& a) { age = a; }

   // 이렇게는 쓰지말자
   // void setAge(int& a) { age = a; }
   

   // Const return value
   const string& getName() {return name;}
   

   // const function
   void printDogName() const { cout << name << "const" << endl; }
   void printDogName() { cout << getName() << " non-const" << endl; }
};

int main() {
   Dog d;
   d.printDogName();
   
   const Dog d2;
   d2.printDogName();
   
}

```

### getter, setter의 사용은 그냥 받아들이는게 정신건강에 좋다.

```c
// setter
void setAge(const int& a) { age = a; }

// 사용하기
object.setAge(77);  // 그냥 밸류를 넣으면 됨.
```

```c
// getter
const string& getName() {return name;}

// 사용하기
string name;
string& c_name;

name = object.getName();
c_name = object.getName();
// 참조형으로 받아도 좋고 밸류로 받아도 복사가 발생.
// 참조형은 수정불가
```

---

## 참고, 함수의 참조형 '&'

```c

// 값을 입력 받아 변경하고 싶다면??
// 아래와 같이 하면된다.
int * Example(int * ptr){
  return ptr+1;
}

// 하지만... 위와 같은 경우만 있는 것이 아니다.
// 값을 받아서 변경할 의지가 없다는걸 코드에서 표현하고 싶다면?(Ex> setter)
void Example(const int &ref){
  //내용내용내용
}

// 위와 같이 const int &를 붙여 줌으로서 해당 함수에서 값을 변경하지 않음을 알려줄 수 있다.

// Cf>
// Const를 없애버릴 시 함수 내부에서 변경이 가능하다.
void Example(int &ref){
  //내용내용내용
}

```

[참고사이트](https://impressprogram.github.io/cpp/2017/02/03/cpp-reference.html)

---

## 참조형 리턴 정리

참조형 리턴함수가 아래와 같이 두 개가 있다고 하자.

```c
int& FuncOne(int &a)
{
   a++;
   return a;
}
```

```c
int FuncTwo(int &a)
{
   a++;
   return a;
}
```

FuncOne : 참조형을 리턴<br>
FuncTwo : 변수를 리턴<br>

```c
int num1;
int num2 = FuncOne(num1);
// num2는 FuncOne에서 리턴해주는 변수를 복사한다.
// num1, num2는 다른 변수가 된다.

int num1;
int &num2 = FuncOne(num1);
// num1과 num2는 같은 변수가 된다. (참조형을 리턴해서 받기에)
```

```c
int num1;
int num2 = FuncTwo(num1);
// 변수 복사가 되며 역시 num1, num2는 다른 변수

int num1;
int &num2 = FuncTwo(num1);
// 컴파일 에러가 발생한다.
// 그런데 int& num2 = num1이런건 되잖아?
// 하지만 안됨 아마 r, l value 문제일 듯
```