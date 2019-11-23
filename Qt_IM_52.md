* [Github](https://github.com/GoodayTH/Qt_Core_IM/tree/master/Qt_Core_IM_52)

---

```cpp
// main.cpp
#include <QtCore/QCoreApplication>

#include <qdebug.h>

#include "test.h"

void pointerTest(QObject* o) {
	qInfo() << o;
}

void referenceTest(QObject& o) {
	qInfo() << &o;
}

void copyTest(QObject o) {
	qInfo() << &o;
}

int main(int argc, char *argv[])
{
	QCoreApplication a(argc, argv);

	test t;

	pointerTest(&t);
	referenceTest(t);
	copyTest(t);			// Error : Copy Error

	return a.exec();
}
```

```cpp
// test.h
#pragma once

#include <QObject>

class test : public QObject
{
	Q_OBJECT
	Q_DISABLE_COPY(test)

public:
	explicit test(QObject *parent = nullptr);
	~test();

signals:

public slots:

};
```

![이미지](Qt_IM_52_Image.png)