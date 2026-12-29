# CLAUDE.md

OCC-VO (ICRA 2024): visual odometry and semantic mapping by registering 3D semantic occupancy grids. The network that
makes the grids (TPV-Former) is not in this repository; the authors publish its output for the 150 nuScenes validation scenes.

## Run
`python run.py --input sample/occupancy/scene-0101 --output_traj output --output_map output`. Optional: `--trans_init <gt.kitti>`
(start motion from the first two ground-truth poses), `--pres_map ""` (no presentation map, same trajectory, faster).
Any non-empty value of the `type=bool` options is True. Evaluate with `evo_ape kitti <gt> <traj> -a`.

## Architecture
- `run.py`: reads `<n>.npy` (rows x, y, z, label), calls `OCC_VO` per frame, writes KITTI poses with z set to 0.
- `OCC_VO.py`: `registration_icp` = coarse GICP, Dynamic Object Filter (`filter_dynamic`, DBSCAN), fine GICP, `update_map`
  (voxel average and Voxel PFilter, a Python loop that takes much of the time).
- The Semantic Label Filter is not in the Python code: it is compiled into the authors' Open3D wheel. Labels appear to
  reach it as point colours. Plain Open3D runs without that filter.

## Docker
- `Dockerfile`: Python 3.8, authors' wheel fetched from their Drive folder at build time (sha256 checked), CPU only.
- `docker/run_demo.sh [occ gt out]`: `run_scenes.py` (resumable, `VARIANT=main|init|...`, `JOBS`, `MINUTES`), then `evaluate.py`.
- `docker/run_one.py`: runs `run.py` unmodified and also records poses before z is zeroed; has untested ablation switches.
- `docker/fetch_data.sh <dir>`: the 150 scenes and ground truth (derived from nuScenes, non-commercial terms; not in the image).
