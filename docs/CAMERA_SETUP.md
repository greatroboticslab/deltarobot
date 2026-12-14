# Camera setup and depth calibration

## 1. What the camera is
`lsusb` on the Pi shows **`32e4:9282` "3D Global Shutter Camera"**: a standard UVC webcam (`/dev/video0`) with **two global-shutter eyes side by side** in one picture, about 1 MP each.
It is most likely the "1.0-megapixel USB camera, model no. 202511028880000100" that was ordered. It is **monochrome (grayscale)**: it can find strawberries but **cannot tell ripe from unripe**; that needs a colour camera.
There is **no ToF camera and no CSI camera** on this Pi. (An Arducam ToF camera was the first plan; the appendix keeps those notes in case one is ever added.)

Modes it advertises (one frame = both eyes): 640x240, **1280x480** (each eye 640x480), 1600x600, 2560x720, 2560x800 (each eye about 1 MP).
MJPG supports all of them up to 120 fps; **YUYV** (uncompressed) only up to 15 fps at 1280x480.

## 2. Plug it in correctly
* Use a blue **USB 3** port on the Pi and a short, good cable. Check `lsusb -t`: the camera should show `5000M` (USB 3), not `480M`.
* Check power: `vcgencmd get_throttled` -> `throttled=0x0`. The camera draws up to 500 mA; an under-voltage Pi gives broken frames and dropouts.
* **Take the lens caps off and light the scene.** With the caps on, the dark noisy frames looked like broken JPEGs in MJPG mode (this was misdiagnosed as a cable/power fault at first). With light the pictures were clean.

## 3. Test it: `camera_check.py`
On the Pi, venv active, **service stopped** (only one program may open the camera):
```
cd ~/Delta_Robot/pi
python camera_check.py --only 1280x480     # quick: three frame rates for one size
python camera_check.py                     # full table, 1-2 minutes
```
It prints, per mode: the **real frame size** received, the **real fps**, whether the picture is grayscale, and a **corrupt** count (should be 0). Rows marked `BROKEN FRAMES` are unusable.
It saves left/right pictures to `pi/camera_check_out/`; copy them to look at: `scp deltarobot@192.168.137.128:Delta_Robot/pi/camera_check_out/*.png .`
**Chosen setting (in `pi/config.yaml`): 1280x480, YUYV, 15 fps.** YUYV cannot have JPEG damage, so it is the safe default; 15 fps is this camera's limit in that format. Compare MJPG with `camera_check.py` if you need more speed.

## 4. Mounting (what was decided)
* The camera looks at the plants **from an angle (not straight down)**, **70 cm to 93 cm** away, measured along the line of sight (as the crow flies). With margin, plan for 55-100 cm.
* The depth the server reports is **Z along the optical axis**; it is about 13 % smaller than the line-of-sight distance at the corners of the picture.
* **Fix the camera rigidly.** Any bump after calibration changes the geometry: redo the stereo calibration and the camera -> robot calibration (CALIBRATION.md).
* Avoid direct sun and glare on leaves; matte, textured surfaces give the best depth. A plain shiny or textureless surface gives holes (null depth).

## 5. Stereo calibration (done on this camera)
Stereo calibration turns pixel shifts between the eyes into millimetres. It needs a printed checkerboard (inner corners 9x6, square 25 mm): `pi/checkerboard_9x6_25mm_letter.svg`.
1. **Print at 100 % ("Actual size", not "fit to page")**, glue flat onto a rigid board, and **measure one square with a ruler**: that number goes into `--square-mm`.
2. Stop the service. On the Pi: `python pi_camera_server.py --calibrate-capture`. Watch it in the GUI **Camera** page (or `http://<pi>:5000`): both eyes with the detected corners. A pair is saved automatically when the whole board is
   seen in both eyes, held still, and moved since the last pair. **Coverage is enforced:** it needs 30 pairs and the board must have been seen in all nine parts of the picture (3x3 grid); tilt the board +-30 degrees; use distances of about 25-60 cm.
   When it says **DONE**, press Ctrl+C.
3. `python calibrate_stereo.py solve --square-mm 25 --work-range 550 1000` (use your measured square and your near/far distances in mm). Aim for **stereo RMS under about 0.5 px**. It prints the measured **baseline**
   (compare with a ruler) and recommends `min_disparity` / `num_disparities` for your working range. It writes `pi/calibration/stereo_calib.npz`, which the server loads automatically; the stream then says `"calibrated": true`.
4. **Ruler check:** put a flat, textured object at a measured distance and compare with the Camera page's *centre distance* (or `http://<pi>:5000/status` -> `center_probe`). More than about 2 % off: redo the calibration.

**Result obtained on this project's camera** (640x480 per eye, 25 mm squares): 22 of 30 pairs used, **stereo RMS 0.391 px**, row error 0.160 px, **focal length 726.3 px, baseline 62.24 mm**, principal point (386.3, 227.2) after rectification.
The ruler check at the working distance **passed**. Owner confirms depth calibration is complete. Files: `pi/calibration/stereo_calib.npz`, `stereo_calib_report.txt`, `rectify_check.jpg` (kept on the Pi; copy and commit the `.npz`).

## 6. Depth search range and speed
The matcher searches disparities `min_disparity .. min_disparity + num_disparities - 1`; distance is `Z = focal_px x baseline_mm / disparity`. For 55-100 cm with focal 726 and baseline 62.2 mm that is about 45-82 px, so the config uses
`min_disparity: 32`, `num_disparities: 64` (sees roughly 476-1413 mm), half the cost of the first 128. A **left-edge band about one search range wide has no depth by design.**

| Distance | 1 px of disparity is about | Typical error seen |
|---|---|---|
| 70 cm | 11 mm | 3-6 mm |
| 93 cm | 19 mm | |

A 30 mm strawberry is about 31 px wide at 70 cm in a 640x480 eye. Speed: about **6 fps** was measured for capture + SGBM without YOLO (not yet tuned: try a smaller search range, `block_size`, the `bm` matcher, or a lower picture size; remember each size needs its own calibration).

## 7. Camera -> robot
The robot needs to know where the camera sits relative to it. That is a separate calibration done from the GUI (Calibration -> Camera -> robot, using the Pi's `PROBE` request): see [CALIBRATION.md](CALIBRATION.md).

## 8. Troubleshooting
| Symptom | Cause / fix |
|---|---|
| Broken or noisy pictures | Lens caps on or too dark; USB 2 port or bad cable; under-voltage. Use YUYV 1280x480. |
| `camera busy` / cannot open | Another program has it: `sudo systemctl stop delta-vision`; or a second server is running. |
| "UNCALIBRATED" | No `pi/calibration/stereo_calib.npz`: do section 5. |
| Z off by several % | Wrong `--square-mm` (measure the printed square), or a poor calibration: redo it. |
| Depth null on a detection | Too few valid depth pixels in the box (`min_valid_fraction`), outside `min_z_mm`/`max_z_mm`, glare or a textureless surface, or in the left-edge band. |
| Calibration capture never says DONE | Cover all nine regions; keep the board flat and still; avoid glare; pairs must be 25 px apart. |
| Slow stream | See section 6. The GUI shows server fps on the Camera page. |

## Appendix: if you ever get an Arducam ToF camera
Not needed now. The tools exist: `pi/tof/tof_check.py` (headless test: resolution, intrinsics, fps, centre distance, flat-wall check, saves depth/confidence/amplitude pictures).
* USB ToF: no boot-file change is needed; it needs its **own 5 V / 2 A supply**. CSI ToF: needs a device-tree overlay (`dtoverlay=arducam-pivariety,cam0` or `cam1` in `/boot/firmware/config.txt`, back it up first, **[sudo] + reboot**; ask before doing it).
* **Do not run the vendor's `Install_dependencies.sh`**: it edits `/boot/firmware/config.txt`, sets `camera_auto_detect=0`, adds a third-party apt repository and uses `sudo pip`. Use the self-contained PyPI wheel instead (`pi/tof/setup_venv.sh` does).
* Verify on the hardware: range units (the vendor examples disagree), whether depth is Z or radial, and that the picture is not mirrored (`--hflip 1`). The ToF SDK repository has no licence: reference only.
