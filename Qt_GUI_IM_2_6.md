> child가 제일 먼저 호출되고 그 이후 parent event 순으로 호출 됨.

```cpp
// main widget
#include "widget.h"
#include "ui_widget.h"
#include "childbutton.h"
#include "childlineedit.h"
#include <QDebug>

Widget::Widget(QWidget *parent) :
    QWidget(parent),
    ui(new Ui::Widget)
{
    ui->setupUi(this);

    ChildButton * button = new ChildButton(this);
    button->setText("Child Button");
    connect(button,&ChildButton::clicked,[=](){
        qDebug() << "Button clicked";

    });

    ChildLineEdit * lineEdit = new ChildLineEdit(this);

    ui->verticalLayout->addWidget(button);
    ui->verticalLayout->addWidget(lineEdit);
}

Widget::~Widget()
{
    delete ui;
}
```

```cpp
// ChildButton.cpp
#include "childbutton.h"
#include <QDebug>

ChildButton::ChildButton(QWidget *parent) : ParentButton(parent)
{

}

void ChildButton::mousePressEvent(QMouseEvent *event)
{
    qDebug() << "ChildButton mousePressEvent called";
    ParentButton::mousePressEvent(event);
}
```

```cpp
// ParentButton.cpp
#include "parentbutton.h"
#include <QDebug>

ParentButton::ParentButton(QWidget *parent) : QPushButton(parent)
{

}

void ParentButton::mousePressEvent(QMouseEvent *event)
{
    qDebug() << "ParentButton mousePressEvent Called";
    QPushButton::mousePressEvent(event);
}
```

---

### 메시지를 어디까지 처리할 것인가?

> `ParentLineEdit::keyPressEvent(event);`가 없다면 parent로 흘러가지 않는다.

```cpp
// ChildLineEdit.cpp
#include "childlineedit.h"
#include <QDebug>
#include <QKeyEvent>

ChildLineEdit::ChildLineEdit(QWidget *parent) : ParentLineEdit(parent)
{

}

void ChildLineEdit::keyPressEvent(QKeyEvent *event)
{
    //    qDebug() << "ChildLineEdit keyPressEvent";
    //    ParentLineEdit::keyPressEvent(event);

    qDebug()  <<" ChildLineEdit Accepted : " << event->isAccepted();

    event->ignore();
    // " ParentLineEdit Accepted : false "가 된다.

    if(event->key() == Qt::Key_Delete){
        qDebug() << "Pressed the Delete Key";
        clear();
    }else{
        ParentLineEdit::keyPressEvent(event);
    }
}
```

```cpp
// ParentLineEdit.cpp
#include "parentlineedit.h"
#include <QDebug>
#include <QKeyEvent>

ParentLineEdit::ParentLineEdit(QWidget *parent) : QLineEdit(parent)
{

}

void ParentLineEdit::keyPressEvent(QKeyEvent *event)
{
    qDebug() << "ParentLineEdit keyPressEvent";
    qDebug()  <<" ParentLineEdit Accepted : " << event->isAccepted();
    QLineEdit::keyPressEvent(event);
}
```