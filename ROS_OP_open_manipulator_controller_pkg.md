### 전체코드

* [ROS_OP_open_manipulator_controller(.h)](ROS_OP_open_manipulator_controller.h)
* [ROS_OP_open_manipulator_controller(.cpp)](ROS_OP_open_manipulator_controller.cpp)

---

> 시작은 메인

```cpp
int main(int argc, char **argv)
{
    // 파라미터 설정 및 초기화는 생략(전체코드 참조)

    OpenManipulatorController om_controller(usb_port, baud_rate);

    om_controller.initPublisher();
    om_controller.initSubscriber();
    om_controller.initServer();

    om_controller.startTimerThread();

    ros::Timer publish_timer = node_handle.createTimer(ros::Duration(om_controller.getControlPeriod()), &OpenManipulatorController::publishCallback, &om_controller);

    // ...
}
```

> 결국 중요한 부분은 컨트롤러를 선언하는 부분<br>

