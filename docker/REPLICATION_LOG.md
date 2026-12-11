---
venue: RAL
year: 2021
repo: hku-mars__r3live
url: https://github.com/hku-mars/r3live
commit: 6143a38
paper: "R $^2$ LIVE: A Robust, Real-Time, LiDAR-Inertial-Visual Tightly-Coupled State Estimator and Mapping"
languages: C++
ros: ROS 1 Noetic
upstream_docker: none
replication_files: CLAUDE.md, Dockerfile, docker/run_demo.sh, docker/entrypoint.sh, docker/mcap_to_bag.py, docker/record_odom.py, docker/eval_drift.py, docker/r3live_demo.launch, docker/fastlio_demo.launch, docker/livox_ros_driver/
base_image: osrf/ros:noetic-desktop-full
gpu_required: "no"
data: downloaded R3LIVE dataset degenerate_seq_02, 887 MB ROS 2 MCAP from the Hugging Face mirror DapengFeng/MCAP, converted to a 0.8 GB ROS 1 bag
demo: replays degenerate_seq_02 (LiDAR-degenerate, texture-less indoor loop) through R3LIVE (the R2LIVE successor named as this paper's code) and the FAST-LIO2 baseline headless, reports end-to-start drift, saves the RGB map and reconstructs a textured mesh
run_command: docker build --progress=plain -t osrr/hku-mars__r3live:demo . && docker run --rm --name osrr_r3live --cpus=3 -e NVIDIA_VISIBLE_DEVICES=void -e ROS_DOMAIN_ID=81 -e ROS_PORT=11381 -v /path/to/data:/data osrr/hku-mars__r3live:demo
result: partial
result_detail: "code is R3LIVE (successor), not the R2LIVE method of this paper; degenerate_seq_02: R3LIVE closed-loop drift 6.70 cm / 0.91 deg (FAST-LIO2 baseline diverges, 34.9 m / 22.6 deg); all 3339 images converted and replayed; 4.1 M-point RGB map and 0.97 M-vertex textured mesh; same image as the ICRA 2022 replication, rebuilt and rerun"
fixes: reused the ICRA 2022 replication of the same repo and commit; Google Drive dataset folder gone (404), so HF MCAP mirror + rosbags converter; message-only livox_ros_driver package; build livox/FAST-LIO messages first; link pcl_filters; Xvfb + xdotool to press 's' in the OpenCV control panel
image_size: 5.4 GB
build_minutes: 4
work_minutes: 30
date: "2026-12-11"
---

## Summary

The code URL given for this RAL 2021 paper (R2LIVE) is `hku-mars/r3live`, the authors' successor system
(R3LIVE, ICRA 2022), which reuses the R2LIVE design (tightly-coupled LiDAR-inertial + visual-inertial subsystems
in one error-state iterated Kalman filter). This exact repository and commit (6143a38) had already been
replicated for ICRA 2022 (`/home/ecervera/Desktop/Replication/ICRA/2022/hku-mars__r3live.md`). I copied those
replication files into this folder (only the header/usage comments changed: RAL 2021 context, ROS_DOMAIN_ID 81,
`--cpus=3`), rebuilt the image from scratch, and reran the full headless demo. It runs the authors' LiDAR-degenerate,
texture-less indoor loop `degenerate_seq_02`. R3LIVE returns to the start with 6.70 cm / 0.91 deg end-to-start
drift, while the LiDAR-inertial-only FAST-LIO2 baseline diverges (34.9 m). This is the robustness-in-degenerate-
scenes claim R2LIVE makes. The run also saves the RGB map (4.1 M points) and reconstructs a textured mesh.

## Repository

- Catkin package `r3live/` (C++14): `r3live_LiDAR_front_end`, `r3live_mapping` (LIO + VIO, odometry on
  `/aft_mapped_to_init`) and `r3live_meshing` (offline mesh reconstruction and texturing, CGAL).
  Config in `config/r3live_config.yaml`. Depends on `livox_ros_driver` (messages only).
- No tests, no Docker files upstream. The README's `papers/` folder holds both the R2LIVE and R3LIVE PDFs.
- R2LIVE itself has a separate repository (`hku-mars/r2live`), which was not the URL given for this entry.

## Steps

1. Read the README and found that the same repository/commit had been replicated for ICRA 2022, with
   a working Dockerfile and `docker/` scripts. The image no longer existed on the host.
2. Copied `CLAUDE.md`, `Dockerfile` and `docker/` from that replication. I changed only comments: the Dockerfile header
   and the CLAUDE.md usage line (R2LIVE/RAL 2021 context, `--cpus=3 -e NVIDIA_VISIBLE_DEVICES=void -e ROS_DOMAIN_ID=81 -e ROS_PORT=11381`).
   The fixes in those files (from the ICRA run): message-only `livox_ros_driver`; livox and FAST-LIO messages built
   before the rest (missing CMake dependencies); `-DCMAKE_CXX_STANDARD_LIBRARIES=-lpcl_filters` for the
   `pcl::VoxelGrid<PointXYZINormal>` link error; data from the Hugging Face MCAP mirror because the Google Drive folder
   is 404; Xvfb + xdotool to press 's' in R3LIVE's OpenCV control panel to save the map.
3. Rebuilt the image from scratch (`build_ral.log`, ~4 min, host lightly loaded). There were no errors.
4. Ran the default command with a fresh `/data` volume and the cached download mounted read-only, so the MCAP to
   ROS 1 conversion also ran again (same md5sums and message counts as the original bags). The first run gave PASS.

## Result

`/data/ecervera/replication_scratch/hku-mars__r3live/run_ral1.log`:

```
[demo] converting MCAP (ROS 2) -> ROS 1 bag
  /livox/imu: 20797 msgs
  /livox/lidar: 1019 msgs
  /camera/image_color/compressed: 3339 msgs
[demo] bag /data/degenerate_seq_02.bag duration 101.860271s, play rate 0.5
[demo] ===== r3live =====
[demo] r3live: replay+processing wall time 293 s (bag 101.860271s at rate 0.5); load: 6.63 3.91 1.87
[eval] r3live: poses=1016 span=275.8s length=50.3m max_dist_from_start=14.5m drift_trans=6.70cm drift_rot=0.91deg (0.133% of length) OK
[demo] ===== fastlio =====
[demo] fastlio: replay+processing wall time 219 s (bag 101.860271s at rate 0.5); load: 0.28 1.86 1.48
[eval] fastlio: poses=1015 span=101.4s length=87.2m max_dist_from_start=35.5m drift_trans=3490.54cm drift_rot=22.61deg (40.015% of length) OK
[demo] RGB map: /data/out/degenerate_seq_02/rgb_pt.pcd, POINTS 4103037
[demo] meshing took 99 s
-rw-r--r-- 1 root root 40641603 Dec 11 01:58 /data/out/degenerate_seq_02/textured_mesh.ply
[demo] RESULT: PASS
```

Mesh: `Mesh saved: 967258 vertices, 1935784 faces`.

| degenerate_seq_02 (closed loop) | drift trans | drift rot |
|---|---|---|
| R3LIVE paper (ArUco ground truth) | 4.57 cm | 1.62 deg |
| R3LIVE, this run | 6.70 cm | 0.91 deg |
| R3LIVE, ICRA 2022 replication runs 1-3 | 7.4-8.5 cm | 0.84-1.03 deg |
| FAST-LIO2 (LiDAR-inertial only), this run | 3490.5 cm | 22.61 deg |

## How to reproduce

```bash
git clone -b osrr-replication-ral2021 https://github.com/OpenSourceRoboticsRepos/hku-mars__r3live.git
cd hku-mars__r3live
docker build --progress=plain -t osrr/hku-mars__r3live:demo .
mkdir -p <data>     # degenerate_seq_02 (887 MB) is downloaded and converted here on the first run
docker run --rm --name osrr_r3live --cpus=3 -e NVIDIA_VISIBLE_DEVICES=void -e ROS_DOMAIN_ID=81 -e ROS_PORT=11381 \
    -v <data>:/data osrr/hku-mars__r3live:demo
# options: -e ALGOS=r3live | "r3live fastlio";  -e RATE=0.5;  -e MESH=0;  -e SEQ=<other R3LIVE sequence>
```

Outputs go to `<data>/out/degenerate_seq_02/` (TUM trajectories, logs, `rgb_pt.pcd`, `textured_mesh.ply`). A full run
takes ~11 min. Local logs: `/data/ecervera/replication_scratch/hku-mars__r3live/` (`build_ral.log`, `run_ral1.log`, `data_ral/`).

## Limitations / notes

- **Paper/code mismatch.** This entry's paper is R2LIVE (RAL 2021), but the code is R3LIVE, the successor. R3LIVE
  changes the visual subsystem: it uses a photometric/RGB map instead of R2LIVE's sliding-window VIO with factor
  graph. The demo shows the shared claim (LiDAR-inertial-visual fusion survives LiDAR-degenerate scenes where LIO
  alone fails). It does not reproduce R2LIVE's own numbers. The R2LIVE paper's sequences and the
  `hku-mars/r2live` code were not used.
- The drift metric assumes the device returns exactly to its start pose. The paper uses ArUco ground truth.
  Results vary by about 1-2 cm between runs because of multithreading.
- The data come from a third-party ROS 2 conversion on Hugging Face. Message md5sums and counts match the
  originals; the bytes were not compared.
- FAST-LIO2 is a baseline I added (Avia config, `blind=0.5`), not a tuned comparison.
- CPU only. There is no GPU code. Replay runs at 0.5x.
