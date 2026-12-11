### Automotive & Embedded Software Engineer

M.Sc. student in **Automotive Software Engineering** at **TH Deggendorf** with **4 years of full-time OEM experience at Daimler Truck** developing production instrument clusters (ICUC/ICC5), FOTA 2.0 update workflows, and automated HIL/SIL validation frameworks.

* **Core Stack:** Modern C++17/20, Embedded C, Python, Linux POSIX, SocketCAN, FreeRTOS
* **Automotive Protocols & Safety:** AUTOSAR (Classic & Adaptive), SOME/IP, UDS (ISO 14229), CAN/CAN-FD, DoIP, ISO 26262 / MISRA C++
* **Toolchain & CI/CD:** Vector CANoe (CAPL), CANape, DaVinci Developer/Configurator, CMake, GitLab CI/CD, Jenkins, Infineon AURIX / ARM Cortex

---

#### Featured Proof-of-Concept Architectures
| Repository | Domain | Architecture & Key Metrics |
| :--- | :--- | :--- |
| **[SafeGuard-FuSa](https://github.com/ppd01/SafeGuard-FuSa)** | Functional Safety (ISO 26262 / EN 50128) | Deterministic C++20 safety supervisor on ARM Cortex-A8 enforcing **FTTI ≤ 50 ms** via windowed watchdogs (5–25 ms), E2E CRC-16 integrity, and automated Python fault injection. |
| **[ZonEdge-SDV-Gateway](https://github.com/ppd01/ZonEdge-SDV-Gateway)** | SDV & AUTOSAR SOME/IP | Bridges Layer 2 CAN (`vcan0`) to Layer 7 SOME/IP service notifications (`0x1234:0x8001`) over UDP with an on-device C++ Z-score anomaly detector and 10 Hz cockpit. |
| **[CoachConfig-SDV-FullStack-Gateway](https://github.com/ppd01/CoachConfig-SDV-FullStack-Gateway)** | Commercial Vehicle Edge Telemetry | Raspberry Pi 5 (ARM64) Signal-to-Service middleware unpacking cyclic CAN frames at **10 ms (<2% CPU)** into a React/FastAPI cockpit with powertrain validation. |
