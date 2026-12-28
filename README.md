# HUILAN ROBOT — Official URDF & 3D Simulation Models

Official **URDF** descriptions, kinematic joint configurations, RViz configs, and **STL** visual/collision meshes for **HUILAN ROBOT** mobile robot chassis platforms.

- **Official Website:** [huilanrobotics.com](https://huilanrobotics.com/)
- **Robot Technical Datasheets & CAD Drawings:** [huilanrobotics.com/resources/](https://huilanrobotics.com/resources/)
- **ROS 2 Chassis Drivers:** [huilan-chassis-ros2](https://github.com/huilanrobotics/huilan-chassis-ros2) · [ROS 2 SDK Guide](https://huilanrobotics.com/resources/ros2-sdk/)
- **Request Full 3D STEP CAD Files:** [huilanrobotics.com/contact/](https://huilanrobotics.com/contact/) · `sales@huilanrobotics.com`

---

## Included Robot Models

| Package | Model | Drive Type | Rated Payload | Included Links & Meshes | Product Page & Datasheet |
|---|---|---|---|---|---|
| `dt_01_pro_urdf` | **DT-01 Pro** | 2WD Differential Drive | 120 kg | `base_link`, `laser_Link`, `wheel_l_Link`, `wheel_r_Link` | [DT-01 Pro Specs](https://huilanrobotics.com/products/dt-01pro/) |
| `dt_01_v3_2_urdf` | **DT-01 (v3.2)** | 2WD Differential Drive | 50 kg | `base_link`, `imu_link`, `laser_link`, `left_wheel_link`, `right_wheel_link` | [DT-01 Specs](https://huilanrobotics.com/products/dt-01/) |
| `ht_01_mini_urdf` | **HT-01 Mini** | 4WD / 4WS Omnidirectional | 50 kg | `base_link`, 4 steering links (`*_rot`), 4 wheel links (`*_wheel`) + `urdf.rviz` | [HT-01 Mini Specs](https://huilanrobotics.com/products/ht-01mini/) |

> Need URDF or 3D STEP models for other HUILAN platforms (`GT-01`, `GT-01 Mini`, `HT-01`, `PT-01 Pro`, `MT-04 Pro`, `D-J01`, `H-J01`)? [Request CAD files from our engineering team](https://huilanrobotics.com/contact/).

---

## Quick Preview in RViz2 / Gazebo

### Preview with ROS 2 (`urdf_tutorial`)

```bash
sudo apt install ros-${ROS_DISTRO}-urdf-tutorial

# Preview DT-01 Pro URDF in RViz2 with joint_state_publisher_gui
ros2 launch urdf_tutorial display.launch.py \
  model:=src/dt_01_pro_urdf/urdf/dt_01_pro_urdf.urdf
```

### Build inside a Catkin / ROS 1 Workspace

```bash
mkdir -p ~/huilan_urdf_ws
cd ~/huilan_urdf_ws
git clone https://github.com/huilanrobotics/huilan-urdf-models.git .
catkin_make
source devel/setup.bash

# Launch RViz display
roslaunch dt_01_pro_urdf display.launch
# Or spawn in Gazebo
roslaunch dt_01_pro_urdf gazebo.launch
```

---

## Engineering Resources

- **All 26 Robot Technical Datasheets (PDF):** https://huilanrobotics.com/resources/downloads/
- **CAN 2.0B & UART Communication Protocol Guide:** https://huilanrobotics.com/resources/can-protocol-guide/
- **Mobile Manipulator Integration Checklist:** https://huilanrobotics.com/blog/mobile-manipulator-integration-checklist-base-lift-arm/
- **Drive Architecture Guide (Differential vs. 4WS vs. Tracked):** https://huilanrobotics.com/blog/how-to-choose-between-differential-drive-4ws-and-tracked-robot-chassis/

## License

Released under the **MIT License**. See [LICENSE](./LICENSE).

---

## Companion HUILAN Repositories & Engineering Guides

- **10 Chassis, BMS & Lift ROS / ROS 2 Drivers:** [huilan-chassis-ros2](https://github.com/huilanrobotics/huilan-chassis-ros2)
- **ZKF-150 6-DOF Mobile Manipulator URDF & Python SDK:** [huilan-mobile-manipulator-ros2](https://github.com/huilanrobotics/huilan-mobile-manipulator-ros2)
- **AMR Fleet API Guide (Modbus TCP / MQTT / HTTP REST v2):** [huilanrobotics.com/resources/fleet-api-guide/](https://huilanrobotics.com/resources/fleet-api-guide/)
- **ROS 2 SDK, 48V-12V Power Box Pinouts & Verified Sensor Matrix:** [huilanrobotics.com/resources/ros2-sdk/](https://huilanrobotics.com/resources/ros2-sdk/)
- **ROS 2 Humble & Nav2 CAN Bus Integration Guide:** [Read Tutorial](https://huilanrobotics.com/blog/ros2-humble-nav2-can-bus-robot-chassis-integration/)
- **How to Read a Mobile Robot Technical Datasheet:** [Read 10-Spec Guide](https://huilanrobotics.com/blog/how-to-read-mobile-robot-technical-datasheet/)