## On Host

Clone repos:

```
cd
mkdir -p mbzirc_ws/src
cd mbzirc_ws/src
git clone git@github.com:osrf/mbzirc.git
git clone https://github.com/osrf/ros_ign.git -b galactic
git clone git@github.com:bsb808/mbzirc_demo.git
```

Note: Currently we need to build the [`ros_ign package`](https://index.ros.org/p/ros_ign/#galactic) from source - otherwise get a build error:  
```
--- stderr: mbzirc_seed                                                                    
In file included from /home/bsb/mbzirc_ws/src/mbzirc/mbzirc_seed/src/ReadRfRange.cpp:18:
/home/bsb/mbzirc_ws/src/mbzirc/mbzirc_seed/include/mbzirc_seed/ReadRfRange.hh:23:10: fatal error: ros_ign_interfaces/msg/param_vec.hpp: No such file or directory
   23 | #include <ros_ign_interfaces/msg/param_vec.hpp>
```

Build and run dockwater image - assumes you already cloned [dockwater](https://github.com/Field-Robotics-Lab/dockwater)

```
cd ~WorkingCopies/dockwater
git switch mbzirc-dev
```

Build the `galactic` base image and then the `mbzirc` image which adds specific bits to the base.

```
./build.bash galactic
./build.bash mbzirc
```

Start the container
```
./run.bash dockwater:mbzirc
```

## In docker

Build workspace

```
source /opt/ros/galactic/setup.bash
cd ~/mbzirc_ws/
#colcon build --merge-install
colcon build --symlink-install 
source ~/mbzirc_ws/install/setup.bash 
```

Run demo from https://github.com/osrf/mbzirc/wiki/Running-the-Demo

```
ros2 launch mbzirc_ros competition_local.launch.py ign_args:="-v 4 -r simple_demo.sdf"
```
