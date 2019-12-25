![](Qt_GUI_BG_4_3_Image.png)

```cpp
#include "QtGuiApplication8.h"

#include <qpushbutton.h>
#include <qmenu.h>
#include <qstatusbar.h>
#include <qaction.h>

QtGuiApplication8::QtGuiApplication8(QWidget *parent)
	: QMainWindow(parent)
{
	ui.setupUi(this);

	// Declare Quit Actions
	QAction* quitAction = new QAction("Quit");
	connect(quitAction, &QAction::triggered, [=]() {
		QApplication::quit();
	});

	// Add central widget
	QPushButton* button = new QPushButton("Hello", this);
	setCentralWidget(button);

	// Add menus
	QMenu * fileMenu = menuBar()->addMenu("File");
	fileMenu->addAction(quitAction);
	menuBar()->addMenu("File2");

	// Add status bar message
	statusBar()->showMessage("Uploading file...", 3000);
	// statusBar()->clearMessage();
}
```

