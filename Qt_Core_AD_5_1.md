* [Github](https://github.com/GoodayTH/Qt_Core_AD/tree/master/Qt_Core_AD_5_1)
* [참고사이트](https://doc.qt.io/qt-5/qttest-index.html)

---

> 아래는 `QTest::qExec`의 사용법에 대해 설명하고 `QTest::qExec`은 해당 `QObject`의 `private slots`를 테스팅 해준다. 단, 매개변수가 있을경우 테스팅이 불가!

```cpp
// main.cpp
#include <QtCore/QCoreApplication>

#include <qtest.h>

#include "cat.h"


int main(int argc, char *argv[])
{
	QCoreApplication a(argc, argv);

	cat c;
	QTest::qExec(&c);


	return a.exec();
}
```

```cpp
#pragma once

#include <QObject>
#include <qdebug.h>


class cat : public QObject
{
	Q_OBJECT

public:
	explicit cat(QObject *parent = nullptr);
	~cat();

signals:

public slots:
	void test();
	
private slots:
	void meow();
	void sleep();
	void speak(QString value);	// did not call due to param

};
```

```cpp
#include "cat.h"

cat::cat(QObject *parent)
	: QObject(parent)
{
}

cat::~cat()
{
}

void cat::speak(QString value)
{
	qInfo() << "speak" << value;
}


void cat::meow()
{
	qInfo() << "meow";
}

void cat::sleep()
{
	qInfo() << "sleep";
}

void cat::test()
{
	qInfo() << "test";
}
```

![이미지](Qt_Core_AD_5_1_Image.png)