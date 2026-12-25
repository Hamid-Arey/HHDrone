# Hardware setup

[Back to README](../README.md) · [Usage guide](usage.md)

This guide targets a **Raspberry Pi 4B**, a **Pi NoIR Camera V2**, and a two-axis servo gimbal. The camera is required for tracking; servos are optional with `--no-servos`.

## What you need

| Component | Requirement |
| --- | --- |
| Computer | Raspberry Pi 4B running Raspberry Pi OS with the libcamera camera stack |
| Camera | Pi NoIR Camera V2 connected to the Pi's camera interface |
| Target | An IR light blinking at 5 Hz |
| Gimbal | Pan and tilt servos compatible with the configured 1–2 ms pulse range |
| Servo power | An external supply rated for the servos' voltage and combined stall current |
| Display | A local or remote graphical desktop for preview, or `--headless` over SSH |

Use the Pi's system camera packages. Picamera2's maintainers recommend installing with `apt` to keep it compatible with the underlying libcamera libraries. See the [Picamera2 installation guide](https://github.com/raspberrypi/picamera2#installation).

## Prepare the Python environment

Run these commands on the Pi, from the repository root:

```sh
sudo apt update
sudo apt install python3-venv python3-numpy python3-opencv python3-picamera2
python3 -m venv --system-site-packages .venv
.venv/bin/python -m pip install rpi-hardware-pwm
```

`--system-site-packages` lets the virtual environment use the camera and OpenCV packages installed by Raspberry Pi OS. The PWM library is needed only when servos are enabled.

To start with the camera alone:

```sh
.venv/bin/python MAIN_FINAL.py --no-servos --runtime 30 --output capture-camera.csv
```

For an SSH session without a desktop, add `--headless`. Stop other camera programs before starting the tracker.

## Enable hardware PWM

The application uses Linux hardware PWM through `rpi-hardware-pwm`. It expects PWM chip 0, channels 0 and 1, on GPIO12 and GPIO13.

On the Pi, edit `/boot/firmware/config.txt` (`/boot/config.txt` on older OS versions). Under `[all]`, replace conflicting PWM overlay settings and any `dtparam=audio=on` setting with:

```ini
[all]
dtparam=audio=off
dtoverlay=pwm-2chan,pin=12,func=4,pin2=13,func2=4
```

Analog audio shares the PWM peripheral. The pin mapping follows the [hardware PWM library's setup guide](https://github.com/Pioreactor/rpi_hardware_pwm#installation).

Reboot to apply the configuration:

```sh
sudo reboot
```

After reconnecting, check that the expected PWM interface exists:

```sh
ls /sys/class/pwm/pwmchip0
```

There is no software PWM fallback. Other Pi models and PWM chip layouts require separate validation against the controller's assumptions.

## Wire the gimbal

**Power off before changing connections.** Confirm the servos' supported pulse widths and travel limits before attaching the load.

| Connection | BCM GPIO | Physical header pin | PWM channel |
| --- | --- | --- | --- |
| Pan signal | GPIO12 | 32 | 0 |
| Tilt signal | GPIO13 | 33 | 1 |
| Common ground | GND | Any Pi ground pin, such as 6 | — |
| Servo power | External supply | Follow the servo's voltage rating | — |

Connect both servo grounds and the external supply's negative terminal to Pi ground. The external supply must support both motors' combined stall current.

`--pin-numbering bcm` is the default. Physical header pins **12 and 13** are different from BCM GPIO12 and GPIO13; `--pin-numbering physical` is rejected when servos are enabled.

Both channels run at **50 Hz**:

| Commanded angle | Pulse width |
| --- | --- |
| −90° | 1 ms |
| 0° | 1.5 ms |
| +90° | 2 ms |

Hardware generates the pulses independently of camera processing. Frame delays can still delay changes to the commanded angle.

## Check servo motion

Stop other servo programs and provide clearance for movement. The test initializes both axes at center, then moves pan and tilt in turn through `0, -10, 0, +10, 0` degrees, pausing two seconds at each position.

```sh
.venv/bin/python servo_test.py
```

## Permissions and first run

If your account cannot write to the PWM sysfs files, run the camera-free test with root access:

```sh
sudo .venv/bin/python servo_test.py
```

Then run a short tracking session:

```sh
.venv/bin/python MAIN_FINAL.py --runtime 30 --output capture-tracking.csv
```

With PWM permissions still requiring root, use a headless run:

```sh
sudo .venv/bin/python MAIN_FINAL.py --headless --runtime 30 --output capture-tracking.csv
```

For a normal desktop preview, configure PWM write permission for your account and run without `sudo`. Do not run another program using the same PWM channels concurrently. Press **q** in the preview, close its window, or press **Ctrl+C** to stop.

If tracking moves the light away from the center, use `--invert-pan` or `--invert-tilt`. Inverting pan also reverses the initial search direction. See the [usage guide](usage.md) for controller tuning.

## Camera and tracking defaults

The configuration lives in [`OpenCV_initialization.py`](../OpenCV_initialization.py). These values are code settings, rather than command-line options:

| Setting | Default | Meaning |
| --- | --- | --- |
| `WIDTH`, `HEIGHT` | 640 × 480 | Processed image size; center is `(320, 240)` |
| `FPS` | 90 | Requested camera frame rate |
| Sensor mode | 640 × 480, 10-bit | Explicit sensor selection with a cropped field of view |
| `IR_THRESHOLD` | 220 | Brightness threshold for blob detection |
| `BLINK_FREQUENCY` | 5 Hz | Target blink frequency |
| `BLINK_TOLERANCE` | 0.5 Hz | Accepted frequency range of 4.5–5.5 Hz |
| `LOSS_HOLD_SECONDS` | 5 s | Exposure hold after the last visible locked detection |

The requested camera rate is separate from processing throughput, servo PWM frequency, and simulation sampling rate. Exposure and Pi workload affect the actual rate. Lower `FPS` if the camera cannot sustain the request; alternative cameras must support the selected sensor mode or need corresponding configuration changes.

Before acquisition, exposure and gain are automatic. The first confirmed visible target freezes the current exposure and gain. They remain fixed through blink-off phases and the five-second loss hold; reacquisition during that hold retains them. Automatic exposure resumes when searching resumes. Camera controls can take several frames to take effect.

Validate detection and motion on the actual rig. Brightness, exposure, distance, mechanical travel and rapid movement affect visibility. Overlapping lights with the same blink frequency can remain ambiguous. Pixel offset and blob radius are image measurements; they have not been calibrated into physical beam displacement or width.

## Troubleshooting

| Symptom | Checks |
| --- | --- |
| `picamera2` or `cv2` cannot be imported | Install the system packages above and recreate the environment with `--system-site-packages`. |
| Camera cannot start | Check the cable and camera stack, stop other camera processes, and confirm the configured sensor mode is supported. |
| Preview cannot open over SSH | Use `--headless`, or run in a graphical desktop session. |
| Hardware PWM cannot open | Check the overlay, reboot, confirm `/sys/class/pwm/pwmchip0` exists, and check write permissions. |
| One axis does not move | Check BCM numbering and signal wiring; use `servo_test.py` to separate servo output from camera tracking. |
| Servo jitters during the fixed-angle test | Check supply voltage/current, shared ground, connections, the servo and mechanical load. Camera detection is not involved in this test. |
| Tracker steers away from the light | Test `--invert-pan` or `--invert-tilt` for the affected axis. |
| Bright light is visible but never locks | Confirm a 5 Hz blink, sufficient off intervals, exposure, threshold and the processed frame rate. |

To isolate a stationary pan motor, power off and swap **only the two signal leads**. If it works on the tilt output, inspect pan wiring and output; otherwise inspect its power, motor and mechanism. Restore the leads before running tracking again.

Further references: [Picamera2 documentation](https://datasheets.raspberrypi.com/camera/picamera2-manual.pdf), [Raspberry Pi PWM overlay reference](https://github.com/raspberrypi/linux/blob/rpi-6.12.y/arch/arm/boot/dts/overlays/README).
