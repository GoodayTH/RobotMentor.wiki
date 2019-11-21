* [Github](https://github.com/GoodayTH/Qt_Core_IM_26)
* [Unicode, UTF8, UTF16](https://brownbears.tistory.com/167)

---

### ASCII vs UTF-8

> 우선 유니코드(Unicode)를 먼저 알아야 한다.
>
> 유니코드는 인코딩의 개념이 아니라 문자열의 매핑이다.
>
> 예를들어 A = U+0041, 가 = U+AC00으로 매핑되어 있다.
>
> 이 매핑 방법 중 몇가지가 UTF-8, UTF-16 ... 등이 있다.

### UTF-8

> ASCII 코드 기반의 매핑 방법 중하나
>
> 영어의 경우 그대로 ASCII 코드를 사용하고
>
> 한글의 경우 3바이트로 매핑이 되었는데 언어에 따라 1~4바이트를 사용하기에 UTF와 같은 매핑 방식을 가변 표기 인코딩 방식이라 한다.
>
> 예를 들어 '가'를 표현하고 싶다면 한글은 3바이트가 할당되었기에 1110xxxx 10xxxxxx 10xxxxxx의 x에 데이터를 넣으면된다.
>
> '가' = U+AC00 = 0xAC00 = 44,032 = 10101100 00000000 을 위 데이터에 순서대로 넣으면 된다.

![이미지](Qt_IM_26_Image_2.png)

---

```cpp
#include <QtCore/QCoreApplication>

#include <qdebug.h>
#include <qfile.h>
#include <qdir.h>
#include <qtextstream.h>
#include <qrandom.h>

/*
UTF-8 is a variable width character encoding capable of encoding all 1,112,064 valid code points in 
Unicode using one to four 8-bits bytes.
The encoding is defined by Unicode standard, and was originally designed by Ken Thopson and Rob Pike.
Called "Unicode"
*/

QString makeData() {
	QString data;

	data.append("Unicode test\r\n");
	for (int i = 0; i < 10; i++) {
		int number = QRandomGenerator::global()->bounded(1112064);
		data.append(number);
	}
	data.append(10);		// \r
	data.append(13);		// \n
	// data.append("\r\n");

	return data;
}

int main(int argc, char *argv[])
{
	QCoreApplication a(argc, argv);

	QString data = makeData();
	QString path = QDir::currentPath() + QDir::separator() + "data.txt";

	QFile file(path);
	if (file.open(QIODevice::WriteOnly)) {
		QTextStream stream(&file);

		stream.setCodec("UTF-8");
		stream << data;
		stream.flush();

		file.close();
	}

	qInfo() << "Done";
	qInfo() << "Unicode:" << data;
	qInfo("");
	qInfo() << "ASCII" << data.toLatin1();

	return a.exec();
}
```

![이미지](Qt_IM_26_Image_1.png)

> Unicode의 경우 삽입한 랜덤넘버를 출력하는 반면
>
> ASCII의 경우 랜덤덤버를 출력하지 못한다.(범위를 벗어나기 때문)