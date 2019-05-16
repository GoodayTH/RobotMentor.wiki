ROS Qt IDE 설치
===

### Qt Creator 설치

* [홈페이지](https://www.qt.io/) : Download -> Open Source -> `QtCreator설치`

> 더 필요한 부분이 있다면 선택 후 설치해도 됨.

![이미지](indigoQT_image3.png)

> 빌드를위해서 아래도 설치

```s
$ sudo apt-get install ros-indigo-qt-create
$ sudo apt-get install ros-indigo-qt-build
# 버전에 따라 
$ sudo apt-get install ros-kinetic-qt-create
$ sudo apt-get install ros-kinetic-qt-build
```

---

### test build

```s
$ cd ~/catkin_ws/src
$ catkin_create_qt_pkg <패키지명>
$ cm
```

---

### Run


```s
$ rosrun <패키지명> <패키지명>
```

### 빌드가 되지 않는다면?

다음을 추가한 후 빌드해보자.

```c
// qnode.cpp
#ifndef Q_MOC_RUN
#include <ros/ros.h>
#include <string>
#include <QThread>
#include <QStringListModel>
#endif

// main_window.hpp
#ifndef Q_MOC_RUN
#include <QtGui/QMainWindow>
#include "ui_main_window.h"
#include "qnode.hpp"
#endif
```

---

> 여기서 끝이 아니다 ... 여기까지 설치하면 Qt IDE에서 Break Point가 잡히지 않는다.

### ros qtc plugin install

* [홈페이지](https://ros-qtc-plugin.readthedocs.io/en/latest/_source/How-to-Install-Users.html)에서 ROS Qt Creator Plug-in을 다운로드한다.

> 자신의 ROS버전에 맞는 ros qtc를 다운로드 하도록 하자<br>
> 참고) 테스트 환경에 따라 다른지는 모르나, Virtual Machine Ubuntu 14.04.05에서는 Online Install이 안됨. 참고할 것<br>

* 마지막으로 아래 작업을 꼭 해야함!! 꼭!꼭! 안하면 디버깅 안됨!!!

```s
$ sudo gedit /etc/rc.local
# 다음을 추가
$ echo 0 | tee /proc/sys/kernel/yama/ptrace_scope
# 리붓
```

---

### 디버깅해보기

![이미지1](QtDebug_image_01.png)

브레이크 포인트를 잡고,

Debug -> Start Debugging -> Attatch to UnStarted Application에 바이너리를 연결

> 참고 바이너리는 devel\lib\에 위치한다.<br>
> 주의 할 점은 Projects -> Build -> Build Type : Debug로 설정해야 한다는 점!!<br>

![이미지1](QtDebug_image_02.png)

> 주의 2 브레이크 포인트가 시작에는 잡히지 않음 아래 참조

![이미지2](QtDebug_image_03.png)

마지막으로 Projects -> Run -> debug, rosrun을 연결한다.

![이미지3](QtDebug_image_04.png)

> 참고) 테스트용 소스코드는 [Gitlab](https://gitlab.com/rosexamplesbykth/qtc_example)에 업로드 해두었음.

---

### 참고사이트

* [오로카](https://cafe.naver.com/openrt/3043)
* [ros qtc plug in](https://ros-qtc-plugin.readthedocs.io/en/latest/_source/Setup-Qt-Creator-for-ROS.html#setup-ubuntu-to-allow-debugging-ptrace)