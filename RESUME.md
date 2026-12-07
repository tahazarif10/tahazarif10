# Taha Zarif

## Game & Simulation Engineering · Robotics & Embedded Systems

**GitHub:** [github.com/tahazarif10](https://github.com/tahazarif10) · **LinkedIn:** [linkedin.com/in/taha-zarif-bba94b397](https://www.linkedin.com/in/taha-zarif-bba94b397/) · **Evidence:** [EVIDENCE.md](./EVIDENCE.md)

### Profile

Student software developer and open-source contributor focused on **game and simulation engineering**, with additional work in **C/C++, robotics, embedded RTOS software, and applied AI**.

I build interactive and real-time systems with emphasis on coherent state, bounded resources, explicit failure handling, regression tests, and reproducible verification. Open to collaborative software and game-development teams.

**Open-source record:** 20 merged pull requests across 10 external repositories, verified 2026-12-06. Contribution provenance and validation limitations are documented in [Engineering Evidence](./EVIDENCE.md).

### Selected Engineering Projects

- **[WorldForge Sim](https://github.com/tahazarif10/worldforge-sim)** — original Godot 4 / C# 3D living-world sandbox prototype with editable island terrain, citizen routines, resource gathering, village construction, persistence/recovery, and rendering experiments. The approved playable baseline is V2.9+ VisualLab; newer rendering/worker paths remain opt-in and Windows acceptance is pending.

- **[Robotics Control Core](https://github.com/tahazarif10/robotics-control-core)** — C++20 differential-drive planning/control library with occupancy-grid A*, obstacle inflation, collision-safe path shaping, PID, interpolated-lookahead pure pursuit, kinematics, and SE(2) odometry. Verified with GCC/Clang/MSVC CI, ASan/UBSan, CodeQL, deterministic benchmarks, installable CMake packaging, and an independent `find_package` consumer.

- **[Embedded RTOS Sensor Hub](https://github.com/tahazarif10/embedded-rtos-sensor-hub)** — C/Zephyr sensor hub with static threads, bounded `k_msgq` pipelines, synchronization, heartbeat supervision, bounded retries, sequence/timestamp integrity checks, and deterministic fault injection. Verified with hosted `native_sim` builds and **12/12 Twister cases passing**.

- **[ROS 2 Autonomous Mobile Robot](https://github.com/tahazarif10/ros2-autonomous-mobile-robot)** — ROS 2 Jazzy/Nav2 stack with lifecycle control, explicit TF/QoS contracts, deterministic rosbag2 replay, diagnostics, fault injection, and fail-closed zero-command behavior for stale/non-finite inputs and missing global TF.

- **[Local AI Desktop Copilot](https://github.com/tahazarif10/local-ai-desktop-copilot)** — privacy-first Windows/.NET systems foundation with RAM-only sensing, identity-first privacy gates, capability-gated UI Automation, bounded orchestration, stale-result rejection, and measured provider-isolation recovery.

- **[Grounded LLM Platform](https://github.com/tahazarif10/grounded-llm-platform)** — Python/FastAPI RAG platform with deterministic BM25 retrieval, source/line provenance, strict structured-output validation, citation allow-listing, fail-closed abstention, and a reproducible public-corpus retrieval benchmark.

- **[Industrial Vision Inspector](https://github.com/tahazarif10/industrial-vision-inspector)** — Python/OpenCV/PyTorch defect-classification pipeline with deterministic dataset preparation, TinyCNN/ResNet-18 model paths, classification metrics, and calibration-aware evaluation.

### Open-Source Engineering

**20 merged upstream pull requests across 10 external repositories.** Selected contributions:

- **Zephyr RTOS — [PR #127359](https://github.com/zephyrproject-rtos/zephyr/pull/127359):** rejected overflowing CoAP option extensions before integer wraparound could reinterpret an option number or length; added boundary regression coverage.
- **Zephyr RTOS — [PR #119955](https://github.com/zephyrproject-rtos/zephyr/pull/119955):** rejected invalid Bluetooth identity handles during local OOB lookup and added native-simulation regression coverage.
- **Rux — [PR #221](https://github.com/rux-lang/Rux/pull/221):** preserved runtime division-by-zero traps during LIR constant propagation.
- **Solidcraft — [PR #4972](https://github.com/tangency-labs/solidcraft/pull/4972):** bounded MCP stdio request-line handling to prevent unbounded buffering of oversized input.
- **Robotics Toolbox for Python — [PR #667](https://github.com/petercorke/robotics-toolbox-python/pull/667):** fixed numerical IK convergence ordering and added regression coverage.
- **Motrix — [PR #2138](https://github.com/agalwood/Motrix/pull/2138):** restored the macOS Menu Bar Only Dock-state invariant after main-window dismissal.

Additional merged work spans Zephyr, Rux, Solidcraft, i-have-adhd, Robotics Toolbox for Python, Motrix, DQ QuestionBank Core, Apache NuttX, Orchestrator MCP, and GPS-Denied UAV Navigation. The complete list and per-PR validation/provenance notes are in [EVIDENCE.md](./EVIDENCE.md#upstream-open-source-contributions).

### Technical Skills

**Languages:** C#, C++20, C, Python, JavaScript/TypeScript  
**Game & Simulation:** Godot 4, .NET, world-state simulation, terrain systems, agent behavior, persistence/recovery, rendering and performance experiments  
**Robotics:** ROS 2 Jazzy, Nav2, TF2, lifecycle nodes, rosbag2, differential-drive navigation, diagnostics, fault handling  
**Embedded / RTOS:** Zephyr RTOS, ztest/Twister, threads, `k_msgq`, mutexes, semaphores, bounded retry/recovery  
**AI / LLM Engineering:** RAG, BM25, grounded generation, structured outputs, citation validation, abstention, FastAPI, Pydantic, HTTPX, reproducible evaluation  
**AI / Computer Vision:** OpenCV, PyTorch, CNNs, ResNet-18, transfer learning, dataset manifests, classification/error analysis, NLL/Brier/ECE calibration  
**Verification / Tooling:** Linux, Git, CMake, CTest, GitHub Actions, Docker, CodeQL, ASan/UBSan, deterministic replay, fault injection  
**Industrial Automation:** Delta AS PLCs, Modbus TCP, pulse/direction servo motion, homing/jog/state logic, limits, alarms, interlocks, CNC automation

### Hands-On Automation

Built and debugged Python/PyQt machine-control logic with **Delta AS228T-series PLCs over Modbus TCP**, including millimetre-to-pulse conversion, pulse/direction servo positioning, homing, jog, state handling, limits, alarms, readiness, safety interlocks, and physical PLC/I/O troubleshooting.

### Education, Competition & Training

- Student developer · Mathematics-focused secondary education
- **4th place — FIRA RoboWorld Cup 2024**, São Luís, Brazil · Kamaan Shahriar Iran · Cliff Hanger Lightweight (U14)
- Linux Foundation Training course completions (Sep 2026): **Open Source RT-Thread RTOS on RISC-V (LFD123)**, **Getting Started with Rust (LFEL1002)**, **A Beginner's Guide to Open Source Software Development (LFD102)**

---

*Public version intentionally excludes private contact details and precise school/location details. Performance, safety, hardware, and credential claims are evidence-scoped; claim-level sources are maintained in [EVIDENCE.md](./EVIDENCE.md).*
