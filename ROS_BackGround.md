ROS Linux 백그라운드에서 돌리기
===

```s
$ sudo gedit /etc/rc.local
# 아래를 넣자
$ us usvcon -s /bin/bash -c "source /opt/ros/indigo/setup.sh; source /home/user/catkin_ws/devel/setup.sh; rosluanch <Package> <launchfile>.launch"
```

> 단, GUI가 있는 Qt plugin로 생성된 노드의 경우 위와 같은 방법으로 실행이 되지않는다.<br>
>
> 아래의 두 가지 과정이 필요!

1. 코드수정

```c
// qnode.cpp
bool QNode::init() {
    std::string master_url = "http://localhost:11311/"; // ROS CORE IP
    std::string host_url = "localhost";                 // Node IP
    std::map<std::string, std::string> remappings;
    remappings["__master"] = master_url;
    remappings["__hostname"] = host_url;
    ros::init(remappings, "<Packagename>");
}
```

> 다음과 같은 방법으로 rosinit해야 한다.

2. 시작 프로그램 -> *.desktop파일 생성

```s
$ cd ~/.config/autostart
$ gedit *.desktop
```

> 보통 아래와 같이 선언되어있고 실행파일의 PATH만 넣어주면 됨.

```
[Desktop Entry]
Type=Application
Exec=/home/usvcon/catkin_ws/devel/lib/turtlebot3_bringup/turtlebot3_diagnostics
Hidden=false
NoDisplay=false
X-GNOME-Autostart-enabled=true
Name[ko]=new
Name=new
Comment[ko]=test
Comment=test
```

* `PATH=/home/usvcon/catkin_ws/devel/lib/turtlebot3_bringup/` 추가 하면 끝

> * [*.desktop관련 참고사이트](https://techlog.gurucat.net/318)

