* [참고사이트](https://index.ros.org/doc/ros2/Tutorials/Colcon-Tutorial/)

---

### Install colcon

```s
sudo apt install python3-colcon-common-extensions
```

### Create a workspace

```s
mkdir -p ~/ros2_example_ws/src
cd ~/ros2_example_ws
```

### clone source

> 여기서 ROS버전에 맞게 checkout해야하는데 잘 되지 않았음.. 
>
> 그냥 github홈페이지에서 맞는 버전의 branch를 다운 받음.

```s
git clone https://github.com/ros2/examples src/examples
```

```s
cd ~/ros2_example_ws/src/examples/
git checkout ROSDISTRO
cd ~/ros2_example_ws
```

### build

```s
colcon build --symlink-install
```

### source the environment

```s
. install/setup.bash
```

### Try a demo

```s
ros2 run examples_rclcpp_minimal_subscriber subscriber_member_function
```

```s
ros2 run examples_rclcpp_minimal_publisher publisher_member_function
```