* [전체코드](open_manipulator_gazebo.launch)

---

### 코드설명

```xml
<!-- These are the arguments you can pass this launch file, for example paused:=true -->
<arg name="use_robot_name" default="open_manipulator" doc="Must match the robotNamespace tag in the gazebo description file"/>
<arg name="paused" default="true"/>
<arg name="use_sim_time" default="true"/>
<arg name="gui" default="true"/>
<arg name="headless" default="false"/>
<arg name="debug" default="false"/>
```

> 아규먼트 선언
>
> 어디 사용될지는 모르겠지만 일단 받아들인다.

```xml
<!-- We resume the logic in empty_world.launch, changing only the name of the world to be launched -->
<include file="$(find gazebo_ros)/launch/empty_world.launch">
    <arg name="world_name" value="$(find open_manipulator_gazebo)/worlds/empty.world"/>
    <arg name="debug" value="$(arg debug)" />
    <arg name="gui" value="$(arg gui)" />
    <arg name="paused" value="$(arg paused)"/>
    <arg name="use_sim_time" value="$(arg use_sim_time)"/>
    <arg name="headless" value="$(arg headless)"/>
</include>
```

> gazebo world 로드
>
> 이 부분도 gazebo를 로드할때 이런식으로 한다고 받아들인다... (받아들이는 부분이 많음 ㅋ)

```xml
  <!-- Load the URDF into the ROS Parameter Server -->
  <param name="robot_description"
   command="$(find xacro)/xacro --inorder '$(find open_manipulator_description)/urdf/open_manipulator.urdf.xacro'"/>
```

> 로봇 모델을 불러온다.
>
> 모델에 대한 설명은 [여기](ROS_OP_open_manipulator_urdf_xacro) 참고

```xml
<!-- Run a python script to the send a service call to gazebo_ros to spawn a URDF robot -->
<node name="urdf_spawner" pkg="gazebo_ros" type="spawn_model" respawn="false" output="screen"
    args="-urdf -model open_manipulator -z 0.0 -param robot_description"/>
```

> 로봇을 원하는 위치에 스폰(생성)한다.

```xml
<include file="$(find open_manipulator_gazebo)/launch/open_manipulator_controller.launch">
    <arg name="use_robot_name" value="$(arg use_robot_name)"/>
</include>
```

> 컨트롤러 런치파일을 로드한다.
>
> 컨트롤러 런치파일에 대한 설명은 [여기](ROS_OP_open_manipulator_controller_launch) 참고