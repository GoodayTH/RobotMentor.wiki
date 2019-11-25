* [Github](https://github.com/GoodayTH/Qt_Core_AD/tree/master/Qt_Core_AD_1)

---

```cpp
#include <QtCore/QCoreApplication>

#include <qdebug.h>
#include <qthread.h>
#include <qdatetime.h>

int main(int argc, char *argv[])
{
	QCoreApplication a(argc, argv);

	qInfo() << "App Thread: " << a.thread();

	return a.exec();
}
```

![이미지](Qt_Core_AD_1_Image.png)

---

```cpp
#include <QtCore/QCoreApplication>

#include <qdebug.h>
#include <qthread.h>
#include <qdatetime.h>

int main(int argc, char *argv[])
{
	QCoreApplication a(argc, argv);

	qInfo() << "App Thread: " << a.thread();
	qInfo() << "Current Thread: " << QThread::currentThread();

	Q_ASSERT(a.thread() == QThread::currentThread());

	return a.exec();
}
```

![이미지](Qt_Core_AD_1_Image2.png)

> 같은 이유가 뭔가?
>
> 현재 thread가 하나기에 App thread = current thread가 된다.

---

```cpp
#include <QtCore/QCoreApplication>

#include <qdebug.h>
#include <qthread.h>
#include <qdatetime.h>

int main(int argc, char *argv[])
{
	QCoreApplication a(argc, argv);

	qInfo() << "App Thread: " << a.thread();
	qInfo() << "Current Thread: " << QThread::currentThread();

	Q_ASSERT(a.thread() == QThread::currentThread());

	qInfo() << "Running: " << QThread::currentThread()->isRunning();
	qInfo() << "LoopLevel: " << QThread::currentThread()->loopLevel();
	qInfo() << "StackSize: " << QThread::currentThread()->stackSize();

	return a.exec();
}
```

![이미지](Qt_Core_AD_1_Image3.png)

---

```cpp
#include <QtCore/QCoreApplication>

#include <qdebug.h>
#include <qthread.h>
#include <qdatetime.h>

int main(int argc, char *argv[])
{
	QCoreApplication a(argc, argv);

	qInfo() << "App Thread: " << a.thread();
	qInfo() << "Current Thread: " << QThread::currentThread();

	Q_ASSERT(a.thread() == QThread::currentThread());

	qInfo() << "Running: " << QThread::currentThread()->isRunning();
	qInfo() << "LoopLevel: " << QThread::currentThread()->loopLevel();
	qInfo() << "StackSize: " << QThread::currentThread()->stackSize();
	qInfo() << "Finished: " << QThread::currentThread()->isFinished();
	qInfo() << "Before: " << QDateTime::currentDateTime().toString();

	QThread::sleep(5);
	qInfo() << "After: " << QDateTime::currentDateTime().toString();

	return a.exec();
}
```

![이미지](Qt_Core_AD_1_Image4.png)