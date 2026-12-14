# Licences and credits  (not legal advice)

**This repository has no `LICENSE` file yet.** Choosing one is a decision for the lab. (The same code was developed in a personal repository under GPL-3.0; that licence was **not** copied here, because the licence of this repository is not the author's alone to set.)
The files in `archive/base_code_deltarobot_repo/` are this repository's own earlier code and keep whatever terms the lab applies.

| Component | Licence | How it is used here |
|---|---|---|
| **Ultralytics YOLO** (`ultralytics` package, YOLO weights) | **AGPL-3.0** (an Enterprise licence is sold separately) | Imported as a library by `pi/pi_camera_server.py` when detection is enabled; used to train your model. Using it privately is fine. If you **distribute** a program that includes it, or let others use it **over a network**, AGPL requires you to offer the complete corresponding source under AGPL-3.0. Weights you train from Ultralytics models are best treated as AGPL-3.0 too. |
| **PyQt6** | GPL v3 / commercial (Riverbank) | The GUI imports PyQt6. Distributing the GUI (e.g. as an .exe) means the GPL v3 (or a commercial PyQt licence) applies. Qt for Python (**PySide6**, LGPL) is the usual alternative if this matters. |
| NumPy, OpenCV (`opencv-python`), PyYAML, pyserial, Pillow | BSD / Apache-2.0 / MIT / HPND style, permissive | Normal dependencies. Keep their notices if you redistribute. |
| **PyQt-on-camera / "PC CamTouch"** (hoangnv170752, PC CamTouch Team) | MIT | Used only as a *reference* for GUI structure/style; no code copied. |
| **Arducam_tof_camera** (ArduCAM) | **No licence file** | Reference only; **no code copied**. The `ArducamDepthCamera` wheel is installed from PyPI under its own terms (only needed if a ToF camera is ever connected). |
| **greatroboticslab/deltarobot** (this repository, earlier code) | the lab's choice | The original Tkinter GUI and ESP32 firmware this work upgrades (kept untouched in `archive/base_code_deltarobot_repo/`), plus older versions in `archive/earlier_versions/`. |
| **Roboflow, CVAT, Google Colab** | their terms | Only if you use them for labelling/training. Do not upload private images. |

## Choosing a licence for this repository (open decision)
* Because of **Ultralytics AGPL-3.0** and **PyQt6 GPL-3.0**, GPL-3.0 (or AGPL-3.0) is the consistent choice for this project. AGPL-3.0 (Ultralytics, used on the Pi) additionally covers *network use*:
  if you offer the Pi vision server to other people over a network, offer them its source as AGPL-3.0 requires. GPL-3.0 and AGPL-3.0 code can be combined.
* A permissive licence (MIT/Apache-2.0) is possible only if you keep the AGPL/GPL parts replaceable (e.g. ship without ultralytics, use PySide6) and say so clearly.
* If this is coursework or lab work, check the rules of your school or lab before choosing.

## Never committed
`.gitignore` blocks model weights (`*.pt`, `.onnx`, ...), datasets, videos, keys, `.env` and `third_party/`. The unrelated `irrBot-version1.ino` in the repo root contains Wi-Fi
credentials that were already committed by someone else: that file is **not part of this project** and was not touched, but those credentials should be rotated and removed from history.
