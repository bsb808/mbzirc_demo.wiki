### Original launch file with comments

I've added verbose comments to the [MBZIRC simple demo](https://github.com/osrf/mbzirc/wiki/Running-the-Demo) launch file as an exercise in understanding this particular example.  The modified launch file is [mbzirc_demo.launch.py](https://github.com/bsb808/mbzirc_demo/blob/main/launch/mbzirc_demo.launch.py) and can be run with

```
ros2 launch mbzirc_demo mbzirc_demo.launch.py ign_args:="-v 4 -r mbzirc_oceandemo.sdf"
```

### Refactored launch file

The use of the `OpaqueFunction` substitution seemed unnecessarily complicated and the Ament path finding seemed inconsistent with the launch substitution design, so I refactored the launch file, which I think is simpler: 

```
ros2 launch mbzirc_demo mbzirc_demo_refactor.launch.py ign_args:="-v 4 -r mbzirc_oceandemo.sdf"
```