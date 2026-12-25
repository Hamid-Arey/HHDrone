# Running HHDrone

[Project overview](../README.md) · [Hardware setup](hardware.md)

Run commands from the repository root in the Pi environment described in the
[hardware guide](hardware.md). The combined program owns one camera loop and,
unless disabled, both hardware PWM channels. Run one camera or servo program at
a time.

## Common commands

Start the camera preview and pan/tilt tracking for two minutes:

```sh
.venv/bin/python MAIN_FINAL.py --runtime 120 --output capture.csv
```

Run over SSH without a graphical desktop:

```sh
.venv/bin/python MAIN_FINAL.py --headless --runtime 120 --output capture.csv
```

Try camera tracking without moving the servos:

```sh
.venv/bin/python MAIN_FINAL.py --no-servos --runtime 30 --output capture-camera.csv
```

`--no-servos` still requires the Pi camera and its Python dependencies.
`arm.py` forwards to the same command-line entry point and accepts the same
options. Press **q** in the preview, close its window, or press **Ctrl+C** to stop.
The program closes the camera and PWM outputs during cleanup.

The default output is `results.csv`. **Each run overwrites its output file.**
Choose a new `--output` filename to keep the included example or an earlier run.
The parent directory of that path must already exist.

## Command-line options

```sh
.venv/bin/python MAIN_FINAL.py --help
```

| Option | Default | Purpose |
| --- | --- | --- |
| `--runtime SECONDS` | `120` | Duration after camera startup; must be positive. |
| `--interval SECONDS` | `1` | Minimum spacing between simulation batches; must be positive. |
| `--show` | Enabled | Open the live camera preview. |
| `--headless` | Disabled | Run without a preview; mutually exclusive with `--show`. |
| `--no-servos` | Disabled | Disable pan/tilt output. |
| `--output PATH` | `results.csv` | Write CSV samples to this path. |
| `--invert-pan` | Disabled | Reverse pan tracking and the initial search direction. |
| `--invert-tilt` | Disabled | Reverse tilt tracking. |
| `--kp VALUE` | `0.8` | Proportional gain, in degrees/second/pixel; finite and nonnegative. |
| `--kd VALUE` | `0.01` | Derivative gain, in degrees/pixel; finite and nonnegative. |
| `--pin-numbering {bcm,physical}` | `bcm` | Servos require `bcm`: GPIO12 and GPIO13, physical pins 32 and 33. `physical` is accepted only with `--no-servos`. |

Camera resolution, requested frame rate, brightness threshold, and blink
frequency are configured in
[`OpenCV_initialization.py`](../OpenCV_initialization.py). They are not CLI
options.

## Tracking behavior

The camera requests **640 × 480 at 90 FPS** using the 640 × 480, 10-bit sensor
mode. This mode has a cropped field of view. Actual frame processing rate depends
on exposure and Pi workload. Each processed frame updates detection, the
center-relative vector, and servo commands; simulation batches are sampled
separately at `--interval`.

| Phase | Camera and detection | Gimbal behavior |
| --- | --- | --- |
| Searching | Automatic exposure/gain; track bright blobs and test their blink timing. | Pan sweeps at 18°/s between −90° and +90°; tilt holds its angle. |
| Locked and visible | Use the current confirmed target coordinates; freeze the measured exposure/gain. | PD corrections center the target, with a 12-pixel deadzone and a 120°/s cap per axis. |
| Blink-off or short gap | Retain a valid lock through short gaps; exposure stays fixed. | Hold position. Predictions and old coordinates never steer the servos. |
| Target lost | Visual lock expires after one second without fresh visibility or sufficient blink evidence. | Hold until five seconds after the last current locked detection, then resume searching and automatic exposure. |

Reacquisition during the loss hold restarts the hold timer and retains the frozen
exposure/gain. Camera control changes can take several frames to apply. The
preview displays `LOCKED`, `HOLDING - waiting for LED (5 s)`, or `SEARCHING`;
during blink-off phases its yellow vector can show the last measurement.

Acquisition requires at least four blink periods with a median frequency of
4.5–5.5 Hz and periods consistent within 45 ms of 200 ms. Off intervals shorter
than 25 ms are debounced. An established lock tolerates occasional missed whole
flashes, but a steady light or changed blink frequency eventually releases it.
Track matching prioritizes the locked target and uses bounded motion prediction
and size checks; overlapping identical lights can remain ambiguous.

Blink timing uses `SensorTimestamp` metadata from the same capture request as
the image. Cached-frame queuing is disabled, and headless mode skips preview
rendering. Servo hardware pulses run independently at 50 Hz; delayed processing
can still delay angle updates. Validate exposure, detection thresholds, travel
limits, and tracking direction on the actual hardware.

## CSV output

Each row represents one simulation batch. Coordinates use the top-left image
origin: positive `x` is right and positive `y` is down. At 640 × 480 the reference
center is `(320, 240)`.

| Column | Meaning |
| --- | --- |
| `second` | Monotonic elapsed seconds since the loop started, rounded to three decimals. |
| `x`, `y` | Current confirmed target position, in pixels. |
| `dx`, `dy` | Center-relative displacement: `x - center_x`, `y - center_y`. |
| `r` | Radial pixel offset: `sqrt(dx*dx + dy*dy)`. |
| `w` | Detected blob radius, in pixels; used as a simulation width proxy. |
| `QBER` | Simulated quantum bit error rate as a fraction: `0.11` means 11%. |
| `key_length` | Number of bits in the returned simulated key. |
| `useful` | `TRUE` when QBER is accepted and `key_length >= 8`. |
| `qber_below_11_percent` | `TRUE` for a finite QBER in `0 <= QBER < 0.11`; exactly 11% fails. |
| `sampling_rate_hz` | Batch sampling rate derived from elapsed time between samples; the first row uses `1 / --interval`. |
| `estimated_useful_keys_per_second` | Modeled complete 8-bit chunks per second, with the width penalty below. |

When no current confirmed target is visible, `x`, `y`, `dx`, `dy`, `r`, and `w`
are blank, including during blink-off frames. The simulation then returns an
empty key with QBER `1.0` as an untrusted sentinel. A retained visual lock alone
does not supply a current coordinate measurement.

For accepted keys of at least eight bits, a positive finite `w`, and a positive
finite sampling rate, the estimated rate is:

```text
floor(key_length / 8) × sampling_rate_hz / (1 + w²)
```

Otherwise the estimate is zero. The inverse-area width penalty is an
uncalibrated simulation assumption: larger `w` reduces this estimate at fixed
key length and sampling rate. The photon-survival model also depends on `r` and
`w`, so stochastic key lengths can vary separately. Batch sampling rate includes
processing delays and is separate from camera FPS.

The BB84 component is an educational simulation. Pixel offset and blob radius
are uncalibrated proxies for physical displacement and beam width; the output
is not measured optical communication throughput. The simulation omits error
correction and privacy amplification, and its bits must not be used as production
encryption keys.

## Included datasets

| File | Contents |
| --- | --- |
| [`results_recorded.csv`](../results_recorded.csv) | Preserved recorded session; historical rows without coordinates remain blank. |
| [`results.csv`](../results.csv) | Synthetic demonstration scenario anchored to the recorded detections, with an approximately 60% accepted-batch scenario. |

The demonstration file adds `data_origin` and `estimated_columns` to the normal
CSV schema. `data_origin` is `SYNTHETIC_60_PERCENT_SCENARIO`;
`estimated_columns` is a semicolon-separated list of synthesized fields.
Its positions are invented, missing radius/offset values are interpolated, and
QBER/key lengths are constructed for the scenario. Use the recorded file when
reviewing observations from the original run.

To regenerate that demonstration from the repository root:

```sh
python3 scripts/fill_csv_estimates.py
```

The script **overwrites `results.csv`**. It reads `results_recorded.csv`; if that
file is absent, it first copies the current `results.csv` there. Keep the
recorded source when regenerating the included example. This script's `useful`
flag is length-only (`key_length > 8`), while the live pipeline uses accepted
QBER and `key_length >= 8`. QBER acceptance remains a separate column in both.
The first historical sampling rate assumes a one-second interval, and later
rows use recorded timestamps.
