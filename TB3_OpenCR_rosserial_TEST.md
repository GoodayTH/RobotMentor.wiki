
* [참고사이트](http://wiki.ros.org/rosserial)

> OpenCR에 올라가는 turtlebot3_core 코드를 약간 수정한다.

```c
// turtlebot3_core_config.h

// ...
#include <std_msgs/String.h>
// ...
std_msgs::String string_msg;
ros::Publisher string_pub("test_pub", &string_msg);
```

```c
// turtlebot3_core.c

// ...
void setup() {
    // ...
    nh.advertise(string_pub);
    // ...
}

void loop() {
    // ...
    std_msgs::String string_msg;
    string_msg.data = "test_msgs";

    string_pub.publish(&string_msg);
    // ...
}
```

> roscore 에서 rqt를 켜서 test_msgs가 실행되는지 확인

---

```s
# Remote PC 에서 사용
$ roscore
$ ssh -p <port> <user>@<ip> # Turtlebot3로 접속
TB3$ roslaunch turtlebot3_bringup turtlebot3_robot.launch
$ export TURTLEBOT3_MODEL=burger
$ roslaunch turtlebot3_bringup turtlebot3_remote.launch
```

---

### rosserial이 어떻게 동작하는지 보고 싶다 -> 다른 부분을 다 지우고 rosserial / test msg만 살려보자

```c
#include <ros.h>

void setup()
{
  DEBUG_SERIAL.begin(57600);

  // Initialize ROS node handle, advertise and subscribe the topics
  nh.initNode();
  nh.getHardware()->setBaud(115200);

  // ...

  nh.advertise(string_pub);
}

void loop()
{
  std_msgs::String string_msg;
  string_msg.data = "test_msgs";

  string_pub.publish(&string_msg);

  nh.spinOnce();
}
```

> 요렇게만 해도 된다.

---

### 송신측(OpenCR)에서는 저렇게 한다치고 수신측(Turtlebot3)에서는 어떻게 처리하나?

```xml
  <node pkg="rosserial_python" type="serial_node.py" name="turtlebot3_core" output="screen">
    <param name="port" value="/dev/ttyACM0"/>
    <param name="baud" value="115200"/>
    <param name="tf_prefix" value="$(arg multi_robot_name)"/>
  </node>
```

> rosserial python을 다음과 같이 선언하면된다.