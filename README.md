<p align="center">
  <img src="./banner.png" alt="Taha Zarif — Game and Simulation Engineering, Robotics and Embedded Software" width="100%">
</p>

# Taha Zarif

**Software Developer | Game & Simulation Systems · C# / C++ · Robotics & Embedded**

I'm a student software developer and open-source contributor focused on **game and simulation engineering**, with parallel work in robotics and embedded systems.

I build software that remains predictable beyond the happy path: consistent world state, bounded resource use, safe failure handling, regression tests, and measurable runtime behavior.

## Engineering focus

- **Game & simulation:** Godot 4, C#, .NET; editable terrain, world simulation, agent routines, persistence and recovery, rendering and performance experiments.
- **Robotics & control:** C++20, ROS 2, Nav2, A* planning, PID, pure pursuit, kinematics, odometry, lifecycle integration.
- **Embedded & RTOS:** C, Zephyr RTOS, bounded queues, synchronization, supervision, fault injection, and recovery.
- **Applied AI:** Python, OpenCV, PyTorch, RAG, structured outputs, citation validation, and reproducible retrieval evaluation.

## Featured projects

### [WorldForge Sim](https://github.com/tahazarif10/worldforge-sim)
**Godot 4 · C# · 3D simulation**

An original living-world sandbox prototype with editable island terrain, citizen routines, resource gathering, village construction, world persistence, and rendering experiments. The approved playable baseline is V2.9+ VisualLab; newer rendering/worker paths remain opt-in and Windows acceptance is still in progress.

### [Robotics Control Core](https://github.com/tahazarif10/robotics-control-core)
**C++20 · CMake · Robotics**

A middleware-independent differential-drive library with occupancy-grid A*, collision-aware path shaping, PID, pure pursuit, kinematics, and SE(2) odometry. Verified with multi-compiler CI, sanitizers, and CodeQL.

### [Embedded RTOS Sensor Hub](https://github.com/tahazarif10/embedded-rtos-sensor-hub)
**C · Zephyr RTOS**

A bounded sensor pipeline with static threads, message queues, heartbeat supervision, bus-fault injection, sequence/timestamp checks, and 12/12 hosted Twister tests.

### [ROS 2 Autonomous Mobile Robot](https://github.com/tahazarif10/ros2-autonomous-mobile-robot)
**C++ · ROS 2 Jazzy · Nav2**

A robotics integration stack with lifecycle-aware control, explicit TF/QoS contracts, deterministic rosbag2 replay, diagnostics, and fail-closed stop behavior.

### [Local AI Desktop Copilot](https://github.com/tahazarif10/local-ai-desktop-copilot)
**C# · .NET · Windows**

A privacy-first systems foundation with bounded sensing, capability-gated UI Automation, stale-result rejection, and measured provider-isolation recovery.

### Applied AI projects

- [Grounded LLM Platform](https://github.com/tahazarif10/grounded-llm-platform) — provenance-aware RAG, strict structured outputs, citation validation, abstention, and retrieval evaluation.
- [Industrial Vision Inspector](https://github.com/tahazarif10/industrial-vision-inspector) — OpenCV/PyTorch defect-classification pipeline with reproducible data preparation and calibration-aware evaluation.

## Open-source engineering

**20 merged upstream pull requests across 10 external repositories** (verified 2026-12-06).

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

**Open to collaborating with software and game-development teams, and to contributing to established open-source projects.**

## Technical toolkit

**C# · .NET · Godot 4 · C++20 · C · Python · Zephyr RTOS · ROS 2 · Nav2 · OpenCV · PyTorch · FastAPI · CMake · Docker · GitHub Actions · PLC / Modbus**

## Robotics background

I competed with **Kamaan Shahriar Iran** at the **FIRA RoboWorld Cup 2024** in São Luís, Brazil. Our team placed **4th in Cliff Hanger Lightweight (U14)**.

---

[Technical Resume](./RESUME.md) · [Engineering Evidence](./EVIDENCE.md) · [LinkedIn](https://www.linkedin.com/in/taha-zarif-bba94b397/) · [Repositories](https://github.com/tahazarif10?tab=repositories)
