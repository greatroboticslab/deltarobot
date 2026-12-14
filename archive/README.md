# archive/ — the base code, kept in case we need it

Nothing in here is used by the running system. It is kept so you can always compare against, or return to, the code as it was before the upgrade.

## `base_code_deltarobot_repo/`
The two files that were in the root of this repository (`greatroboticslab/deltarobot`, commit `58ab508`) before the upgrade, **byte for byte unchanged** (they were moved, not edited):

| File | What it is |
|---|---|
| `Delta_Robot_GUI.py` | The original Tkinter control GUI. No workspace limits, `Steps/rev` default 3200 (ignores the 47:1 gearbox), a "Camera Tracking" mode that moves to random points. Replaced by `gui/Delta_Robot_GUI.py` (PyQt6); the Tk version with a view-only camera tab is still at `gui/Delta_Robot_GUI_tkinter.py`. |
| `Delta_Robot_ESP32.ino` | The original ESP32 firmware (constant speed, homing direction +1, `Z` replies `HOMED`). Replaced by `firmware/Delta_Robot_ESP32/Delta_Robot_ESP32.ino` (version 2). |

## `earlier_versions/`
Other older or parallel versions of files that were supplied along with the base code:

| File | What it is |
|---|---|
| `delta_robot_combined_v3.py` | A larger, older-or-parallel GUI: has the **workspace box**, a simulated depth map / point-of-interest tour and a "Live Camera (Pi)" tab. Its workspace-box safety check was ported into the new GUI. |
| `delta_robot_esp32_older_with_Z_ZEROED.ino` | An earlier firmware: homing direction `-1`, `Z` refuses to run while moving and replies `ZEROED`. |
| `camera_client.py` | Original GUI-side stream client (replaced by `gui/camera_client.py`). |
| `pi_camera_server_original_fake_depth.py` | Original Pi server. Its "depth" is a fake colourised brightness image; it opens the camera once per client. Replaced by `pi/pi_camera_server.py`. |
| `main_harvester.py` | Old all-in-one Pi script (YOLO + stereo + ESP32 serial + placeholder kinematics). It moves the robot on **any** YOLO detection, including people. **Do not run it.** |
