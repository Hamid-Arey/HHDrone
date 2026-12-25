# HHDrone

**Infrared target tracking, pan/tilt control, and an educational BB84 simulation on Raspberry Pi.**

![HHDrone: follow the signal. Infrared tracking with a Raspberry Pi 4B and NoIR V2 camera.](docs/assets/banner.svg)

[![Tests](https://github.com/Hamid-Arey/HHDrone/actions/workflows/tests.yml/badge.svg)](https://github.com/Hamid-Arey/HHDrone/actions/workflows/tests.yml)
![Platform: Raspberry Pi 4B](https://img.shields.io/badge/platform-Raspberry_Pi_4B-a6e3b8?style=flat-square)
![Camera: NoIR V2](https://img.shields.io/badge/camera-NoIR_V2-94bfff?style=flat-square)

[Hardware & setup](docs/hardware.md) · [Usage & CSV reference](docs/usage.md) · [Contributing](CONTRIBUTING.md)

## Overview

HHDrone finds a blinking infrared target, confirms its **5 Hz** signature, and uses a PD controller to steer a two-axis gimbal toward the center of the camera image. The same capture loop feeds target measurements into a BB84 simulation and logs the results to CSV.

| Capability | What it does |
| --- | --- |
| Target selection | Tracks individual bright sources and confirms a 4.5–5.5 Hz blink rate. |
| Gimbal control | Searches with a pan sweep, centers confirmed targets, and holds position through brief losses. |
| Camera timing | Uses sensor timestamps to measure blinking; requests 640 × 480 at 90 FPS. Actual throughput varies. |
| Experiment logging | Records pixel offsets, simulated QBER, key length, and modeled rate estimates. |
| Flexible operation | Supports a live preview, headless operation, and camera tracking with servos disabled. |

> **Project scope:** the camera and servo control use real hardware; BB84 is a software simulation. Pixel displacement and blob radius are uncalibrated proxies, and the simulation omits error correction and privacy amplification. Its output is unsuitable for production encryption.

## How it works

```mermaid
flowchart LR
    A[NoIR V2 camera] --> B[OpenCV bright-source detection]
    B --> C[5 Hz blink confirmation]
    C --> D[Current target offsets]
    D --> E[PD controller]
    E --> F[Pan / tilt gimbal]
    D --> G[BB84 simulation]
    G --> H[CSV log]
```

Tracking and servo updates run once per processed frame. BB84 batches are sampled separately, once per second by default. While the LED is dark, the servos hold their angles; after target loss, the search resumes following a five-second hold from the last confirmed visible detection.

## Run on a Raspberry Pi

You need a **Raspberry Pi 4B**, a **NoIR V2 camera**, a **5 Hz blinking IR target**, and, for gimbal control, two suitable servos with an external power supply and shared ground.

```sh
git clone https://github.com/Hamid-Arey/HHDrone.git
cd HHDrone
```

Follow the [hardware setup guide](docs/hardware.md) to install the camera packages, create `.venv`, configure hardware PWM, and check wiring and servo travel before running.

```sh
# Camera preview and gimbal control; stop with q, window close, or Ctrl+C.
.venv/bin/python MAIN_FINAL.py --runtime 120 --output capture.csv

# SSH session without a graphical desktop.
.venv/bin/python MAIN_FINAL.py --headless --output capture.csv

# Camera tracking and logging with servo control disabled.
.venv/bin/python MAIN_FINAL.py --no-servos --runtime 30 --output capture.csv
```

These commands still require the Pi camera. Gimbal control also requires permission to access the PWM channels; the [setup guide](docs/hardware.md#permissions-and-first-run) covers this. Run one camera/servo program at a time.

`arm.py` runs the same program and accepts the same options. See the [full CLI reference](docs/usage.md#command-line-options) for sampling intervals, PD gains, and axis inversion.

## Explore the included data

| File | Contents |
| --- | --- |
| [`results_recorded.csv`](results_recorded.csv) | Original recorded run, including missing-target rows and the simulation output captured during that run. |
| [`results.csv`](results.csv) | **Synthetic demonstration:** an engineered 60% successful-batch scenario with invented coordinates and adjusted simulation values. Rows are marked `SYNTHETIC_60_PERCENT_SCENARIO`. |

The synthetic scenario does not establish measured tracking accuracy or communication performance. See the [CSV reference and data provenance](docs/usage.md#csv-output) before interpreting either file.

Use `--output capture.csv` for new runs: the default output path is `results.csv`, and each run overwrites its output file. Generated captures matching `capture*.csv` are ignored by Git.

## Repository map

| Path | Purpose |
| --- | --- |
| [`MAIN_FINAL.py`](MAIN_FINAL.py) | Combined capture loop, command-line interface, simulation sampling, and CSV logging. |
| [`arm.py`](arm.py) | Compatibility entry point for the combined program. |
| [`OpenCV_initialization.py`](OpenCV_initialization.py) | Camera configuration, capture timestamps, and exposure control. |
| [`opencv.py`](opencv.py) | Bright-source detection, target offsets, and preview rendering. |
| [`blink_tracker.py`](blink_tracker.py) | Per-source association and blink-frequency lock. |
| [`pd_controller.py`](pd_controller.py) | Search, PD tracking, and hardware PWM servo output. |
| [`BB84.py`](BB84.py) | Educational key-distribution simulation. |
| [`servo_test.py`](servo_test.py) | Camera-free pan/tilt movement check. |
| [`scripts/`](scripts/) | Synthetic demonstration data generation. |
| [`tests/`](tests/) | Unit tests with simulated camera and PWM hardware. |
| [`docs/`](docs/) | Hardware setup, operating instructions, and data reference. |

## Local development

The tests run on a desktop with **NumPy**; camera and servo dependencies are mocked. Install the development dependencies in a virtual environment:

```sh
python -m venv .venv
# Linux / macOS
.venv/bin/python -m pip install -r requirements-dev.txt
.venv/bin/python -m unittest discover -s tests -v
```

On Windows, use `.venv\Scripts\python.exe` in place of `.venv/bin/python`. On the Pi, use the environment created by the hardware guide so it can access the system camera packages.

The [test workflow](.github/workflows/tests.yml) runs the existing suite on Python 3.11–3.14. Tests cover the pipeline, tracking state, timestamps, CSV output, cleanup, and servo commands. Camera visibility, exposure, electrical setup, and physical motion still need validation on the Pi. See [Contributing](CONTRIBUTING.md) for the development workflow.
