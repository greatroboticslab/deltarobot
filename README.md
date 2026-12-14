# Delta Robot — strawberry-harvesting delta robot

A 3-armed **delta robot** that finds strawberries with a stereo depth camera and a YOLO neural network, and picks them with a vacuum gripper.
This repository holds everything: the **PC control program** (`gui/`), the **Raspberry Pi vision server** (`pi/`), the **ESP32 motor firmware** (`firmware/`), the documentation (`docs/`),
and the **original base code** (`archive/`), kept in case it is needed.

![How the pieces fit together](docs/architecture.svg)

**The rule that keeps it simple and safe: the Pi only looks, the PC only decides, the ESP32 only moves.** Only the PC talks to the ESP32; the Pi never sends motor commands.

> **The motors are NEMA 23 with 47:1 gearboxes and can hurt you.** Read [Safety](#safety--read-first) before powering anything.

## Where the project stands (short version)
| Done | Not done yet |
|---|---|
| Stereo camera working on the Pi, **depth calibrated** (RMS 0.39 px, ruler check passed), streaming to the GUI | A strawberry YOLO model (none exists; stock YOLO sees people, so the system refuses to pick) |
| **ESP32 wired to the three motor drivers and motors** (owner-reported) | Validating homing and the first real movements; measuring the real geometry |
| New PyQt6 GUI with an always-visible E-STOP, simulated ESP32 and simulated camera | Camera -> robot and home-angle calibration on the real machine |
| Calibration wizards, automatic-picking state machine (dry run by default), firmware v2 (acceleration, vacuum, safer homing) — all **tested in simulation** | Flashing/bench-testing firmware v2; vacuum hardware; hardware E-stop |
| Full documentation | **The SAC (reinforcement-learning) policy** — where the owner left off; not in this repo yet |

Full list and the suggested order of work: **[docs/NEXT_STEPS.md](docs/NEXT_STEPS.md)**.

## The story so far
1. **Original code** (this repository's first version): a Tkinter GUI and an ESP32 firmware that moves three steppers (kept untouched in `archive/base_code_deltarobot_repo/`). A review found real risks: no workspace limits, a wrong default steps-per-revolution (ignores the 47:1 gearbox), a "tracking" mode that moves to random points, and a firmware that cannot accelerate and mishandles commands during homing (`docs/PHASE1_REVIEW.md`).
2. **Camera:** the planned Arducam ToF camera turned out not to be connected. The Pi has a **USB stereo camera** (two ~1 MP global-shutter eyes, grayscale). The vision server was written around stereo depth (rectification + StereoSGBM), tested, run on the real Pi and **calibrated** with a printed checkerboard. Pictures, depth and detections stream to the PC.
3. **PC program:** rebuilt in PyQt6 with a safety core that has no GUI dependency, so it can be tested without hardware: workspace box, unreachable-target and joint-limit checks, a single command in flight, position-unknown rules, a latched E-STOP on every page, timeouts. A **simulated ESP32** (which reproduces the old firmware's quirks) and a **simulated camera** let everything be tried with no hardware.
4. **Calibration tools** in the GUI: a home wizard (arm directions, home angles, forward kinematics) and a camera -> robot wizard (Kabsch fit, with the Pi measuring the 3D point you click).
5. **Automatic picking:** a state machine (stable detections, closest-first, approach / descend / vacuum / lift / carry / release) that refuses anything but an allowed strawberry class and ends safely (vacuum off) on any problem. Tested in simulation only; default is a **dry run**.
6. **Firmware v2:** trapezoidal acceleration, `V 1` / `V 0` vacuum on GPIO 17, queued commands and debounced limit switches during homing, a timer bug fix. Tested on a PC with a fake Arduino core (53 checks).
7. **Hardware (owner-reported):** the ESP32 is fully connected to the DM542T drivers and motors. **Next:** first real movements, the strawberry model, and the SAC policy work.

## Start here (no robot needed)
You can run the whole PC program with **simulated hardware**; nothing real can move.
```
git clone https://github.com/greatroboticslab/deltarobot
cd deltarobot
python -m venv venv && venv\Scripts\activate          # Windows  (Linux/macOS: source venv/bin/activate)
pip install -r gui/requirements.txt
python gui/Delta_Robot_GUI.py --sim-esp32
```
1. Press **Connect** ("Simulated ESP32" is ticked), then **Enable motors**, then **HOME**.
2. **Operations**: move to an XYZ point or jog. **Camera**: tick *Simulated camera (test mode)* and Connect to see fake detections.
3. Press the red **EMERGENCY STOP** (or Esc) to see what a stop does. It is on every page. Screenshots: `docs/screenshots/`.

## Setting up the real system
| Step | Guide |
|---|---|
| Raspberry Pi: network link, code, Python environment, first tests, run at boot | **[docs/RASPBERRY_PI_SETUP.md](docs/RASPBERRY_PI_SETUP.md)** |
| Camera: identify, test, mount, stereo calibration, depth tuning | **[docs/CAMERA_SETUP.md](docs/CAMERA_SETUP.md)** |
| ESP32: wiring, flashing, bench test, tuning | [docs/FIRMWARE.md](docs/FIRMWARE.md), [docs/WIRING.md](docs/WIRING.md) |
| Robot + camera -> robot calibration | [docs/CALIBRATION.md](docs/CALIBRATION.md) |
| Strawberry detector (collect, label, train, deploy) | [docs/YOLO_TRAINING.md](docs/YOLO_TRAINING.md) |
| Using the program | [docs/GUI.md](docs/GUI.md), [docs/HARVEST.md](docs/HARVEST.md) |
| Something is wrong | [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) |

Do them in this order: Pi -> camera + stereo calibration -> ESP32 (motor power OFF) -> GUI calibration -> YOLO model -> dry-run picking.

## What is where
```
deltarobot/
├── README.md, CLAUDE.md, .gitignore, .gitattributes
├── gui/                  PC program (PyQt6)
│   ├── Delta_Robot_GUI.py        start this (--sim-esp32 for simulation)
│   ├── delta_gui/core/           NO Qt: kinematics, robot controller (ALL motion safety), serial link + simulated ESP32,
│   │                             settings, calibration maths, harvest state machine
│   ├── delta_gui/ui/             Qt: theme, main window, pages (operations, camera, calibration, harvest, debug, settings), wizards
│   ├── camera_client.py          reads the Pi's stream and sends PROBE requests
│   ├── Delta_Robot_GUI_tkinter.py   the previous Tkinter GUI (+ view-only camera tab), kept until the new one is proven
│   └── tests/                    automated tests, no hardware needed
├── pi/                   Raspberry Pi vision server
│   ├── pi_camera_server.py       capture -> stereo depth -> YOLO -> stream (protocol documented at the top)
│   ├── config.yaml               camera, depth range, YOLO model + allowed classes, ports
│   ├── calibrate_stereo.py, calib_capture.py, make_checkerboard.py, checkerboard_9x6_25mm_letter.svg   stereo calibration
│   ├── camera_check.py, tof/     camera diagnostics (tof/ is only for an optional ToF camera)
│   ├── fake_camera.py, tests/    pretend camera + self-tests
│   ├── requirements*.txt         core / YOLO / ToF packages
│   └── delta-vision.service, install_service.sh   run at boot (you run the installer; it uses sudo)
├── firmware/             ESP32
│   ├── Delta_Robot_ESP32/Delta_Robot_ESP32.ino   version 2
│   └── tests/                    compiles the real firmware on a PC with a fake Arduino core and tests it (needs g++)
├── docs/                 all documentation + screenshots + architecture.svg
└── archive/              the base code this work started from, untouched (see archive/README.md)
```

## Hardware
* Raspberry Pi 5 (8 GB), USB stereo camera "3D Global Shutter Camera" (`32e4:9282`), grayscale, 1280x480 side by side.
* Windows PC running the GUI. ESP32 on USB (Wi-Fi planned later). 3x DM542T drivers (DIP switches 3, 4, 7, 8 ON = 3200 pulses/rev by the standard table: **check the label**), 3x NEMA 23, **47:1 gearboxes** -> 150 400 steps per arm turn = 417.78 steps/degree.
* Geometry (**unverified**, measure it): base radius 76.2 mm, effector radius 50 mm, bicep 150 mm, forearm 280 mm. Workspace default +-100 mm in X and Y, Z -350..-210 mm.
* Vacuum gripper: planned, GPIO 17 active HIGH. Camera: 70-93 cm from the plants, mounted at an angle.

## Safety — read first
* **Keep your hand on the motor power switch** whenever the robot can move. The GUI's EMERGENCY STOP is a **software** stop (sends `STOP`, vacuum off, then drivers off). If the cable, PC or ESP32 hangs it stops nothing. A hardware E-stop that cuts driver power is planned and strongly recommended.
* **Never press HOME or start picking until you can cut power.** Homing is unvalidated on this machine.
* "Disable motors" and the E-STOP's driver-off let the arms **sag or fall**.
* After any manual/raw move, reset or lost reply the GUI marks the position **unknown** and refuses XYZ moves until you home. Keep it that way.
* Automatic picking only targets an **allowed strawberry class**, only with valid calibrations, refuses stock YOLO, asks before every run, and defaults to a dry run.
* Do not flash the ESP32 with the robot powered (docs/FIRMWARE.md).

## Tests (no hardware needed)
```
cd pi  && python tests/test_server_fake.py       # and the other files in pi/tests
cd gui && python tests/test_core_robot.py        # and the other files in gui/tests (GUI tests need PyQt6)
sh firmware/tests/run_tests.sh                   # needs g++
```
Each prints `ALL TESTS PASSED`.

## Licences and credits
Uses Ultralytics YOLO (**AGPL-3.0**), PyQt6 (**GPL-3.0**), NumPy, OpenCV, PyYAML and pyserial. **This repository has no `LICENSE` file yet**; see [docs/LICENSES.md](docs/LICENSES.md) for the third-party terms and the choice to make. *(Not legal advice.)*
