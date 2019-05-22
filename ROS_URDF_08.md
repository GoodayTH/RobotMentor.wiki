ROS Control에 관하여
===

* [참고사이트](http://wiki.ros.org/ros_control)
* [Example RRbot](http://gazebosim.org/tutorials/?tut=ros_control)
* [Code](https://github.com/GoodayTH/ROS_URDF/tree/master/urdf_pkg_08)

* [Effort Vs Position Controller](https://answers.ros.org/question/216930/what-is-the-difference-between-acceleration-and-effort/)
* [ROS Control에 관하여(추가설명)](ROS_URDF_08_01)

---

![이미지](ROS_URDF_08_Image_01.png)

> ROS Control은 위 그림과 같이 동작하는데 ... 아직은 잘 모르겠고 아래 예시를 보자

---

### control1.launch file

```s
$ cd ~/catkin_ws/src/urdf_pkg/launch
$ gedit control1.launch
```

```xml
<launch>
  <param name="robot_description"
    command="$(find xacro)/xacro --inorder '$(find urdf_pkg)/robots/rrobot.xacro'" />

  <!-- send fake joint values -->
  <node name="joint_state_publisher" pkg="joint_state_publisher" type="joint_state_publisher">
    <param name="use_gui" value="TRUE"/>
  </node>

  <!-- Combine joint values -->
  <node name="robot_state_publisher" pkg="robot_state_publisher" type="state_publisher"/>

  <!-- Show in Rviz   -->
  <node name="rviz" pkg="rviz" type="rviz" args="-d $(find urdf_pkg)/launch/rrbot.rviz"/>

</launch>
```

---

### control2.launch file

```s
$ cd ~/catkin_ws/src/urdf_pkg/launch
$ gedit control2.launch
```

> 아직은 잘 모르겠으나 아래와 같이 구성하자.

```xml
<launch>

  <rosparam file="$(find urdf_pkg)/config/control.yaml" command="load"/>

  <node name="controller_spawner" pkg="controller_manager" type="spawner" respawn="false"
    output="screen" ns="/rrbot" args="joint1_position_controller joint2_position_controller joint_state_controller"/>

  <node name="robot_state_publisher" pkg="robot_state_publisher" type="robot_state_publisher"
    respawn="false" output="screen">
    <remap from="/joint_states" to="/rrbot/joint_states" />
  </node>

</launch>
```

---

### rviz

> 코드참조

---

### control.yaml file

```s
$ cd ~/catkin_ws/src/urdf_pkg/config
$ gedit control.yaml
```

```
rrbot:
  joint_state_controller:
    type: joint_state_controller/JointStateController
    publish_rate: 50  

  joint1_position_controller:
    type: effort_controllers/JointPositionController
    joint: joint1
    pid: {p: 100.0, i: 0.01, d: 10.0}
  joint2_position_controller:
    type: effort_controllers/JointPositionController
    joint: joint2
    pid: {p: 100.0, i: 0.01, d: 10.0}
```

---

### xacro 모델

> * [xacro code](ROS_URDF_08.xacro)

```s
$ cd ~/catkin_ws/src/urdf_pkg/robots
$ gedit rrobot.xacro
```

> 핵심은 아래 코드

```xml
  <transmission name="tran1">
    <type>transmission_interface/SimpleTransmission</type>
    <joint name="joint1">
      <hardwareInterface>EffortJointInterface</hardwareInterface>
    </joint>
    <actuator name="motor1">
      <hardwareInterface>EffortJointInterface</hardwareInterface>
      <mechanicalReduction>1</mechanicalReduction>
    </actuator>
  </transmission>
```

---

### materais.xacro

> 코드참조

---

### gazebo file

> * [gazebo code](ROS_URDF_08_.gazebo)

```s
$ cd ~/catkin_ws/src/urdf_pkg/urdf
$ gedit rrbot.gazebo
```

> 핵심은 아래코드

```xml
  <gazebo>
    <plugin name="gazebo_ros_control" filename="libgazebo_ros_control.so">
      <robotNamespace>/rrbot</robotNamespace>
      <robotSimType>gazebo_ros_control/DefaultRobotHWSim</robotSimType>
    </plugin>
  </gazebo>
```

---

### 실행

```s
$ roslaunch urdf_pkg control1.launch
$ roslaunch urdf_pkg control2.launch
```

---

### 제어

```s
$ rostopic pub -1 /rrbot/joint1_position_controller/command std_msgs/Float64 "data: 1.5"
```

```s
$ rostopic pub -1 /rrbot/joint2_position_controller/command std_msgs/Float64 "data: 1.0"
```

> 참고) data 는 라디안 값이기에 3.14가 360도임