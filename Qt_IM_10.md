* [Github](https://github.com/GoodayTH/Qt_Core_IM_10)

---

> `QSettings`를 이용해 ini파일 혹은 레지스트리 등록하는 방법

```cpp
#include <QtCore/QCoreApplication>

#include <qdebug.h>
#include <qsettings.h>

int main(int argc, char *argv[])
{
	QCoreApplication a(argc, argv);

	QCoreApplication::setOrganizationName("voidrealms");
	QCoreApplication::setOrganizationDomain("VoidRealms.com");
	QCoreApplication::setApplicationName("Tester");

	QSettings settings(QCoreApplication::organizationName(), QCoreApplication::applicationName());

	// Save the setting
	// Unix의 경우 파일로
	// Windows에 경의 레지스터로 저장
	settings.setValue("test", 123);

	// Read the setting back
	qInfo() << settings.value("test").toString();
	qInfo() << settings.value("test").toInt();

	return a.exec();
}
```

![이미지](Qt_IM_10_Image_01.png)

> 만약 위 코드를 한 번 실행했다면
>
> `settings.setValue("test", 123);`를 주석처리하더라도 같은 결과를 얻을 수 있다.
>
> 레지스트리 or 파일에 저장이 되었기 때문!