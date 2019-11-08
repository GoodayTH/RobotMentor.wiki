### qDebug() 사용하기

```cpp
#include <QtCore/qdebug.h>

qDebug() << "MyDialog constructor called" << endl;
qDebug() << "MyDialog destuctor called" << endl;
```

---

### 라아프 사이클 확인

> main 문이 다음과 같을때

```cpp
int main(int argc, char *argv[])
{
	QApplication app(argc, argv);

	MyDialog* dialog = new MyDialog;

	QObject::connect(dialog, SIGNAL(onKeywordMatched(const QString&)), &app, SLOT(quit()));

	dialog->show();

	return app.exec();
}
```

> `MyDialog* dialog = new MyDialog;`는 언제 삭제되는가? 프로그램이 죽을때??

```cpp
MyDialog::~MyDialog()
{
	qDebug() << "MyDialog destuctor called" << endl;
}
```

> 위와 같이 소멸자에 qDebug를 넣어보면 알지만, 프로그램이 죽을때 소멸자가 같이 호출되지 않는다???
>
> 어떻게 해야할까??

```cpp
MyDialog dialog;
```

> 스텍에 생성하기
>
> 일반적으로 QObject에서 생성한 클래스들은 Heap에 쌓기를 추천한다.

---

### QMyDialog내의 자식들의 라이프사이클은??

> 우선 mydialog에서 사용할 mywidget을 생성한다.

```cpp
#pragma once
#include <qwidget.h>
#include <QtWidgets/QPushButton.h>

class mywidget : public QWidget
{
	Q_OBJECT
public:
	explicit mywidget(QWidget* parent = 0);
	virtual ~mywidget();

	QPushButton* button;
	
signals:

public slots:
};
```

```cpp
#include "mywidget.h"
#include <iostream>
#include <QtCore/qdebug.h>
#include <QtWidgets/qlayout.h>

using namespace std;

mywidget::mywidget(QWidget* parent) : QWidget(parent)
{
	qDebug() << "mywidget constructor called" << endl;
	button = new QPushButton;

	QHBoxLayout* layout = new QHBoxLayout;
	layout->addWidget(button);

	setLayout(layout);
}

mywidget::~mywidget()
{
	qDebug() << "mywidget destructor called" << endl;
}
```

> mydialog에 추가한다.

```cpp
// mydialog.h
class QLineEdit;
class mywidget;

class MyDialog : public QDialog{
	Q_OBJECT
public:
	explicit MyDialog(QDialog* parent = nullptr);
	virtual ~MyDialog();

	QLineEdit* lineEdit;
	mywidget* widget;
```

```cpp
// mydialog.cpp
#include <mywidget.h>
		
using namespace std;

MyDialog::MyDialog(QDialog* parent) : QDialog(parent) {
	qDebug() << "MyDialog constructor called" << endl;
	lineEdit = new QLineEdit;
	widget = new mywidget;

	QObject::connect(lineEdit, SIGNAL(textChanged(const QString&)), this, SLOT(myTextChangd(const QString&)));

	QVBoxLayout* layout = new QVBoxLayout;
	layout->addWidget(lineEdit);
	layout->addWidget(widget);

	setLayout(layout);
}
```

> 이렇게 해서 프로그램을 종료할 경우 mywidget의 소멸자 까지 호출됨을 확인할 수 있다.