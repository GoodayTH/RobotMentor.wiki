* [Github](https://github.com/GoodayTH/Qt_Core_IM/tree/master/Qt_Core_IM_51)

---

```cpp
// main.cpp
#include <QtCore/QCoreApplication>

#include <qdebug.h>
#include <qmetaobject.h>
#include <qmetatype.h>
#include <qvariant.h>

#include "test.h"


void listClassInfo(QObject* obj) {
	qInfo() << obj->metaObject()->className();

	for (int i = 0; i < obj->metaObject()->classInfoCount(); i++) {
		QMetaClassInfo c = obj->metaObject()->classInfo(i);
		qInfo() << "Property: " << c.name() << " = " << c.value();
	}
}

int main(int argc, char *argv[])
{
	QCoreApplication a(argc, argv);

	test t;
	listClassInfo(&t);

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

	Q_CLASSINFO("Author", "Byran Cairns")
	Q_CLASSINFO("Url", "http://www.voidrealms.com")

public:
	explicit test(QObject *parent = nullptr);
	~test();

signals:

public slots:
};
```

![이미지](Qt_IM_51_Image.png)