# Taha Zarif

**Software Developer | C/C++ · Python · Embedded Systems · Robotics · Open Source**

I'm a student software developer and open-source contributor interested in building reliable software across systems programming, embedded platforms, robotics, and applied AI.

I focus on understanding the failure modes of a system, making changes that are easy to review, and backing behavior with regression tests and reproducible verification.

## Engineering focus

- **Systems & embedded software:** C, C++20, Zephyr RTOS, bounded data paths, concurrency, fault handling, and recovery.
- **Robotics & control:** ROS 2, Nav2, A* planning, PID, pure pursuit, differential-drive kinematics, odometry, and lifecycle integration.
- **Applied AI & computer vision:** Python, OpenCV, PyTorch, RAG, structured outputs, citation validation, and reproducible evaluation.
- **Software engineering:** CMake, Git, GitHub Actions, Docker, CodeQL, sanitizers, regression testing, and CI.

## Featured projects

### [Embedded RTOS Sensor Hub](https://github.com/tahazarif10/embedded-rtos-sensor-hub)
**C · Zephyr RTOS**

A bounded sensor pipeline with static threads, message queues, heartbeat supervision, bus-fault injection, sequence/timestamp checks, and 12/12 hosted Twister tests.

### [Robotics Control Core](https://github.com/tahazarif10/robotics-control-core)
**C++20 · CMake · Robotics**

A middleware-independent differential-drive library with occupancy-grid A*, collision-aware path shaping, PID, pure pursuit, kinematics, and SE(2) odometry. Verified with multi-compiler CI, sanitizers, and CodeQL.

### [ROS 2 Autonomous Mobile Robot](https://github.com/tahazarif10/ros2-autonomous-mobile-robot)
**C++ · ROS 2 Jazzy · Nav2**

A robotics integration stack with lifecycle-aware control, explicit TF/QoS contracts, deterministic rosbag2 replay, diagnostics, and fail-closed stop behavior.

### [Local AI Desktop Copilot](https://github.com/tahazarif10/local-ai-desktop-copilot)
**C# · .NET · Windows**

A privacy-first systems foundation with bounded sensing, capability-gated UI Automation, stale-result rejection, and measured provider-isolation recovery.

### Applied AI projects

- [Grounded LLM Platform](https://github.com/tahazarif10/grounded-llm-platform) — provenance-aware RAG, strict structured outputs, citation validation, abstention, and retrieval evaluation.
- [Industrial Vision Inspector](https://github.com/tahazarif10/industrial-vision-inspector) — OpenCV/PyTorch defect-classification pipeline with reproducible data preparation and calibration-aware evaluation.

## Open-source contributions

**20 merged pull requests across 10 external repositories** (verified 2026-12-06).

Selected work:

- [Zephyr #127359](https://github.com/zephyrproject-rtos/zephyr/pull/127359) — reject overflowing CoAP option extensions instead of allowing integer wraparound.
- [Zephyr #119955](https://github.com/zephyrproject-rtos/zephyr/pull/119955) — reject invalid Bluetooth identity handles during local OOB lookup.
- [Rux #221](https://github.com/rux-lang/Rux/pull/221) — preserve runtime division-by-zero traps during LIR constant propagation.
- [Solidcraft #4972](https://github.com/tangency-labs/solidcraft/pull/4972) — bound MCP stdio request-line handling to prevent unbounded buffering.
- [Robotics Toolbox #667](https://github.com/petercorke/robotics-toolbox-python/pull/667) — correct numerical IK convergence ordering and add regression coverage.
- [Motrix #2138](https://github.com/agalwood/Motrix/pull/2138) — restore the macOS Menu Bar Only Dock-state invariant.

The full contribution list, provenance, test status, and limitations are documented in [Engineering Evidence](./EVIDENCE.md).

## Engineering practice

I prefer to reproduce a failure, isolate its cause, make a focused change, and add a regression test. I distinguish hosted simulation from physical-hardware validation and measured results from assumptions.

I also have hands-on experience with **industrial automation**: Delta AS PLCs, Modbus TCP, servo positioning, homing, interlocks, and CNC machine-control workflows.

**Open to collaborating with software engineering teams and contributing to established open-source projects.**

## Technical toolkit

**C · C++20 · Python · C# / .NET · Zephyr RTOS · ROS 2 · Nav2 · OpenCV · PyTorch · FastAPI · CMake · Docker · GitHub Actions · PLC / Modbus**

## Robotics background

I competed with **Kamaan Shahriar Iran** at the **FIRA RoboWorld Cup 2024** in São Luís, Brazil. Our team placed **4th in Cliff Hanger Lightweight (U14)**.

---

[Technical Resume](./RESUME.md) · [Engineering Evidence](./EVIDENCE.md) · [LinkedIn](https://www.linkedin.com/in/taha-zarif-bba94b397/) · [Repositories](https://github.com/tahazarif10?tab=repositories)
