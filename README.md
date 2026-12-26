# rbsummit

Mesh files used by [arena_robots](https://github.com/arena-robots/arena_robots). None of them is our own work.

| Source | Commit | License | Files |
| --- | --- | --- | --- |
| [RobotnikAutomation/robotnik_sensors](https://github.com/RobotnikAutomation/robotnik_sensors/tree/faaab6e1db429a6708c65d7311b148bba592fd1a) (humble-devel) | `faaab6e1db42` | [BSD-3-Clause](LICENSES/robotnik_sensors.txt) | 91 |
| [RobotnikAutomation/robotnik_description](https://github.com/RobotnikAutomation/robotnik_description/tree/c73651cb62bfb5c59fc30144ffdc7531a62689fd) (rolling) | `c73651cb62bf` | [BSD-3-Clause](LICENSES/robotnik_description.txt) | 19 |

The files are byte-identical to the source at that commit. Only their folders may differ.

`depth/intel_realsense_d435/intel_d435.dae`: identical to `realsense2_description/meshes/d435.dae` of [IntelRealSense/realsense-ros](https://github.com/IntelRealSense/realsense-ros/tree/debadfaaa4a21c667c076ad2abacf69f9427c825), [Apache-2.0](LICENSES/realsense-ros.txt), [NOTICE](LICENSES/realsense-ros.NOTICE.txt). Intel added it there on 2019-03-20 (`52543ac3d188`), before it appeared in the Robotnik collection.

The models of third-party devices come from the Robotnik collection. Who first made each of them is not known to us.

## Files

From RobotnikAutomation/robotnik_sensors:

- `.`: `asus_xtion_pro_live.dae`, `asus_xtion_pro_live.png`, `axis_m5013.dae`, `axis_m5013.stl`, `axis_m5525.dae`, `axis_m5525.stl`, `axis_p5512.dae`, `axis_p5512.stl`, `axis_p5514.dae`, `axis_p5514.stl`, `axis_q8641_n1-1.STL`, `axis_q8641_n2-1.STL`, `benewake_ce30.stl`, `benewake_ce30d.dae`, `benewake_ce30d.stl`, `camera_axis_q8641.STL`, `fotonic_e.stl`, `hokuyo.png`, `hokuyo3d.dae`, `hokuyo3d.jpg`, `hokuyo3d.stl`, `hokuyo_urg_04lx.dae`, `hokuyo_urg_04lx.stl`, `hokuyo_ust_10lx.dae`, `hokuyo_ust_20lx.dae`, `hokuyo_utm_30lx.dae`, `hokuyo_utm_30lx.stl`, `intel_r430.dae`, `intel_r430.stl`, `kinect.dae`, `kinect.jpg`, `kinect.tga`, `kinectv2.dae`, `kinectv2.stl`, `kinectv2_nobase.dae`, `kinectv2_nobase.stl`, `lidar_mast.STL`, `orbbec_astra_embedded_s.dae`, `orbbec_astra_embedded_s.stl`, `ouster1.STL`, `pointgrey_bumblebee2.dae`, `rplidar.dae`, `rplidar_a2.dae`, `rplidar_a2.stl`, `rslidar.dae`, `rslidar.stl`, `rslidar_mems.stl`, `sick_mls.stl`, `teraranger_tr_duo.dae`, `teraranger_tr_duo.stl`, `ueye_cp_gige.dae`, `ueye_cp_gige.stl`, `viper.dae`, `viper.stl`, `ydlidar_4f.dae`, `ydlidar_4f.png`, `yujin_yrl.stl`
- `2d_lidar/sick`: `microscan3.dae`, `microscan3.stl`, `nanoscan3.stl`, `outdoorscan3.dae`, `outdoorscan3.stl`, `s300.dae`, `s300.png`, `s300.stl`, `s3000.dae`, `s3000.stl`, `tim551.dae`, `tim551.stl`, `tim571.dae`, `tim571.stl`
- `3d_lidar`: `livox_mid_360.stl`
- `3d_lidar/robotsense`: `bpearl.dae`, `bpearl.stl`, `helios_16p.stl`
- `3d_lidar/velodyne`: `vlp16.dae`, `vlp16.stl`
- `depth/intel_realsense_d435`: `intel_d435.dae`, `intel_d435.png`, `intel_d435.stl`, `intel_d435_color.dae`
- `depth/orbbec_astra`: `orbbec_astra.dae`, `orbbec_astra.stl`
- `depth/stereolabs_zed`: `zed.stl`, `zed2.stl`, `zedm.stl`
- `gps`: `antenna_3GO16.dae`, `antenna_3GO16.stl`, `antenna_ANN_MB.stl`, `mastil_gps.stl`
- `imu`: `vectornav_vn100.stl`

From RobotnikAutomation/robotnik_description:

- `bases`: `robotnik_logo_chasis.stl`
- `bases/rbsummit`: `rbsummit_xl_chassis.dae`, `rbsummit_xl_chassis_collision.dae`, `rbsummit_xl_chassis_simple.stl`
- `structures/ewellix`: `ewellix_lift_base_700mm.stl`, `ewellix_lift_base_900mm.stl`, `ewellix_lift_top_700mm.stl`, `ewellix_lift_top_700mm_cut.stl`, `ewellix_lift_top_900mm.stl`, `ewellix_lift_top_900mm_cut.stl`
- `wheels/caster_wheel`: `caster_wheel.stl`
- `wheels/mecanum_wheel`: `kairos_mecanum_wheel_1.dae`, `kairos_mecanum_wheel_2.dae`, `robout_wheel.stl`
- `wheels/rubber_wheel`: `mw_frame.stl`, `rubber_wheel.dae`, `wheel_sxl.stl`
- `wheels/steering_wheel`: `mw_frame_stl.png`, `mw_frame_stl_color.dae`
