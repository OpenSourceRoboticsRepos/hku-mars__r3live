# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

R3LIVE (ICRA 2022, HKU MaRS lab; successor of R2LIVE, RAL 2021): tightly-coupled LiDAR-Inertial-Visual state estimation and real-time RGB-colored
mapping, ROS 1 (catkin) C++14. Two subsystems sharing one error-state iterated Kalman filter state (`StatesGroup`):

- **LIO** (FAST-LIO style): builds the geometric map (ikd-Tree) from Livox points + IMU.
- **VIO**: tracks map points in the image (LK optical flow), does a frame-to-frame PnP-style ESIKF update and a
  frame-to-map photometric update, and renders point colors. It also estimates camera intrinsics, camera-IMU
  extrinsics and time offset online (`estimate_intrinsic`, `estimate_i2c_extrinsic` in the config).

Designed for Livox Avia + global-shutter camera (`config/r3live_config.yaml`); Ouster OS1-64 via
`r3live_bag_ouster.launch`. Data: the R3LIVE dataset (https://github.com/ziv-lin/r3live_dataset; rosbags with
`/livox/lidar` (livox_ros_driver/CustomMsg), `/livox/imu`, `/camera/image_color/compressed`).

## Architecture

```
config/r3live_config.yaml        all parameters (front end, common, vio, lio)
r3live/launch/r3live_bag.launch  front end + mapping (+ rviz)
r3live/src/loam/LiDAR_front_end.cpp     node r3live_LiDAR_front_end: /livox/lidar -> /laser_cloud_flat
r3live/src/r3live.cpp/.hpp       node r3live_mapping: ROS I/O, threads (LIO thread, VIO thread)
r3live/src/r3live_lio.cpp        LIO ESIKF update; publishes /aft_mapped_to_init (odometry), /cloud_registered, /path
r3live/src/r3live_vio.cpp        VIO; OpenCV "Control panel" window: key 's' saves rgb_pt.pcd + test.r3live
                                 (then calls `pcl_viewer`, which blocks if installed), space pauses
r3live/src/rgb_map/              global RGB voxel map, image frames, offline map recorder (MVS export)
r3live/src/meshing/              OpenMVS-derived mesh reconstruction + texturing (node r3live_meshing, needs CGAL)
r3live/src/tools/                header-only utilities (Sophus, timers, OpenCV 3/4 shims)
```

Dependency: `livox_ros_driver` (only its messages are used). Output map dir: param
`r3live_common/map_output_dir` (default `$HOME/r3live_output`).

## Build / run (native)

```bash
cd ~/catkin_ws/src && git clone https://github.com/hku-mars/r3live.git   # plus livox_ros_driver
cd .. && catkin_make && source devel/setup.bash
roslaunch r3live r3live_bag.launch
rosbag play YOUR_DOWNLOADED.bag
roslaunch r3live r3live_reconstruct_mesh.launch    # after saving the map with 's'
```

## Docker (replication)

Files added for the replication (untracked): `Dockerfile`, `docker/`.

- `Dockerfile`: `osrf/ros:noetic-desktop-full` (OpenCV 4.2, PCL 1.10, CGAL 5.0), builds R3LIVE, a message-only
  `docker/livox_ros_driver` package, and the FAST-LIO2 baseline (pinned commit) with `catkin_make -j3`.
- `docker/run_demo.sh` (default CMD): downloads `degenerate_seq_02` (paper Experiment-1) from the Hugging Face MCAP
  mirror (the authors' Google Drive folder is gone, OneDrive needs a browser), converts it to a ROS 1 bag
  (`docker/mcap_to_bag.py`, rosbags 0.9.23), replays it through R3LIVE and FAST-LIO2 headless (Xvfb, no rviz),
  records odometry to TUM (`docker/record_odom.py`), reports end-to-start drift (`docker/eval_drift.py`), saves
  the RGB map by sending 's' to the Control panel window with xdotool, and runs `r3live_meshing`.
- `docker/entrypoint.sh`: sources the workspace, ROS master on `$ROS_PORT`.

```bash
docker build --progress=plain -t osrr/hku-mars__r3live:demo .
docker run --rm --name osrr_r3live --cpus=3 -e NVIDIA_VISIBLE_DEVICES=void -e ROS_DOMAIN_ID=81 -e ROS_PORT=11381 -v /path/to/data:/data osrr/hku-mars__r3live:demo
# env: SEQ=..., ALGOS="r3live fastlio", RATE=0.5, MESH=1
```

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/hku-mars__r3live:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/hku-mars__r3live:demo osrr/hku-mars__r3live:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
