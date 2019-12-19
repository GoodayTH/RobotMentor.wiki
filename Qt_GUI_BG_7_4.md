### 예제

> 다음과 같이 간단하게 만든 다이얼로그에 리소스를 하나 추가해본다.

![](Qt_GUI_BG_7_4_Image_01.png)

> 해당 프로젝트에 style이라는 폴더를 생성 후 style.css파일을 생성한다.

![](Qt_GUI_BG_7_4_Image_02.png)

> 이후 *.qrc에서 Style.css를 불러온다.

![](Qt_GUI_BG_7_4_Image_03.png)

> 아래 코드와 같이 *.css를 읽어온다.

```cpp
#include "QtGuiApplication3.h"
#include <QtWidgets/QApplication>
#include <qfile.h>
#include <qtextstream.h>
#include <qdebug.h>

QString readTextFile(QString path)
{
	QFile file(path);

	if (file.open(QIODevice::ReadOnly | QIODevice::Text))
	{
		QTextStream in(&file);
		return in.readAll();
	}

	return "";
}

int main(int argc, char *argv[])
{
	QApplication a(argc, argv);

	QString css = readTextFile("./Style/style.css");

	if (css.length() > 0)
	{
		a.setStyleSheet(css);
	}
	else {
		qDebug() << "Error to Read";
	}

	QtGuiApplication3 w;
	w.show();
	return a.exec();
}
```

```css
QPushButton {
	color : white;
	background-color : red;
}

QPushButton[text="OK"] {
	color : blue;
	background-color : orange;
}

QPushButton#cancel_Button {
	color : black;
	background-color : white;
}
```

![](Qt_GUI_BG_7_4_Image_04.png)