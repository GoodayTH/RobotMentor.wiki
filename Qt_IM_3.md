* [Github](https://github.com/GoodayTH/Qt_Core_IM_3)

---

> `QScopedPointer`를 아래와 같이 사용할 수 있다.
>
> C++11의 스마트 포인터와 같은 역할이네..

```cpp
// main.cpp
#include <QtCore/QCoreApplication>

// The QScopedPointer class stores a pointer to a dynamically allocated object,
// and deletes it upon destruction!!!

#include <qdebug.h>
#include <qscopedpointer.h>

#include "test.h"

void useit(test* obj) {
	if (!obj) return;

	qInfo() << "Using" << obj;
}

void doStuff() {
	//test* t = new test();			// dangling(달랑달랑) pointer!!!
	QScopedPointer<test> mypointer(new test());

	//이렇게 포인터를 넣을 수 있다.
	useit(mypointer.data());		

	// pointer is automatically deleted!!
}

int main(int argc, char *argv[])
{
	QCoreApplication a(argc, argv);

	for (int i = 0; i < 100; i++) {
		doStuff();
	}

	return a.exec();
}
```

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
	~test();

signals:

public slots:
};
```

```cpp
// test.cpp
#include "test.h"

#include <qdebug.h>

test::test(QObject* parent) : QObject(parent)
{
	qInfo() << "test class Created!" << endl;
}

test::~test()
{
	qInfo() << "test class destructed!" << endl;
}
```

![이미지](Qt_IM_3_Image_01.png)