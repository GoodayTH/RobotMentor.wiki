* [Github](https://github.com/GoodayTH/Qt_Core_IM_2)

---

> 아래와 같이 `QPointer`를 사용할 수 있다는 말 같은데
>
> 어떤 장점이 있는지는 잘...
>
> 굳이 찾자면 delete를 선언된 Object에서 해줘야 한다정도?

```cpp
// main.cpp
#include <QtCore/QCoreApplication>

#include <qdebug.h>
#include <qpointer.h>

#include "test.h"

int main(int argc, char *argv[])
{
	QCoreApplication a(argc, argv);

	QObject* obj = new QObject(nullptr);
	obj->setObjectName("My Object");

	QPointer<QObject> p(obj);
	test t;
	t.widget = p;
	t.useWidget();

	if (p.data()) qInfo() << p.data();

	delete obj;

	t.useWidget();

	return a.exec();
}
```

```cpp
// test.h
#pragma once
#include <qobject.h>
#include <qdebug.h>
#include <qpointer.h>

class test : public QObject
{
	Q_OBJECT

public:
	explicit test(QObject * parent = nullptr);

	QPointer<QObject> widget;

	void useWidget();

signals:

public slots:

};
```

```cpp
// test.cpp
#include "test.h"


test::test(QObject* parent) : QObject(parent)
{

};

void test::useWidget()
{
	// see if there is a pointer!

	if (!widget.data()) {
		qInfo() << "No pointer!!";
		return;
	}

	qInfo() << "Widget : " << widget.data();

	// Access the pointer
	widget.data()->setObjectName("used Widget!");
}
```

![이미지](Qt_IM_2_Image_01.png)