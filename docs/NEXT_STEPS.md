# Where the project stands and what to do next

Status as of December 2026. "Owner-reported" means the project owner told the assistant this; it has not been re-checked from the code side.

## What is done
| Area | State |
|---|---|
| Stereo depth on the Pi (rectification + StereoSGBM, streaming J/V/D to the GUI, PROBE requests) | **Done and run on the real camera.** Calibrated (RMS 0.391 px, baseline 62.24 mm, focal 726.3 px), ruler check passed, about 6 fps. **Owner-reported: depth calibration is complete.** |
| ESP32 and motor drivers | **Owner-reported: the ESP32 is fully wired to the three DM542T drivers and motors.** Pins: STEP 25/26/27, DIR 32/33/4, ENA 5/18/19, limit switches 21/22/23, vacuum GPIO 17 (see WIRING.md). |
| ESP32 firmware v2 (acceleration, vacuum `V 1`/`V 0`, safer homing) | Written and passes 53 host-side tests. **Flashing status needs confirming:** the assistant never flashed it; the robot may still run the older firmware in `archive/`. |
| PC control program (PyQt6), E-STOP on every page, simulated ESP32 and camera | Built, tested in simulation. Streaming from the real Pi to the GUI was confirmed by the owner. **Not yet confirmed on the real robot.** |
| Calibration wizards (home angles, camera -> robot) | Built, tested in simulation with known answers. Not yet used on the real robot. |
| Automatic picking state machine | Built, tested in simulation. Dry run by default. Never moved the real robot. |
| Documentation | README, Pi and camera setup, calibration, firmware, protocol, GUI, harvest, YOLO training, troubleshooting, licences. |

## What is NOT done
* **No strawberry YOLO model** (stock YOLO has no strawberry class; the system refuses to pick). `ultralytics` is not installed on the Pi.
* **Camera -> robot calibration** and **home-angle calibration** on the real machine.
* **Measured geometry**: effector radius (50 mm), arm lengths (150 / 280 mm), base radius (76.2 mm), arm-angle limits (-30..80), step rate (4000/s) are still guesses.
* **Homing is unvalidated** on this machine. **Hardware E-stop** is only planned (the GUI's E-STOP is software).
* **Vacuum hardware** is not built. **The speed of the Pi pipeline** (about 6 fps) is not tuned. The Pi's occasional network drop-outs are undiagnosed.
* **SAC policy** (see below): not in this repository.
* No licence has been chosen for this repository.

## Suggested order of work
1. **Confirm the firmware.** Decide which firmware is on the ESP32. To use v2: motor power OFF, flash, bench test (docs/FIRMWARE.md). Check the DM542T DIP table matches 3200 pulses/rev and all three drivers match.
2. **First movements with a hand on the power switch**, in the GUI (not simulated): enable motors, jog 5 mm, check each arm's direction with the home wizard's nudge test, then validate homing.
3. **Measure and enter the geometry** (CALIBRATION.md section 0). Run the **home wizard** and the **camera -> robot wizard**. Commit the resulting `settings.json` values you want to keep (they live in `~/.delta_robot/settings.json` on the PC).
4. **Commit the stereo calibration** (`pi/calibration/stereo_calib.npz`) so it is not lost with the SD card.
5. **Build a strawberry model**: collect pictures with the real camera, label, train on Colab, put it on the Pi (YOLO_TRAINING.md). Colour matters for ripeness: consider a colour camera later.
6. **Dry-run picking** (no vacuum) on the Harvest page; tune `grasp_offset_mm`, hover height and drop point; then build and wire the vacuum and enable it.
7. **Hardware E-stop** that cuts driver power. 8. **Tune pipeline speed** and decide whether the lighting/mounting needs to change.
9. **Choose a licence** for the repository (docs/LICENSES.md).

## The SAC policy (where the owner says they left off)
**SAC = Soft Actor-Critic**, a reinforcement-learning algorithm for continuous control. The owner recalls having been in the middle of building a SAC policy for the robot. **No SAC code, environment, weights or notes exist in this repository or in its earlier history** (the repository held only the Tkinter GUI and the ESP32 firmware), so nothing about it was ported and nothing here is a claim about how far it got.
If that work exists elsewhere (another computer, branch, Colab notebook or drive folder), **add it under a new `sac/` folder** and link it from the README. Also decide what the policy is for, because that changes the design: for example learning a smooth approach/descent motion to a berry, or compensating for calibration error and mechanical play.

A sound way to proceed, built on what already exists (this is a proposal, not something that has been built):
1. **Decide whether RL is needed.** Inverse kinematics + the move planner already reach any allowed XYZ. Write down the metric the policy must beat (e.g. positioning error in mm, cycle time, vibration).
2. **Simulation first.** The Qt-free code in `gui/delta_gui/core/` (`kinematics.py` with inverse/forward kinematics, `Workspace`, joint-limit checks; `link.py` with a simulated ESP32) is a ready-made simulator. Wrap it as a Gymnasium environment:
   observation = current XYZ, target XYZ (and velocity); action = small XYZ step clipped to a few mm; reward = -distance to target, penalties for leaving the workspace, hitting joint limits or jerky motion; episode ends on success, violation or a step limit.
3. **Train with an established library** (e.g. Stable-Baselines3 `SAC`, PyTorch), fixed random seeds, logged curves, evaluation episodes against the IK baseline. Keep weights and datasets **out of git** (`.gitignore` blocks `*.pt`, `*.pth`).
4. **Make the simulation honest**: add noise equal to the calibration error (a few mm), the step-rate and acceleration limits, command latency, and randomise geometry within the measurement uncertainty.
5. **Deploy behind the safety layer.** The policy may only *propose* a target; it must go through `Robot.check_target` and `Robot.move_xyz` (workspace box, reachability, joint limits, busy flag, position-valid) like every other move, with an action-size cap and the E-STOP always live. Run it first on the simulated ESP32, then on the real robot at low speed with a hand on the power switch.
6. **Never train online on the real robot.** An exploring policy will try unsafe actions.
