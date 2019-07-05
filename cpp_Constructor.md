Disallow Functions
===

우선 컴파일러가 기본적으로 생성해 주는 Default Constructor는 다음과 같다.

1. Copy constructor
2. Copy Assignment Operator
3. Destructor
4. Default constructor

위 네 개의 Constructor를 막는 방법(컴파일러에 의해 자동생성 됨을 막는 방법.)을 알아보자.

### Default Constructor 막기

```c

class OpenFile{

};

int main() {
    OpenFile f;
}

```

OpenFile이라는 클래스를 생성 후 파일을 열게 하고 싶은데 생성자로 파일의 주소값을 입력하지 않으면 생성이 되지 않게 하고 싶다.<br>

어떻게 해야할까?

```c

class OpenFile{
public:
    OpenFile(string filename) {cout << "Open a file" << filename << endl;}
};

int main() {
    OpenFile f;
    // 컴파일 에러발생
}

```

다음과 같이 처리하면된다. 어떻게 된 것인가???<br>
`답은 명확한 생성자를 명시했기에 기존의 Default Constructor가 생성이 되지 않은 것.` <br>

그렇다면 이것은 되나?

### Copy Constructor 막기

```c

int main() {
    OpenFile f(string("Bo_file"));

    OpenFile f2(f);
    // Copy Constructor는 살아있는가?
    // 아직까진 살아있다. (컴파일 됨.)
}

```

그렇다면 Copy Constructor까지 막고 싶다면??

```c

// 방법1
// C++ 11 이상의 버전에서만 사용가능.
class OpenFile{
public:
    OpenFile(string filename) {cout << "Open a file" << filename << endl;}
    OpenFile(OpenFile& rhs) = delete;
};

int main() {
    OpenFile f(string("Bo_file"));

    OpenFile f2(f);
    // Compile Error
}

```

```c

// 방법2
class OpenFile{
public:
    OpenFile(string filename) {cout << "Open a file" << filename << endl;}

private:
    OpenFile(OpenFile& rhs);
};

int main() {
    OpenFile f(string("Bo_file"));

    OpenFile f2(f);
    // Compile Error
}

```

### Copy Assignment Operator 막기

```c

class OpenFile{
public:
    OpenFile(string filename) {cout << "Open a file" << filename << endl;}

private:
    OpenFile(OpenFile& rhs);
    OpenFile& operator=(const OpenFile& rhs);
    // 동일하게 private에 선언해두면 막을 수 있음.
};

```

### Destructor 막기

```c

class OpenFile{
public:
    OpenFile(string filename) {cout << "Open a file" << filename << endl;}

private:
    OpenFile(OpenFile& rhs);
    ~OpenFile();
    // 역시 private에 선언하면 막을 수 있을까?
    // Comfile Error가 발생!
};

int main() {
    OpenFile f(string("foo"));
}

```

왜 컴파일 에러가 발생하나??<br>
언젠가는 클래스가 죽어야하고 Destructor가 호출되어야 하는데.. private에서는 호출이 불가능하다.

그럼 스스로 죽게 만들면 안되나??

```c

class OpenFile{
public:
    OpenFile(string filename) {cout << "Open a file" << filename << endl;}
    void destroyMe() {delete this};
    // 스스로 죽는 함수 생성
    // 역시나 컴파일 에러 발생 위와 같은 이유...

private:
    OpenFile(OpenFile& rhs);
    ~OpenFile();
};

int main() {
    OpenFile f(string("foo"));
    f.destryoMe();
}

```

어떻게 해야하나??

```c

class OpenFile{
public:
    OpenFile(string filename) {cout << "Open a file" << filename << endl;}
    void destroyMe() {delete this};

private:
    OpenFile(OpenFile& rhs);
    ~OpenFile();
};

int main() {
    OpenFile* f = new OpenFile(string("foo"));
    f->destryoMe();
    // OpenFile을 Stack에 쌓지말고 Heap에 쌓을 경우 가능하다.
    // private에 소멸자가 있을경우 프로그램이 죽어도 소멸자를 호출하지 못하기에 Stack에 쌓을경우 컴파일 에러가 발생하나.
    // Heap에 쌓을 경우 컴파일가능, 단 destroyMe함수를 만들어 줘야겠지?
}

```

언제쓰나?? `오브젝트의 크기가 커서 stack 쌓기 불안한 오브젝트의 경우 소멸자르 private선언함으로써 heap에 쌓는 것을 강제할 수 있다.`



[참고사이트](https://www.youtube.com/watch?v=EL30-a2gblQ&index=6&t=0s&list=PLE28375D4AC946CC3)<br>
[참고사이트2](http://mufflemumble.tistory.com/14)<br>