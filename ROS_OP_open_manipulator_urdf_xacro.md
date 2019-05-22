* [전체코드(open_manipulator.urdf.xacro)](open_manipulator.urdf.xacro)
* [전체코드(open_manipulator.gazebo.xacro)](open_manipulator.gazebo.xacro)

---

> 코드가 길어서 하나하나 설명하기는 힘들고 중요하다 생각되는 부분만 설명

```xml
<!-- Import all Gazebo-customization elements, including Gazebo colors -->
<xacro:include filename="$(find open_manipulator_description)/urdf/open_manipulator.gazebo.xacro" />
<!-- Import Rviz colors -->
<xacro:include filename="$(find open_manipulator_description)/urdf/materials.xacro" />
```

> gazebo.xacro, materials.xacro를 인클루드

```xml
  <!-- Transmission macro -->
  <xacro:macro name="SimpleTransmission" params="joint n">
    <transmission name="tran${n}">
      <type>transmission_interface/SimpleTransmission</type>
      <joint name="${joint}">
        <hardwareInterface>hardware_interface/PositionJointInterface</hardwareInterface>
      </joint>
      <actuator name="motor${n}">
        <hardwareInterface>hardware_interface/PositionJointInterface</hardwareInterface>
        <mechanicalReduction>1</mechanicalReduction>
      </actuator>
    </transmission>
  </xacro:macro>
```

> transmission의 macro를 선언한 부분
>
> 사용은 아래와 같이한다.

```xml
<!-- Transmission 6 -->
  <xacro:SimpleTransmission n="6" joint="gripper_sub" />
```