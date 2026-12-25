# Contributing to HHDrone

Start with the [project overview](README.md), [hardware guide](docs/hardware.md), and [usage reference](docs/usage.md). The existing entry points and module names are shared with the Raspberry Pi deployment; keep changes compatible with that workflow.

## Set up and run checks

For desktop development, create an isolated environment and install NumPy:

```sh
python -m venv .venv
.venv/bin/python -m pip install -r requirements-dev.txt
.venv/bin/python -m unittest discover -s tests -v
```

On Windows, replace `.venv/bin/python` with `.venv\Scripts\python.exe`. For hardware work, use the environment from the [Pi setup guide](docs/hardware.md) instead.

The unit tests mock the camera and PWM interfaces. Add focused tests when changing behavior such as blink confirmation, target loss, controller commands, or CSV fields. Include the command and result when describing a change. GitHub Actions runs the suite on Python 3.11, 3.12, 3.13, and 3.14.

## Hardware changes

For camera or gimbal changes, record the board and camera model, resolution, requested frame rate, relevant gains, and whether testing used a preview or headless mode. Describe any physical validation separately from unit-test results.

Use the [servo preflight](docs/hardware.md#check-servo-motion) before testing motion. Keep one process in control of the camera and PWM channels.

## Documentation and data

- Update the usage reference when changing command-line options, defaults, or CSV fields.
- Keep original observations in `results_recorded.csv`; identify synthetic values and assumptions explicitly.
- Write new experiments to `capture.csv`, another `capture*.csv` name, or the ignored `captures/` directory. Create that directory before using it as an output path.
- The demonstration generator overwrites `results.csv`. Run it only when intentionally updating the synthetic sample, then review the resulting diff.
- Keep bytecode, virtual environments, editor files, and local credentials out of commits.

## Describe the change

Explain the problem, the resulting behavior, and how you checked it. Include a preview image for visual changes or a short hardware observation for physical behavior when available. Note any behavior that still needs verification on the Pi.
