# Raspberry Pi setup (vision server)

The Pi does **vision only**: camera -> stereo depth -> (YOLO) -> stream to the PC. It never moves a motor. Only the PC program talks to the ESP32.
This guide is what was actually done on this project's Pi, in order. Anything marked **[sudo]** changes the system: read it first, and do it yourself.
Camera details (identifying it, modes, calibration) are in [CAMERA_SETUP.md](CAMERA_SETUP.md).

## 0. What this project's Pi is
| Item | Value |
|---|---|
| Board | Raspberry Pi 5, 8 GB. Use the **official 27 W power supply** (a weak supply gives random USB drops and lost network). |
| OS | Raspberry Pi OS based on **Debian 13 "trixie"**, Python **3.13.5** |
| Login | user `deltarobot`, host name `deltapi` (so `deltapi.local` sometimes works) |
| Address used | **192.168.137.128**, over an Ethernet cable to the Windows PC (see 1). It can change: use the IP you actually find |
| Camera | USB stereo camera, `/dev/video0` (see CAMERA_SETUP.md). No CSI camera, no ToF camera was found. |
| Ports served | TCP **8485** (the GUI's stream) and HTTP **5000** (browser viewer) |

## 1. Connect the Pi to the Windows PC (Ethernet + Internet Connection Sharing)
This is how the PC and Pi were linked: one Ethernet cable, and Windows shares its Wi-Fi Internet with the Pi.
1. Plug an Ethernet cable from the PC to the Pi. Power the Pi.
2. On Windows: *Settings -> Network & Internet -> Advanced network settings -> More network adapter options*. Right-click the adapter that has Internet (usually **Wi-Fi**) -> *Properties* -> **Sharing** tab ->
   tick *Allow other network users to connect through this computer's Internet connection*, choose the **Ethernet** adapter in the list -> OK.
   Windows gives that Ethernet adapter the address `192.168.137.1` and hands the Pi an address like `192.168.137.x`.
3. Find the Pi: in PowerShell run `arp -a` and look for an address starting `192.168.137.` (other than .1), or try `ping deltapi.local`.
4. Log in: `ssh deltarobot@192.168.137.128` (use your address). The first time, answer `yes` to the fingerprint question.
If the Pi does not appear: wait a minute after boot, re-plug the cable, re-toggle the sharing tickbox (untick, OK, tick, OK), and check the Pi really booted (green LED activity).

## 2. Get the code onto the Pi
The project folder **must be called `Delta_Robot` in the Pi's home folder** (`~/Delta_Robot`): the systemd service, the venv script and the docs all assume it.

**Option A, clone (needs the Pi to have Internet, which sharing provides):**
```
cd ~
git clone https://github.com/greatroboticslab/deltarobot Delta_Robot
```
**Option B, copy from the PC** (this is what worked first, and is the fallback if the Pi cannot reach GitHub). In PowerShell, in the project folder on the PC:
```
scp -r pi deltarobot@192.168.137.128:Delta_Robot/
```
(If `~/Delta_Robot` does not exist yet, run `ssh deltarobot@192.168.137.128 mkdir -p Delta_Robot` first.)

**Windows line endings.** Files that went through Windows Git or `scp` can end up with CRLF line endings, which makes shell scripts fail with `set: Illegal option -`.
The repo's `.gitattributes` prevents this for new clones; for copied files, fix once on the Pi:
```
find ~/Delta_Robot -type f \( -name "*.sh" -o -name "*.service" -o -name "*.yaml" -o -name "*.py" \) -exec sed -i 's/\r$//' {} +
```

## 3. Python environment (once, no sudo)
```
sh ~/Delta_Robot/pi/tof/setup_venv.sh        # creates ~/Delta_Robot/venv with numpy, OpenCV (headless), PyYAML
source ~/Delta_Robot/venv/bin/activate
```
The script also installs the Arducam ToF wheel; it is **not used** by the stereo camera and is harmless. If you prefer to install by hand:
```
python3 -m venv --system-site-packages ~/Delta_Robot/venv
source ~/Delta_Robot/venv/bin/activate
pip install "numpy<2" "opencv-python-headless<4.12" pyyaml
```
Why the version pins: the ToF wheel needs numpy < 2, and OpenCV 4.12+ needs numpy >= 2. "headless" means no desktop libraries (we only use SSH).
`ultralytics` (YOLO) is **not** installed yet; it is a large download added later (see YOLO_TRAINING.md and `pi/requirements-yolo.txt`).
Activate the venv in every new SSH session: `source ~/Delta_Robot/venv/bin/activate`.

## 4. First tests (always in this order)
```
cd ~/Delta_Robot/pi
python tests/test_server_fake.py            # no camera needed; prints ALL TESTS PASSED
python pi_camera_server.py --fake           # a pretend camera: proves the server and network work
python camera_check.py --only 1280x480      # the real camera: frame size, real fps, corrupt-frame count (see CAMERA_SETUP.md)
python pi_camera_server.py --no-yolo        # the real camera + depth, no YOLO
```
`pi_camera_server.py` prints `Listening: TCP 8485, browser http://deltapi.local:5000` and then a status line every 10 s (fps, milliseconds spent on depth). Ctrl+C stops it.
**Only one program can use the camera at a time**: stop the service (section 6) before running tools by hand.
In a browser on the PC open `http://192.168.137.128:5000`: left = camera, right = depth (it says UNCALIBRATED until you have calibrated).

## 5. Connect the GUI
On the PC: `pip install -r gui/requirements.txt`, `python gui/Delta_Robot_GUI.py`, open the **Camera** page, enter the Pi's address (default `192.168.137.128`), port `8485`, press **Connect**.
You should see video, the depth picture and a detection table; the GUI reconnects by itself if the link drops. If the address changes, type the new one. A measured rate of about 6 fps was seen with the real camera before tuning.

## 6. Run automatically at boot  **[sudo]**
```
sh ~/Delta_Robot/pi/install_service.sh       # copies delta-vision.service, enables and starts it (asks for sudo)
journalctl -u delta-vision -f                # watch the log
sudo systemctl stop delta-vision             # stop it before calibrating, camera checks or dataset capture by hand
sudo systemctl start delta-vision
```
The service runs `~/Delta_Robot/venv/bin/python ~/Delta_Robot/pi/pi_camera_server.py` as user `deltarobot`.

## 7. Settings you may want to change (`pi/config.yaml`)
* `camera`: device, size (1280x480 = two 640x480 eyes), `fourcc: YUYV`, `fps: 15`.
* `stereo`: `min_disparity: 32`, `num_disparities: 64` (search range for a 55-100 cm working distance), matcher settings.
* `depth`: `min_z_mm: 400`, `max_z_mm: 1200`: readings outside are reported as null.
* `detection`: `enabled: false` until ultralytics and a strawberry model exist; `allowed_classes: [strawberry]`.
* `network`: ports 8485 / 5000, `target_fps: 15`.
After editing, restart the server (or the service). **If you change the camera size, redo the stereo calibration** (it is tied to the picture size).

## 8. Keep your calibration safe
The stereo calibration lives on the Pi in `~/Delta_Robot/pi/calibration/` (`stereo_calib.npz`, `stereo_calib_report.txt`, `rectify_check.jpg`). The raw capture pictures are not kept in git, **but the small `.npz` is worth keeping**:
copy it to the PC and commit it, so a re-flashed SD card does not cost you the calibration:
`scp deltarobot@192.168.137.128:Delta_Robot/pi/calibration/stereo_calib.npz pi/calibration/` (then `git add pi/calibration/stereo_calib.npz`).

## 9. Remote desktop (optional)  **[sudo]**
Not needed for this project (everything is over SSH and the GUI). If you want it: `sudo raspi-config nonint do_vnc 0`, and on the PC install RealVNC Viewer and connect to the Pi's address with user `deltarobot`.
Without a monitor attached, also `sudo raspi-config nonint do_vnc_resolution 1280x720`. Keep VNC on the local link only. (These commands were not run on this Pi.)

## 10. The Pi sometimes drops off the network
Seen on this Pi: SSH "Connection timed out", or the Pi disappearing for a while. The cause is not yet known. Check, in this order:
1. Power: `vcgencmd get_throttled` should print `throttled=0x0`. Anything else means under-voltage: use the official 27 W supply and a short thick cable.
2. The Ethernet cable and the Windows sharing tick-box (re-toggle it); a Windows sleep or Wi-Fi reconnect also resets sharing.
3. Make logs survive a reboot, so the next drop can be diagnosed **[sudo]**: `sudo mkdir -p /var/log/journal && sudo systemctl restart systemd-journald`, then after a drop `journalctl --list-boots` and `journalctl -b -1 | tail -50`.
4. USB errors: `dmesg | grep -iE "usb|uvc|under-voltage" | tail -20`.
5. Unplug anything non-essential from the Pi's USB ports; the camera draws up to 500 mA.

## 11. Updating the Pi later
`cd ~/Delta_Robot && git pull` (Option A) or `scp` the changed files again (Option B, then the CRLF fix), then `sudo systemctl restart delta-vision`. Your `config.yaml` and `calibration/` are on the Pi; do not overwrite them with older copies.

## Quick reference
| Task | Command (on the Pi, venv active) |
|---|---|
| Run the server | `cd ~/Delta_Robot/pi && python pi_camera_server.py` |
| Server without YOLO | `python pi_camera_server.py --no-yolo` |
| Pretend camera | `python pi_camera_server.py --fake` |
| Live stereo calibration capture | `python pi_camera_server.py --calibrate-capture` |
| Capture training pictures | `python pi_camera_server.py --capture-dataset ~/berries --interval 1` |
| Solve the calibration | `python calibrate_stereo.py solve --square-mm 25 --work-range 550 1000` |
| Self-tests | `python tests/test_server_fake.py` (and the other `tests/test_*.py`) |
| Service log | `journalctl -u delta-vision -f` |
