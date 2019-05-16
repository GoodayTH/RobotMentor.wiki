URDF01 : urdf파일 생성 및 모델 로딩방법
===

### 패키지 생성

```s
$ cd /home/user/catkin_ws/src
$ catkin_create_pkg urdf_pkg rospy rviz controller_manager gazebo_ros joint_state_publisher robot_state_publisher
```

> 아래의 폴더를 추가하자

* launch
* models
* rviz_config
* config
* urdf
* wrolds

> urdf폴더에 `example.urdf` 파일을 생성하자

