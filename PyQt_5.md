* [유투부1](https://www.youtube.com/watch?v=_GjJpP3FKHo&list=PLh665u8WZRR1d1hhLuZQThLhZbaOE5Whf&index=5)
* [유투부2](https://www.youtube.com/watch?v=QWRl5p8-mf0&list=PLh665u8WZRR1d1hhLuZQThLhZbaOE5Whf&index=6)
* [소스코드](https://github.com/GoodayTH/PyQt5)

---

<img src="PyQt_5_1.png" width="50%" height="50%">

```python
# -*- coding: utf-8 -*-

import sys

import PyQt5
from PyQt5.QtGui import *
from PyQt5.QtCore import *
from PyQt5.QtWidgets import *
from PyQt5 import uic

CalUI = '../_uiFiles/calculator.ui'

class MainDialog(QDialog):
    def __init__(self):
        QDialog.__init__(self, None)
        uic.loadUi(CalUI, self)

        self.num_pushButton_1.clicked.connect(lambda state, button = self.num_pushButton_1 : self.NumClicked(state, button))
        self.num_pushButton_2.clicked.connect(lambda state, button = self.num_pushButton_2 : self.NumClicked(state, button))

    def NumClicked(self, state, button):
        exist_line_text = self.q_lineEdit.text()
        now_num_text = button.text()
        self.q_lineEdit.setText(exist_line_text + now_num_text)

app = QApplication(sys.argv)
main_dialog = MainDialog()
main_dialog.show()
app.exec_()
```