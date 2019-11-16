> 우선 Console Application으로 프로젝트 생성
>
> 이후 test라는 클래스를 생성 후
>
> 부모 클래스로 QObject 중 어떠한 것을 줄경우
>
> 부모클래스가 종료 될 경우 그 자녀 클래스들은 같이 소멸 될 것이가?
>
> 말이 어려운데 아래 코드를 보면 쉽다.

---

```cpp
// test.h
#pragma once

#include <qobject.h>
#include <qdebug.h>

class test : public QObject
{
	Q_OBJECT
public:
	explicit test(QObject* parent = nullptr);
	virtual ~test();

	void makeChild(QString name);

signals:
public slots:
};
```

```cpp
// test.cpp
#include "test.h"

test::test(QObject* parent) : QObject(parent)
{
	qInfo() << this << "Constructed";
}

test::~test()
{
	qInfo() << this << "Deconstructed";
}

void test::makeChild(QString name)
{
	test* child = new test(this);
	child->setObjectName(name);
}
```

---

> 아래코드는 `QCoreApplication a(argc, argv);`을 test의 부모 클래스로 선언하였고
>
> `test* p`를 별도로 delete하지 않아도 메모리 소멸이 되는지 확인한다.

```cpp
#include <QtCore/QCoreApplication>
#include "test.h"

int main(int argc, char *argv[])
{
	QCoreApplication a(argc, argv);
	
	test* p = new test(&a);

	p->setObjectName("parent");

	for (int i = 0; i < 5; i++) {
		p->makeChild(QString::number(i));
	}

	return a.exec();
}
```

![이미지](Qt_IM_1_Image_01.png)

> 생성까지는 됐지만 소멸은 안됨

---

> 아래처럼 해본다면 어떨까??

```cpp
int main(int argc, char *argv[])
{
	QCoreApplication a(argc, argv);

	test* p = new test(nullptr);

	p->setObjectName("parent");

	for (int i = 0; i < 5; i++) {
		p->makeChild(QString::number(i));
	}

	delete p;

	return a.exec();
}
```

![이미지](Qt_IM_1_Image_02.png)

> 소멸까지 완료! 
>
> 정리하자면 `QCoreApplication a(argc, argv);`는 자녀클래스의 소멸자까지 호출해주지 않는다.