```cpp
#include <QtCore/QCoreApplication>

#include <qdebug.h>

int main(int argc, char *argv[])
{
	QCoreApplication a(argc, argv);

	QString build;

#ifdef QT_DEBUG
	build = "debug";
#else
	build = "release";
#endif

	qInfo() << "Current build" << build;

	return a.exec();
}
```

![이미지](Qt_Core_AD_6_1_Image_1.png)