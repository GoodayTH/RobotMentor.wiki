* [cpp](open_manipulator_controller.cpp)
* [h](open_manipulator_controller.h)

---

> 

```c
void OpenManipulatorController::initServer()
{
    // ...
    goal_joint_space_path_from_present_server_      = priv_node_handle_.advertiseService("goal_joint_space_path_from_present", &OpenManipulatorController::goalJointSpacePathFromPresentCallback, this);
    // ...
}
```

```c
bool OpenManipulatorController::goalJointSpacePathFromPresentCallback(open_manipulator_msgs::SetJointPosition::Request  &req,
                                                                      open_manipulator_msgs::SetJointPosition::Response &res)
{
  std::vector <double> target_angle;

  for(int i = 0; i < req.joint_position.joint_name.size(); i ++)
    target_angle.push_back(req.joint_position.position.at(i));

  open_manipulator_.makeJointTrajectoryFromPresentPosition(target_angle, req.path_time);

  res.is_planned = true;
  return true;
}
```

> 결국 `open_manipulator_`의 `makeJointTrajectoryFromPresentPosition`를 호출한다.

```c
class OpenManipulatorController
{
    // ...
    // Related robotis_manipulator
    OpenManipulator open_manipulator_;
    // ...
}
```

> `OpenManipulator`를 봐야할 듯

---

* [OpenManipulator h](OpenManipulator.h)
* [OpenManipulator cpp](OpenManipulator.cpp)

```c
class OpenManipulator : public robotis_manipulator::RobotisManipulator
```

> `robotis_manipulator::RobotisManipulator`를 상속하기에 실제 구현은 robotis_manipulator::RobotisManipulator에 있음

---

* [RobotisManipulator h]()
* [RobotisManipulator cpp]()