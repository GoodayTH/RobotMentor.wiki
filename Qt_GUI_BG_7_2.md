### 목차

* [QPalette](#QPalette)
* [예제 시작 : label에 palette 적용하기](#예제-시작-:-label에-palette-적용하기)

---

### QPalette

Working with Palettes:

* Retrieve(검색) the Palette for the current widget with the `Qwidget::palette()` method
* Modify the parts you want customized
* Reset the palette to the widget using the `QWidget::setPalette()` method

---

### 예제 시작 : label에 palette 적용하기

![](Qt_GUI_BG_7_2_Image_01.png)

> 위와 같은 다이얼로그를 하나 만들어 본다.
>
> 그리고 Palette를 수정해보자.

```cpp
#include "QtGuiApplication1.h"

QtGuiApplication1::QtGuiApplication1(QWidget *parent)
	: QWidget(parent)
{
	ui.setupUi(this);

	// Retrieve the palette for the label
	QPalette palette = ui.label->palette();

	ui.label->setAutoFillBackground(true);

	// Modify the palette with our changes
	palette.setColor(QPalette::Window, Qt::blue);
	palette.setColor(QPalette::WindowText, Qt::red);

	// Reset the palette to the widget
	ui.label->setPalette(palette);
}
```

![](Qt_GUI_BG_7_2_Image_02.png)

