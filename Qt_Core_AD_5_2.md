* [Github](https://github.com/GoodayTH/Qt_Core_AD/tree/master/Qt_Core_AD_5_2)

---

> 결론부터 말하면 호출의 순서는
>
> 1. `void initTestCase();`
>
> 2. 각 함수마다 시작 - `void init();`
>
> 3. 각 함수마다 종료 - `void cleanup();`
>
> 4. 각 함수 실행
>
> 5. `void cleanupTestCase();`
>
> 위 순으로 실행된다. 자세한건 아래의 그림파일을 보면 된다.

```cpp
#include <QtCore/QCoreApplication>

#include <qdebug.h>
#include <qtest.h>

#include "Dog.h"

int main(int argc, char *argv[])
{
	QCoreApplication a(argc, argv);

	Dog g;

	QTest::qExec(&g);

	return a.exec();
}
```

```cpp
#pragma once

#include <QObject>
#include <qdebug.h>

class Dog : public QObject
{
	Q_OBJECT

public:
	explicit Dog(QObject *parent = nullptr);
	~Dog();

signals:

public slots:

private slots:
	// Called before the first test
	void initTestCase();
	
	// Called before each test
	void init();

	// Called after each test
	void cleanup();

	// Called after the last test
	void cleanupTestCase();

	// Our custom slots to be tested
	void bark();

	// Another custom slot to test
	void rollover();
};
```

```cpp
#include "Dog.h"

Dog::Dog(QObject *parent)
	: QObject(parent)
{
	qInfo() << "Constructor";
}

Dog::~Dog()
{
}


void Dog::initTestCase()
{
	qInfo() << "initTestCase";
}

void Dog::init()
{
	qInfo() << "init";
}

void Dog::cleanup()
{
	qInfo() << "cleanup";
}

void Dog::cleanupTestCase()
{
	qInfo() << "cleanupTestCase";
}

void Dog::bark()
{
	qInfo() << "bark";
}

void Dog::rollover()
{
	qInfo() << "rollover";
}
```

![이미지](Qt_Core_AD_5_2_Image.png)