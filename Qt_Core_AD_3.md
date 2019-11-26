* [Github](https://github.com/GoodayTH/Qt_Core_AD/tree/master/Qt_Core_AD_3)

---

> 단, 아래와 같은 방식으로 QThread를 상속하여 사용하는 것을 추처하지는 않는다.

```cpp
// main.cpp
#include <QtCore/QCoreApplication>

#include <qtimer.h>
#include <qsharedpointer.h>

#include "test.h"

static QSharedPointer<test> sptr;

void timeout()
{
	if (!sptr.isNull()) {
		qInfo() << "Timerout Stopping Thread";
		sptr.data()->quit();
	}
}

int main(int argc, char *argv[])
{
	QCoreApplication a(argc, argv);

	test thread;
	sptr.reset(&thread);
	thread.start();

	QTimer timer;
	timer.singleShot(5000, &timeout);

	return a.exec();
}
```

```cpp
// test.h
#pragma once

#include <QObject>
#include <qdebug.h>
#include <qthread.h>

class test : public QThread
{
	Q_OBJECT

public:
	explicit test(QObject *parent = nullptr);
	~test();

signals:

public slots:
	void quit();

protected:
	void run();

private:
	bool ok;

};
```

```cpp
// test.cpp
#include "test.h"

test::test(QObject *parent)
	: QThread(parent)
{
}

test::~test()
{
}

void test::quit()
{
	ok = false;
	QThread::quit();
}


void test::run()
{
	ok = true;
	for (int i = 0; i < 1000; i++)
	{
		qInfo() << i;
		this->sleep(1);
		// this is bad because now code become unpredictable
		// control can come from anywhere

		if (!ok) break;
	}

	qInfo() << "Finished";
}
```

![이미지](Qt_Core_AD_3_Image.png)