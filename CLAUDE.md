# CLAUDE.md

## What this is

ForceCapture: the data-collection and post-processing code of the hand-held force-motion
capture system in *ForceMimic: Force-Centric Imitation Learning with Force-Motion Capture
System for Contact-Rich Manipulation* (Liu et al., ICRA 2025). A 3D-printed tool carries a
6-axis F/T sensor (ATI-protocol, Flexiv in the paper) with a peeler, a T265 tracking camera on
the tool and one on the gripper part, and an angle encoder for the gripper width; an L515
records the scene. The output is a merged HDF5 of point clouds + tool/gripper poses + contact
wrench + gripper width (obs/action windows) used to train HybridIL (separate repository).
`main` is the fixed-tool version; branch `gripper` is the gripper version.

## Layout

- `tare_pyft.py` – F/T payload calibration: tool waved in many orientations; least squares
  (r3kit `LinearMFTarer`/`LinearFTarer`/`LinearCTTarer`) for mass m, force bias f0, centre of
  mass c, torque bias t0 -> `tare_pyft.json`. Live branch needs T265 + F/T sensor; if
  `--save_path` exists it reloads the saved logs (offline branch) and ends with an open3d viewer.
- `test_tare_pyft.py`, `collect_data.py` – live only (T265 x2, L515, F/T over UDP, encoder
  over serial; keyboard driven via pynput).
- `visualize_data.py` – interactive replay and stage annotation (`annotation.json`).
- `create_hdf5.py` – per recording: sync all streams to L515 frames, T265 poses -> L515 frame
  (`configs/pose.py` calibration), gravity/bias compensation `PyATI.raw2tare`, encoder unwrap
  `Angler.raw2angle`, depth -> point cloud, workspace clipping, voxelisation, resampling;
  one HDF5 per annotated stage (`grasp_NN`, `shave_NN`, `turn_NN`).
- `merge_hdf5.py` – merge stage files, delta filter (position/force thresholds), obs/action
  index windows (`num_o`, `num_a`, `num_aa`, padding).
- `visualize_hdf5.py`, `visualize_merge.py` – open3d + pynput viewers (without `--sample`, visualize_merge.py prints
  attributes and windows and plays every demo back, quits at the end).
- `configs/*.txt` – configargparse files; `configs/pose.py` – rig extrinsics and workspaces.
- `utils/` – stage search, point cloud helpers, transforms. `objs/` – tool meshes.
- `r3kit/` – submodule (git@ URL) with device drivers and the tare solvers.

## Build / run (native)

```bash
git clone https://github.com/ForceMimic/forcecapture.git && cd forcecapture
git clone https://github.com/ForceMimic/r3kit.git && git -C r3kit checkout 4ad621a
pip install -e r3kit && pip install -r requirements.txt configargparse tqdm
python create_hdf5.py --config configs/hdf5.txt      # needs a recording
python merge_hdf5.py --config configs/merge.txt
```

Released data: `zucchini_shave.hdf5` (merged, 139 shave demos, 9.65 GB) and the converter
`cvt_robomimic.py` on the authors' Google Drive (link in README).

## Docker (replication)

- `Dockerfile` – python:3.10-slim, r3kit pinned to the submodule commit, open3d 0.18,
  pyrealsense2 2.53.1, Xvfb (pynput needs an X server at import). Non-root user.
- `docker/run_demo.py` – default CMD. Part 1: synthetic recording with ground truth
  (`docker/synthetic.py`) through `tare_pyft.py` (offline) -> `create_hdf5.py` ->
  `merge_hdf5.py` -> `visualize_merge.py`, checked against the truth. Part 2: the released
  `zucchini_shave.hdf5` read by HTTP range requests (no full download), all demos checked
  for window/filter consistency, 2 demos copied locally and run through `visualize_merge.py`
  and the authors' `cvt_robomimic.py`. Prints `[demo] RESULT: PASS|FAIL`.
- `docker/fc_shim.py` – runs an upstream script unmodified (adds repo to `sys.path`, stubs
  the blocking `open3d` viewer).

```bash
docker build -t osrr/forcemimic__forcecapture:demo .
docker run --rm --cpus=3 -e NVIDIA_VISIBLE_DEVICES=void osrr/forcemimic__forcecapture:demo
# offline: -e DEMO_REAL=0 ; local copy: -v <data>:/data -e DEMO_REAL_HDF5=/data/zucchini_shave.hdf5
```

What needs the device: `collect_data.py`, the live branch of `tare_pyft.py`,
`test_tare_pyft.py`; the viewers need a display.
