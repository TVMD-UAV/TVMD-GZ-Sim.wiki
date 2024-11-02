# Building Customized Geometry

## Required modifications
Relative topic: [Control Allocation](https://docs.px4.io/main/en/concept/control_allocation.html)

List of modifications
```
Autopilot/ROMFS/px4fmu_common/init.d/airframes/
└── 13300_generic_vtol_tvmd
Autopilot/ROMFS/px4fmu_common/init.d-posix/airframes/
└── 4007_gz_tvmd
Autopilot/src/modules/control_allocator/
└── module.yaml
Autopilot/src/modules/control_allocator/
├── ControlAllocation.hpp
└── ControlAllocation.cpp
Autopilot/Tools/px4airframes/
└── srcparser.py
Autopilot/src/modules/control_allocator/ActuatorEffectiveness/
├── ActuatorEffectivenessVTOL_TVMD.hpp
├── ActuatorEffectivenessVTOL_TVMD.cpp
└── CMakeLists.txt
```

module.yaml
- To generate corresponding configuration interface in QGC
- These parameters need to be initialized in `13300_generic_vtol_tvmd` or `4007_gz_tvmd`
- [Example](https://github.com/PX4/PX4-Autopilot/commit/5cdb6fbd8e1352dcb94bd58918da405f8ff930d7) to add new geometry

output functions
- [Example](https://github.com/PX4/PX4-Autopilot/commit/a65533b46986e32254b64b7c92469afb8178e370) to add new output function

output module for gz sim
- [module.yaml](https://github.com/PX4/PX4-Autopilot/blob/main/src/modules/simulation/gz_bridge/module.yaml)

## Geometry Parameters Set-Default
Parameters need to be set up here. Otherwise, customized parameters will not be generated in the parameter list.

Add new geometry configurations in 
```
PX4-Autopilot/ROMFS/px4fmu_common/init.d-posix/airframes
├── 4007_gz_tvmd
└── CMakeLists.txt
```
Naming convention: Find an unused ID and add the file in `CMakeList.txt`
- `init.d-posix` for simulations
- `init.d` for hardware


## Geometry Parameters
This script will be used to generate the setup panel in QGroundControl.
Add new geometry parameters required for control allocation algorithms here
```
PX4-Autopilot/src/modules/control_allocator/module.yaml
```
