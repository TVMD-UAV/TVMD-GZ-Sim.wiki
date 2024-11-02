During the development of a new vehicle or controller, it is often necessary to log additional data to analyze the system's behavior. This document describes how to add custom messages to the PX4 uORB system, so that the data can be logged and analyzed in the PX4 logging system. Later, the ulog file can be converted to ROS bag file, and the data can be visualized using [`PlorJuggler`](https://github.com/facontidavide/PlotJuggler) or other tools.

## Customized Messages in uORB

According to [PX4 Instructions](https://docs.px4.io/main/en/middleware/uorb.html#adding-a-new-topic):
> To add a new topic, you need to create a new .msg file in the msg/ directory and add the file name to the msg/CMakeLists.txt list. From this, the needed C/C++ code is automatically generated.

To log the newly defined topic, add the following line in `src/modules/logger/logged_topics.cpp`:
```cpp
add_topic("attitude_planner_meta_data");
```

See this [commit](https://github.com/TVMD-UAV/TVMD-PX4/commit/a85a37322c9483f1636d0e060c84221deae14886) for an example.

## Concepts

In PX4, the motor and servo commands (set_points) are calculated by the control allocator, and then publish corresponding topics via uORB. For a real vehicle, nodes responsible for hardware control (e.g. pwm_out, px4io) will subscribe to these topics and generate the corresponding signals to control the actuators. In the Gazebo simulation, these topics are subscribed by the `gz_bridge` module, which will transform the uORB messages to ROS messages and publish them. The interaction among these modules is shown in [uORB graph](https://docs.px4.io/main/en/middleware/uorb_graph.html).

Two main topics for output:
- `actuator_motor` (single topic containing all motors)
    - max length: 16
- `actuator_servo` (single topic containing all servos)
    - max length: 8

They are subscribed and published via `ControlAllocation.hpp`. For example
- published by
    `ControlAllocator::publish_actuator_controls()`
    - `_actuator_motors_pub`
    - `_actuator_servos_pub`

## Mapping from uORB to GZ

See `Autopilot/src/modules/simulation/gz_bridge`

The topics used in gz sim can be checked by the command:
```bash 
gz topic -l
```

The topic name is specified in the interface module:
- `GZMixingInterfaceESC.cpp` for motors 
    In `GZMixingInterfaceESC::init()`
    Motor topic name:
    ```cpp
    std::string actuator_topic = "/" + model_name + "/command/motor_speed";
    ```
    Motor topic type:
    ```cpp
    gz::msgs::Actuators
    ```
    Ex. 
    ```
    /tvmd_0/command/motor_speed
    ```
- `GZMixingInterfaceServo.cpp` for servos 
    In `GZMixingInterfaceServo::init()`
    Servo topic name:
    ```cpp
    std::string joint_name = "servo_" + std::to_string(i);
    std::string servo_topic = "/model/" + model_name + "/" + joint_name;
    ```
    
    Servo topic type:
    ```cpp
    gz::msgs::Double
    ```
    Ex. 
    ```
    /model/tvmd_0/servo_0
    /model/tvmd_0/servo_1
    /model/tvmd_0/servo_2
    /model/tvmd_0/servo_3
    /model/tvmd_0/servo_4
    /model/tvmd_0/servo_5
    /model/tvmd_0/servo_6
    /model/tvmd_0/servo_7
    ```
   