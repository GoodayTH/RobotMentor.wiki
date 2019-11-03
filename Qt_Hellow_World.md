### 목차

* [프로젝트 생성](#프로젝트-생성)
* [프로젝트 내부](#프로젝트-내부)

---

### 프로젝트 생성

> 우선 시작이기에 QtCreator를 이용하여 프로젝트를 생성한다.

![이미지](Qt_Hellow_World_Image_01.png)

> New Project 클릭

![이미지](Qt_Hellow_World_Image_02.png)

> 원하는 프로젝트 클릭, 우선은 처음이기에 Widgets을 선택함

![이미지](Qt_Hellow_World_Image_03.png)

> 빌드 시스템 클릭하는 부분이 나오는데, qmake, cmake, Qbs 세 가지가 있다.
>
> 편한 빌드방식을 선택하면 된다.

---

### 프로젝트 내부

```cpp
// main.cpp
#include "widget.h"

#include <QApplication>

int main(int argc, char *argv[])
{
    QApplication a(argc, argv);
    Widget w;
    w.show();
    return a.exec();
}
```

```cpp
// widget.h
#ifndef WIDGET_H
#define WIDGET_H

#include <QWidget>

QT_BEGIN_NAMESPACE
namespace Ui { class Widget; }
QT_END_NAMESPACE

class Widget : public QWidget
{
    Q_OBJECT

public:
    Widget(QWidget *parent = nullptr);
    ~Widget();

private:
    Ui::Widget *ui;
};
#endif // WIDGET_H
```

> 다른건 대충알겠고 Q_OBJECT는??
>
> Qt에서 제공하는 각종 클래스를 사용하기 위해서 사용되는 매크로
>
> Qt를 쓰기위해서 호출한다고 생각하자.