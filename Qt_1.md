![이미지](Qt_1_Image_1.png)

> Qt Console Application 생성

```cpp
#include <QtCore/QCoreApplication>

int main(int argc, char *argv[])
{
	QCoreApplication a(argc, argv);

	return a.exec();
}
```

> 소스내부는 위와 같다.

![이미지](Qt_1_Image_2.png)

> 참고로 QCoreApplication은 QtGUI의 Base Class이다.