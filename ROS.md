#### 개발환경 구성

* [ROS 개발환경 구성](ROS_Install_and_Setting) : Dualbooting을 통한 Linux설치 및 ROS설치 방법
* [Qt IDE설치 방법](ROS_Qt_IDE) : ROS Qt IDE 설치방법 및 디버깅 방법
    * [Qt IDE UI Coding 방법](ROS_Qt_UI_Coding)

#### 빌드 및 코딩 관련

* [ROS노드 Linux 시작시 자동실행 방법](ROS_BackGround)
* [배열 ros msg 처리 pub & sub](ROS_Array_msg)

#### ROS 2.0

* [ROS 2.0 Install](ROS2_Install)
* [Run Demo](ROS2_Demo)

* [ROS2_01 : ROS2란?](ROS2_01)
    * ROS2.0 node 실행방법 : `$ ros2 run <package_name> <executable_file>`
    * ROS2.0 launch file 구성하는 방법
    * ROS2.0 패키지 구성방법 : `$ ros2 pkg create my_package --build-type ament_cmake --dependencies rclcpp`
    * 패키지확인방법 : `$ ros2 pkg list | grep <package_name>`
    * 컴파일 방법 : `$ colcon build --symlink-install --packages-select <package_name>`
    * 노드 구성방법 (cpp)
    * CMake 수정 사항
    * 생성된 노드 확인 : `$ ros2 node list` Or `$ ros2 node info /<node>`
    * ROS 환경변수 확인 : `$ export | grep ROS`
* [ROS2_02 : ROS1 Bridge](ROS2_02)
* [ROS2_03 : publish topic 생성](ROS2_03)
    * publish용 cpp 파일 구성방법
    * 생성된 topic 확인 방법 : `$ ros2 topic list | grep  '/counter'`
    * 생성된 메시지 확인 방법 : `$ ros2 msg show <message>`
* [ROS2_04 : subscribe topic 생성](ROS2_04)
* [ROS2_05 : service 생성1](ROS2_05) <- 작성 중
* [ROS2_06 : service 생성2](ROS2_06) <- 작성 중
* [ROS2_07 : ROS2를 이용한 Debugging](ROS2_07)
    * command line debugging
    * rviz debugging

#### URDF - 로봇모델 제작하기

* [URDF01 : urdf파일 생성 및 모델 로딩방법](ROS_URDF_01) : 로봇모델을 어떻게 만들까?
* [URDF02 : urdf모델 생성 예제](ROS_URDF_02) : 움직이는 모델을 만들어보자
* [URDF03 : CAD모델 넣기](ROS_URDF_03)
* [URDF04 : URDF기능 추가](ROS_URDF_04) : collision(충돌영역), inertia(내적), Contact Coefficients(마찰계수)
* [URDF05 : Gazebo에 로봇 출력(Spawn)하기](ROS_URDF_05)
* [URDF06 : controller 추가](ROS_URDF_06)
* [URDF07 : xacro 모델 사용하기](ROS_URDF_07)
* [URDF08 : ROS Control에 관하여](ROS_URDF_08)

> * [URDF 관련 Tutorial](http://wiki.ros.org/urdf/Tutorials)
> * [SolidWorks to URDF Exporter](http://wiki.ros.org/sw_urdf_exporter)

#### TF - 모델의 상대적 위치 통보하기

* [TF00 : TF 강의 Setting](ROS_TF_00)
* [TF01 : TF란 무엇인가?](ROS_TF_01)
* [TF02 : TF보는 법](ROS_TF_02)
* [TF03 : publisher 구현](ROS_TF_03)
* [TF04 : subscriber 구현](ROS_TF_04)

> * [Tf 관련 Tutorial](http://wiki.ros.org/tf2/Tutorials)

### ROBOTIS - Dynamixel SDK

* [사이트](http://emanual.robotis.com/docs/en/software/dynamixel/dynamixel_sdk/overview/)

#### ROBOTIS - OpenManipulator

> 본 예제는 ROBOTIS의 OpenManipulator를 설명하는 예제입니다.<br>
> 기본적으로 참조한 사이트는 아래와 같습니다.<br>
> * [OpenManipulator Manual](http://emanual.robotis.com/docs/en/platform/openmanipulator_x/overview/)
> * [OpenManipulator 강의자료](https://drive.google.com/file/d/11MsmcZfBykXBoVt58sDPitEDGK_D4Md8/view)

* [PC 셋업 및 소스코드 클론](ROS_OP_PC_Set)
* [OpenManipulator Source 분석](OP_Code)
* [OpenManipulator source code구성을 이렇게 한 이유?](OP_Code_Explain)

> 실행은 아래 명령어를 통해서 실행할 수 있다.

```s
# gazebo launch
$ roslaunch open_manipulator_gazebo open_manipulator_gazebo.launch 

# Controller load
$ roslaunch open_manipulator_controller open_manipulator_controller.launch use_platform:=false

# rviz launch
$ roslaunch open_manipulator_description open_manipulator_rviz.launch

# GUI control
$ roslaunch open_manipulator_control_gui open_manipulator_control_gui.launch

# Keyboard control
$ roslaunch open_manipulator_teleop open_manipulator_teleop_keyboard.launch

# MoveIt control
$ roslaunch open_manipulator_controller open_manipulator_controller.launch use_moveit:=true use_platform:=false
```

> 각 launch file 및 설명

* [open_manipulator_gazebo.launch](ROS_OP_open_manipulator_gazebo)
    * [로봇모델설명(.xacro file)](ROS_OP_open_manipulator_urdf_xacro)
    * [controller 설명](ROS_OP_open_manipulator_controller_launch)
    * [controller 패키지 설명](ROS_OP_open_manipulator_controller_pkg)

#### ROBOTIS - Turtlebot3

> 본 예제는 ROBOTIS의 Turtlebot3를 설명하는 예제입니다.<br>
> 기본적으로 참조한 사이트는 아래와 같습니다.<br>
> * [Turtlebot3 Manual](http://emanual.robotis.com/docs/en/platform/turtlebot3/pc_setup/#pc-setup)

> [OpenCR HW](http://emanual.robotis.com/docs/en/parts/controller/opencr10/)

* [rosserial](TB3_rosserial) : udev 편집

```s
# Remote PC 에서 사용
$ roscore
$ ssh -p <port> <user>@<ip> # Turtlebot3로 접속
TB3$ roslaunch turtlebot3_bringup turtlebot3_robot.launch
$ export TURTLEBOT3_MODEL=burger
$ roslaunch turtlebot3_bringup turtlebot3_remote.launch
```

* turtlebot 실행 : [turtlebot3_robot.launch](turtlebot3_robot.launch.md)
* RemotePC 실행 : [turtlebot3_remote.launch](turtlebot3_remote.launch.md) - 로봇모델 파라미터선언

> * [OpenCR 아두이노 코드](TB3_OpenCR)
> 아두이노 Pub Data : sensor_state, firmware_version, imu, cmd_vel_rc100, odom, joint_states, battery_state, magnetic_field
>
> 아두이노 Sub Data : cmd_vel, sound, motor_power, reset

> * [OpenCR 내부 라이브러리 소스코드](https://github.com/ROBOTIS-GIT/OpenCR/tree/master/arduino/opencr_arduino/opencr/libraries/turtlebot3)

* [아두이노 IDE OpenCR 업로드](TB3_Arduino)
* [OpenCR rosserial TEST](TB3_OpenCR_rosserial_TEST)
* [OpenCR에서는 어떤 데이터를 뿌리나?](TB3_OpenCR_Pub_Sub)
* [OpenCR TF에 관하여](TB3_OpenCR_TF)

> 이제 Rviz를 실행해보자.

```s
rosrun rviz rviz -d `rospack find turtlebot3_description`/rviz/model.rviz
```

#### SLAM Node 실행

* [참고사이트](http://emanual.robotis.com/docs/en/platform/turtlebot3/slam/#run-slam-nodes)

```s
# Remote PC 에서 사용
$ roscore
$ ssh -p <port> <user>@<ip> # Turtlebot3로 접속
TB3$ roslaunch turtlebot3_bringup turtlebot3_robot.launch
$ export TURTLEBOT3_MODEL=burger
$ roslaunch turtlebot3_slam turtlebot3_slam.launch slam_methods:=gmapping
```

* [turtlebot3_slam 분석](turtlebot3_slam)