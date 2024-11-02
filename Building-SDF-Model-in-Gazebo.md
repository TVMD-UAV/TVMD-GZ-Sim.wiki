## SDF file 

First of all, we need to prepare a SDF file. Since urdf only contains geometry information, but simulations require physical configurations. [Doc from Gazebo](https://gazebosim.org/docs/harmonic/building_robot)

Steps to generate a SDF:
1. Draw the CAD model, and the frame orientation and position should be specially taken care.
2. Generate `urdf` from
    - [SolidWorks](http://wiki.ros.org/sw_urdf_exporter)
    - [Autodesk](https://github.com/syuntoku14/fusion2urdf)
3. Convert `urdf` to `sdf`
    - To achieve better readibility, the `urdf` usually are written with aid of `xacro`.
    - `xacro` can be converted into `urdf` using the xarco command.

### Export Autodesk Fusion 360 to URDF

Upload the STEP (.step, .stp) file to Fusion 360 and directly open it (Do not open a new schetch and load it).

![image](https://github.com/user-attachments/assets/8edb4a6b-3f40-422b-9516-3b87a793e5ec)

The urdf file can be exported from Autodesk fusion 360 using this [fusion2urdf](https://github.com/syuntoku14/fusion2urdf) add-in by clicking `utilities > ADD-INS > Scripts and Add-Ins`. Choose `URDF_Exporter` and click `Run`.

> [!NOTE]
> 1. Remember to set the unit to meters. (In Document Settings)
>     
>     ![image](https://github.com/user-attachments/assets/8a45e676-fb1b-4fbd-b262-1377f0c6bed8)
> 2. Save a copy before exporting (The script will directly modify the file).
> 3. The base link must be renamed to be **base_link**, and the structures will be generated according to the configurations of **joints** (in the joints > folder, which can be established using `SOLID > ASSEMBLE > joint`).
> 4. [fusion2urdf](https://github.com/syuntoku14/fusion2urdf) requires all components to be independent, i.e., nested components are not allowed.
> 5. The parant link must be **Component 2**, and the child link must be **Component 1**, e.g.,
>  
>     ![image](https://github.com/user-attachments/assets/15649328-b065-48f0-b207-479c119e9bb8)


The output file structure should look like
```
<name of your robot>_description
├── CMakeLists.txt
├── LICENSE
├── launch
│   ├── controller.launch
│   ├── controller.yaml
│   ├── display.launch
│   ├── gazebo.launch
│   └── urdf.rviz
├── meshes
│   ├── Actuator_1.stl
│   ├── Gimbal_Frame_1.stl
│   ├── base_link.stl
│   ├── propeller_9047_1.stl
│   └── propeller_9047_2.stl
├── package.xml
└── urdf
    ├── Single-Agent-Sim.gazebo
    ├── Single-Agent-Sim.trans
    ├── Single-Agent-Sim.xacro
    └── materials.xacro
```

### Preview of the Generated URDF
Move it into your ROS workspace such that
```
sim_ws
└── src
    ├── CMakeLists.txt -> /opt/ros/noetic/share/catkin/cmake/toplevel.cmake
    └── Single-Agent-Sim_description
```

Build the project at the root folder of the workspace and source it
```bash
cd sim_ws
catkin_make
. devel/setup.bash
```

Launch the rviz 
```bash
roslaunch <name of your robot>_description display.launch
```

After that, you can also generate `urdf` file using 
```bash
xacro <name of your robot>_description/urdf/<name of your robot>.xacro > model.urdf
```

## Modify a URDF

1. Detailed [Doc](http://wiki.ros.org/urdf/XML/joint) for joints attributes
2. Detailed [Doc](http://wiki.ros.org/urdf/XML/link) for links attributes
3. Detailed [Doc](http://wiki.ros.org/urdf/XML/Transmission) for transmission
    - describe the relationship between an actuator and a joint.
    - gear ratios

### Using xacro

- [Tutorial](http://wiki.ros.org/urdf/Tutorials/Using%20Xacro%20to%20Clean%20Up%20a%20URDF%20File)
- [VSCode Extension](https://hiro-group.ronc.one/vscode_urdf_previewer.html) for URDF preview

xacro allow us to define macros in XML (similar to the `#define` in C). Thus, we can set links and joints for each parts such as
```xml
<xacro:macro name="body_link" params="module_name">
  <link name="${module_name}_body_link">
    <inertial>
      <origin xyz="0.03950362887818236 0.0002336451659535331 -0.03359920964595942" rpy="0 0 0"/>
    <mass value="2.3070455953638334"/>
    <inertia ixx="0.012906" iyy="0.06675" izz="0.075059" ixy="-7.2e-05" iyz="4.4e-05" ixz="0.001594"/>
    </inertial>
    <visual>
      <origin xyz="0 0 0" rpy="0 0 0"/>
      <geometry>
        <mesh filename="package://tvmd/meshes/agent/base_link.stl" scale="0.001 0.001 0.001"/>
      </geometry>
      <material name="black"/>
    </visual>

    <velocity_decay/>
  </link>

  <xacro:gz_material joint_name="${module_name}_body_link" color_name="Black" />
</xacro:macro>
```

and use it by
```xml
<xacro:body_link module_name="module${module_id}" />
```

### Adding physical configurations for Gazebo
<!-- [Doc](http://classic.gazebosim.org/tutorials?tut=ros_urdf&cat=connect_ros) -->
[Tutorial](https://gazebosim.org/docs/harmonic/building_robot)

1. [Tutorial](https://gazebosim.org/docs/harmonic/sensors) to add sensors 
2. [Tutorial](https://gazebosim.org/api/sim/8/namespacegz_1_1sim_1_1systems.html) for Ignition Gazebo (Gazebo2)
    - The [LiftDragPlugin](https://classic.gazebosim.org/tutorials?tut=aerodynamics&cat=physics)
3. SDFformat extensions to URDF `<gazebo>`  tag [Doc](http://sdformat.org/tutorials?tut=sdformat_urdf_extensions&cat=specification&)


## From URDF to SDF

[Model Migration Guild](https://github.com/osrf/subt/wiki/Model-Migration-Guide)


The SDF file can be converted to SDF by
```bash
gz sdf -p <path_to_urdf_fname> > <output_fname>
```

> [!NOTE]
> 1. The inertia should be accurately calculated. Otherwise, the inertia check will not pass.
> 2. Remove the libgazebo_ros_control.so plugin [Doc](https://github.com/osrf/subt/wiki/Model-Migration-Guide#sensors).
