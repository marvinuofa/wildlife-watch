# Oh Deer! | Wildlife Collision Avoidance Prototype

**[View pitch deck (PDF, 17 slides)](Oh-Deer-Pitch.pdf)** · [Watch the demo](https://www.youtube.com/watch?v=wccJcDZanvM)

**24-hour hackathon · 3-person team · Python · OpenCV · STM32**

We built a miniature vehicle that uses a webcam to estimate whether a model reindeer will cross its path. The software tracks a printed ArUco marker on the reindeer, estimates its position and closing speed, and sends motor commands to an STM32 controller.

**What we demonstrated.** With the drive wheels raised, the live camera system powered the motors and cut motor output when it lost sight of the marker. The motors stayed disabled when the marker came back into view. Restarting required a deliberate command from the operator.

https://github.com/user-attachments/assets/f9ba525f-f55d-4cad-ae36-fa44dfe99362

## How it works

| Stage | Engineering approach |
| --- | --- |
| Detect | OpenCV locates the reindeer's ArUco marker in each webcam frame. |
| Estimate position | A calibrated camera and OpenCV’s `solvePnP` recover the marker’s 3D position and orientation. Measured offsets place a 3D box around the reindeer. |
| Predict a conflict | The predictor estimates relative velocity from timestamped positions and checks when the reindeer's body could overlap the vehicle's projected path. |
| Control the motors | Python sends commands over USB serial to an STM32 NUCLEO-G431KB. The board controls the DC motors through a TB6612FNG driver. |

<img src="https://github.com/user-attachments/assets/6dfc6009-fc29-4aea-9dc3-3d723f9f64cd" alt="Oh Deer project demonstration" width="850" />

### What happens when tracking fails?

A missing observation leaves the system unable to estimate current risk. We designed the bench demo so **one missed frame disables motor output**. The controller stays disarmed until tracking is stable, risk is low and the operator rearms it.

| Bench demo input | Requested motor output |
| --- | --- |
| Low risk, armed | PWM 255 |
| Medium risk, armed | PWM 200 |
| High or unknown risk, lost marker or stale input | Latched STOP |

The recorded stop was triggered by tracking loss. STOP cuts power and lets the wheels coast. The PWM values represent requested motor duty, not measured speed. Ground-driving collision avoidance and stopping distance remain unverified.

## Prototype photos

<img src="https://github.com/user-attachments/assets/42a8c5b1-39fc-4c4c-845d-9425b44b9101" alt="Hackathon prototype, first view" width="40%" /> <img src="https://github.com/user-attachments/assets/00f96594-2d39-496b-9a29-b7c69512dd90" alt="Hackathon prototype, second view" width="40%" />

## Validation and next steps

- **Bench testing** confirmed communication between Python and the STM32, motor actuation and the tracking-loss stop latch with the drive wheels raised.
- **Automated tests** use synthetic camera observations and simulated serial responses to exercise pose estimation, collision scenarios, stop logic and communication faults.
- **Next steps** include measuring end-to-end latency and coasting distance, improving tracking under motion blur and occlusion, and adding an independent time-of-flight sensor before controlled low-speed trials.

The predictor assumes straight travel and constant relative velocity. The prototype needs a marked target. Recognition of unmarked wildlife remains future work.

## Run the demo

Start with the live camera and mock motors. The hardware demonstration requires a separately programmed board and a secured vehicle. Expand the sections below for setup and commands.

<details>
<summary><strong>1. Windows setup and camera calibration</strong></summary>

Use Python 3.11 or newer. From the repository root in PowerShell:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt -r wildlife_watch/hardware/requirements-serial.txt
```

No virtual-environment activation is required. OpenCV supplies the NumPy dependency; the serial requirements file supplies pyserial. No model downloads or training are needed.

For calibrated live demos, first follow [camera calibration](docs/MARKER_POSE.md) and [marker-to-deer geometry](docs/DEER_LOCALIZATION.md). The commands below use the existing demo laptop's `runs/logitech-calibration.json` and `runs/deer-geometry.json`. **These local files are intentionally not committed. A fresh clone must create its own calibration and measured target geometry before running these commands.** Do not substitute invented intrinsics or example dimensions. Camera index `1` and marker side `7.00` cm must match your actual setup. Calibration must match the 640 x 480 capture mode and camera optics.

</details>

<details>
<summary><strong>2. Live webcam with simulated motor output</strong></summary>

This command uses the real webcam and pose pipeline, with no physical motor connection:

```powershell
.\.venv\Scripts\python.exe -m wildlife_watch.collision_demo --hardware-backend mock --config docs/collision_demo.synthetic.json --allow-synthetic-config --calibration runs/logitech-calibration.json --marker-side-cm 7.00 --target-geometry runs/deer-geometry.json --camera 1 --backend dshow --width 640 --height 480 --fps 30 --fourcc MJPG
```

The collision geometry and stopping assumptions in this demonstration config are **synthetic**, visibly labeled on screen. A visually aligned deer box does not establish measured vehicle geometry or stopping performance.

</details>

**Hardware warning.** Real motors can turn. Keep all driven wheels raised and the motor-power disconnect within reach.

<details>
<summary><strong>3. STM32 hardware and wheels-raised bench demo</strong></summary>

Python, OpenCV (`cv2.aruco`, calibration, `solvePnP`, projection), NumPy, pyserial, Windows DirectShow, a Logitech USB webcam, printed ArUco marker, 3D-printed reindeer/vehicle components, STM32 NUCLEO-G431KB, TB6612FNG and DC motors.

The tested serial connection is ST-LINK virtual COM at **115200 baud**, currently COM8 on the demo laptop. Firmware accepts newline-delimited PWM integers or `STOP`, with `PWM = n` / `STOPPED` acknowledgments. STOP disables outputs and **coasts**, rather than guaranteeing active braking. Firmware timeout is **2000 ms**.

The Arduino V1/SIM code in [firmware](firmware/README.md) is an earlier, separate dry-run implementation. It is incompatible with the working STM32 ASCII protocol; do not use its V1 transport for this demo. ToF integration is future work, not part of the demonstrated prediction pipeline.

The working STM32 firmware was developed separately; this checkout contains its Python transport, not a reproducible STM32 firmware build. The physical demo requires the board already running the confirmed ASCII-command firmware.



**Real motors can turn.** Secure the vehicle with all driven wheels raised, keep hands/cables clear and the motor-power disconnect reachable. Close other COM8 applications. This explicit opt-in is for an output demonstration, not ground driving:

```powershell
.\.venv\Scripts\python.exe -m wildlife_watch.stm32_bench_demo --confirm-wheels-raised-and-disconnect-ready --port COM8 --config docs/collision_demo.synthetic.json --allow-synthetic-config --calibration runs/logitech-calibration.json --marker-side-cm 7.00 --target-geometry runs/deer-geometry.json --camera 1 --backend dshow --width 640 --height 480 --fps 30 --fourcc MJPG
```

- Startup is stopped and disarmed. Focus the OpenCV window; press **A** only after stable TRACKED + LOW risk. A fresh observation is required before PWM is sent.
- **S** latches STOP. **Q/Esc** exits and requests STOP. Disconnect motor power immediately if the application or USB becomes unresponsive.
- Even one missed marker frame latches STOP. Fresh LOW tracking plus another deliberate **A** is required to restart. Do not hold A to defeat the latch.
- PWM 200 may stall the motors. Neither PWM mapping is a calibrated speed.
- Append `--diagnostics` for ARM, command, ACK and exact STOP-trigger logs.

See [wheels-raised instructions](docs/STM32_WHEELS_RAISED_DEMO.md) and [measured physical-backend requirements](docs/STM32_BENCH.md). The separate demonstration ignores example stopping parameters and computes no stopping margin; it does not weaken the normal physical backend's measurement gates.

</details>

<details>
<summary><strong>4. Run automated tests</strong></summary>

From the repository root:

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s wildlife_watch -t . -p "test_*.py" -v
```

Tests use synthetic images/observations and fake serial: pose/projection, relative motion, collision cases, tracking loss, latches, serial ACKs/faults and diagnostic events. They do not connect COM8, actuate motors or validate physical braking. Earlier Arduino C++ logic tests are documented in [firmware/README.md](firmware/README.md).

</details>

## Repository guide

The repository retains the name `wildlife-watch` and the Python package is `wildlife_watch`. Older design notes also use WildCross and Wildlife Watch.

- [Vision and pose](docs/MARKER_POSE.md), [ArUco diagnostics](docs/ARUCO_WEBCAM.md)
- [Deer localization](docs/DEER_LOCALIZATION.md), [collision demo](docs/COLLISION_DEMO.md)
- [STM32 demo](docs/STM32_WHEELS_RAISED_DEMO.md), [STM32 integration](docs/STM32_BENCH.md)
- [Mechanical work](mechanical/README.md), [contributing](CONTRIBUTING.md)

No open-source license has been selected yet.
