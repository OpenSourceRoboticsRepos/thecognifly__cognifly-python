# CLAUDE.md

This file gives guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`cognifly-python` (PyPI `cognifly`, v0.3.3) is the Python control stack of **CogniFly**, the soft-exoskeleton
quadcopter of the ICRA 2022 paper "When Being Soft Makes You Tough: A Collision-Resilient Quadcopter Inspired
by Arthropods' Exoskeletons". The paper's contribution is mainly mechanical (frame design, collision tests);
this repository is the software that flies the drone:

- **onboard controller** (`cognifly-controller`, runs on the drone's Raspberry Pi / Coral): talks MSP over a UART
  to an iNAV flight controller (custom CogniFly iNAV fork, `yamspy==0.3.3`), runs Python velocity PIDs that turn
  velocity/position commands into RC sticks (iNAV NAV_POSHOLD mode), reads a PS4 gamepad and the keyboard
  (curses), streams the Pi camera over TCP, and serves a UDP command protocol;
- **remote API** (`from cognifly import Cognifly`, runs on the user's PC): "pro" non-blocking API (velocity /
  position in world or drone frame, PID tuning, telemetry) and "school" blocking API (easytello-like), plus an
  optional PySimpleGUI window.

## Layout

- `cognifly/cognifly_controller/cognifly_controller.py` - `CogniflyController` (main loop `_controller`,
  high-level flight `_flight`, UDP handler `_udp_commands_handler`), `PoseEstimator` ABC for custom estimators,
  `PS4GamepadManager`.
- `cognifly/cognifly_controller/dummy_controller.py` - network-only dummy (no FC, static pose).
- `cognifly/cognifly_remote/cognifly_remote.py` - `Cognifly` remote API (listener/resender threads, GUI process).
- `cognifly/utils/` - UDP/TCP interfaces, PID, filters, joystick reader, IP helpers.
- `scripts/cognifly-controller` - bash entry point (`python3 -m cognifly controller[-headless]`).
- `old_controller.py` - legacy, unused.

UDP protocol (pickled tuples): remote -> drone `("RES", id, (ip, port))`, `("ACT", id, (cmd, ...))` with cmd in
ARM/DISARM/TAKEOFF/LAND/VDF/VWF/PDF/PDZ/PWF, `PVX/PVY/PVZ/PVW` (PID gains), `SCO/SFO` (coordinates), `ST1/ST0`
(video); drone -> remote `ACK`, `OBS` (telemetry every 0.1 s), `DON` (position target reached, 5 cm / 1 deg),
`BBT`. Default ports: drone 8988, remote 8989, video 8990. Frame: x forward, y right, z up, yaw clockwise.

## Build / run (real drone)

`pip install cognifly` on the Pi and on the PC (see `readme/DRONE_SETUP.md` for the iNAV firmware/config),
`cognifly-controller [headless]` on the drone, then `Cognifly(drone_hostname="name.local")` on the PC.
No tests in the repository.

## Docker (replication)

`Dockerfile` (python:3.8-slim-bullseye, CPU only) builds a headless software-in-the-loop demo:

- `docker/demo/sim_board.py` - `SimMSPy`, a subclass of the real `yamspy.MSPy` whose serial I/O is replaced by a
  kinematic quadcopter model (throttle -> target altitude, pitch/roll -> body velocity, yaw stick -> yaw rate;
  pose reported through MSP_DEBUG / MSP_ALTITUDE / MSP_ATTITUDE like the CogniFly iNAV fork).
- `docker/demo/sim_controller.py` - patches `yamspy.MSPy` and runs the unmodified `CogniflyController` headless on
  127.0.0.1:8988, printing the simulated ground-truth pose every 2 s.
- `docker/demo/run_demo.py` (default CMD) - starts the controller and flies the README "pro" API example and the
  "school" API with `Cognifly(gui=False)`, checking telemetry; prints `[demo] RESULT: PASS|FAIL`.

```bash
docker build --progress=plain -t osrr/thecognifly__cognifly-python:demo .
docker run --rm --name osrr_cognifly -e NVIDIA_VISIBLE_DEVICES=void osrr/thecognifly__cognifly-python:demo
```

The simulated dynamics are a toy model, not the real drone; GUI (PySimpleGUI), PS4 gamepad, Pi camera
streaming and the physical collision resilience of the paper are not exercised.
