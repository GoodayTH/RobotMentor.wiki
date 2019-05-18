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

```xml
<?xml version="1.0"?>
<robot name="example">
    <link name="base_link">
        <visual>
        <origin rpy="0 0 0" xyz="0 0 0"/>
        <geometry>
            <cylinder radius="0.06" length="0.09"/>
        </geometry>
        </visual>
    </link>
  
    <link name="link1">
        <visual>
            <origin rpy="0 0 0" xyz="0 0 0"/>
            <geometry>
                <cylinder radius="0.06" length="0.09"/>
            </geometry>
        </visual>
    </link>
    
    <joint name="joint1" type="revolute">
        <parent link="base_link"/>
        <child link="link1"/>
        <origin xyz="0.0023 0 -0.0005" rpy="0 0 0"/>
        <limit lower="-0.2" upper="0.2" effort="0.1" velocity="0.005"/>
        <axis xyz="1 0 0"/>
    </joint>
  
</robot>
```

> urdf파일을 보기위해서 launch파일 수정

```s
$ cd src
$ mkdir launch
$ cd launch
$ gedit urdf_visualize.launch
```

```xml
<launch>
  <arg name="model" default=""/>

  <param name="robot_description" command="cat $(arg model)" />

  <node name="joint_state_publisher" pkg="joint_state_publisher" type="joint_state_publisher">
    <param name="use_gui" value="TRUE"/>
  </node>

  <node name="robot_state_publisher" pkg="robot_state_publisher" type="state_publisher"/>

  <!-- Load Saved Rviz   -->
  <!--<node name="rviz" pkg="rviz" type="rviz" args="-d $(find urdf_pkg)/rviz_config/urdf.rviz"/>-->
  <node name="rviz" pkg="rviz" type="rviz" args=""/>

</launch>
```

```s
$ roslaunch urdf_pkg urdf_visualize.launch model:='$(find urdf_pkg)/urdf/example.urdf'
```

![이미지](ROS_URDF_01_Iamge_01.png)

> 다음과 같이 출력됨
> * Fixed Frame : link1
> * RobotModel을 추가해줘야함.

#### URDF Graph화

```s
$ cd ~/catkin_ws/src/urdf_pkg/urdf
$ urdf_to_graphiz example.urdf
# example.pdf를 확인
```

![이미지](ROS_URDF_01_Iamge_05.png)

> base_link가 joint1을 통하여 link1에 연결되어 있다로 해석한다.

> 조금 수정해보면

```xml
<?xml version="1.0"?>
<robot name="example">
    <link name="base_link">
        <visual>
        <origin rpy="0 0 0" xyz="0 0 0"/>
        <geometry>
            <cylinder radius="0.06" length="0.09"/>
        </geometry>
        </visual>
    </link>
  
    <link name="link1">
        <visual>
            <origin rpy="0 0 0" xyz="0 0 0"/>
            <geometry>
                <!-- 여기수정 -->
                <cylinder radius="0.6" length="0.09"/>
            </geometry>
        </visual>
    </link>
    
    <joint name="joint1" type="revolute">
        <parent link="base_link"/>
        <child link="link1"/>
        <origin xyz="0.0023 0 -0.0005" rpy="0 0 0"/>
        <limit lower="-0.2" upper="0.2" effort="0.1" velocity="0.005"/>
        <axis xyz="1 0 0"/>
    </joint>
  
</robot>
```

![이미지](ROS_URDF_01_Iamge_02.png)

```xml
<?xml version="1.0"?>
<robot name="example">
    <link name="base_link">
        <visual>
        <origin rpy="0 0 0" xyz="0 0 0"/>
        <geometry>
            <!-- 여기수정 -->
            <cylinder radius="0.6" length="0.09"/>
        </geometry>
        </visual>
    </link>
  
    <link name="link1">
        <visual>
            <origin rpy="0 0 0" xyz="0 0 0"/>
            <geometry>
                <cylinder radius="0.06" length="0.09"/>
            </geometry>
        </visual>
    </link>
    
    <joint name="joint1" type="revolute">
        <parent link="base_link"/>
        <child link="link1"/>
        <origin xyz="0.0023 0 -0.0005" rpy="0 0 0"/>
        <limit lower="-0.2" upper="0.2" effort="0.1" velocity="0.005"/>
        <axis xyz="1 0 0"/>
    </joint>
  
</robot>
```

![이미지](ROS_URDF_01_Iamge_03.png)

> 변화가 없음?

---

> 아래는 joint를 수정해보는 부분인데 생략해도 좋다.

```xml
<?xml version="1.0"?>
<robot name="example">
    <link name="base_link">
        <visual>
        <origin rpy="0 0 0" xyz="0 0 0"/>
        <geometry>
            <!-- 여기수정 -->
            <cylinder radius="0.6" length="0.09"/>
        </geometry>
        </visual>
    </link>
  
    <link name="link1">
        <visual>
            <origin rpy="0 0 0" xyz="0 0 0"/>
            <geometry>
                <cylinder radius="0.06" length="0.09"/>
            </geometry>
        </visual>
    </link>
     <!-- 여기수정 -->
    <joint name="joint1" type="continuous">
        <parent link="base_link"/>
        <child link="link1"/>
        <origin xyz="0.0023 0 -0.0005" rpy="0 0 0"/>
        <limit lower="-0.2" upper="0.2" effort="0.1" velocity="0.005"/>
        <axis xyz="1 0 0"/>
    </joint>
  
</robot>
```

> Fixed Frame 선택이 안됨

![이미지](ROS_URDF_01_Iamge_04.png)

```xml
<?xml version="1.0"?>
<robot name="example">
    <link name="base_link">
        <visual>
        <origin rpy="0 0 0" xyz="0 0 0"/>
        <geometry>
            <!-- 여기수정 -->
            <cylinder radius="0.6" length="0.09"/>
        </geometry>
        </visual>
    </link>
  
    <link name="link1">
        <visual>
            <origin rpy="0 0 0" xyz="0 0 0"/>
            <geometry>
                <cylinder radius="0.06" length="0.09"/>
            </geometry>
        </visual>
    </link>
     <!-- 여기수정 -->
    <joint name="joint1" type="prismatic">
        <parent link="base_link"/>
        <child link="link1"/>
        <origin xyz="0.0023 0 -0.0005" rpy="0 0 0"/>
        <limit lower="-0.2" upper="0.2" effort="0.1" velocity="0.005"/>
        <axis xyz="1 0 0"/>
    </joint>
  
</robot>
```

> Fixed Frame 선택이 안됨

---

### 참고사이트

* [사이트](http://wiki.ros.org/urdf/Tutorials/Building%20a%20Movable%20Robot%20Model%20with%20URDF)