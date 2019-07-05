Virtual Constructor(부제. 다운캐스팅 시에 자녀 클래스에만 구현된 함수가 호출이 될까?)
===

```c

class Dog {

};

class YellowDog : public Dog {

};

void foo(Dog* d) {
    Dog* c = new Dog(*d);
    // 복사 생성자가 호출되어서 c는 Dog이 된다.
}

int main(){
    YellowDog d;
    foo(&d);
}

```

해결책


```c

class Dog {
public:
    virtual Dog* clone() { return (new Dog(*this)); }
};

class YellowDog : public Dog {
public:
    virtual YellowDog* clone() { return (new YellowDog(*this)); }
};

void foo(Dog* d) {
    //Dog* c = new Dog(*d);
    // 복사 생성자가 호출되어서 c는 Dog이 된다.

    Dog* c = d->clone();
    // c는 YellowDog이 된다.
}

int main(){
    YellowDog d;
    foo(&d);
}

```

---

## 실제 구현은 다음과 같이 했음.

```c

// VirtualContructor.cpp : 기본 프로젝트 파일입니다.

#include "stdafx.h"
#include <stdio.h>

class Dog {
public:
	virtual Dog* clone() { return (new Dog(*this)); }
	virtual void printDog() {
		printf("Dog \n");
	}
};

class YellowDog : public Dog {
public:
	virtual YellowDog* clone() { return (new YellowDog(*this)); }

	void printDog() {
		printf("Yellow Dog \n");
	}

	void printOnlyYellowDog() {
		printf("Only YellowDog \n");
	}
};

void foo(Dog* d) {
	//Dog* c = new Dog(*d);
	// 복사 생성자가 호출되어서 c는 Dog이 된다.

	Dog* c = d->clone();
	// c는 YellowDog이 된다.


	c->printDog();
	// Yellow Dog 출력

	//c->printOnlyYellowDog();
	// Compile Error
	
}

using namespace System;

int main(array<System::String ^> ^args)
{
    YellowDog d;
	foo(&d);
    return 0;
}

```