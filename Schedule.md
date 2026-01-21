# Project Schedule & Agile Management

[← Back to Project Overview](https://github.com/Imel23/Industrial-Edge-Gateway-Resilient-Alert-System/wiki/Project-Overview-%E2%80%90-Industrial-Edge-Gateway-&-Resilient-Alert-System)

## 1. Dashboard & Methodology
We utilize an **Agile Scrum** approach with 10-day sprints. Task tracking, backlog management, and blocker identification are handled via our GitHub Project Board.

### 🔗 [Link to Live GitHub Project Board](https://github.com/users/Imel23/projects/1/views/1)

---

## 2. Roadmap Overview (3 Sprints)

| Sprint | Primary Focus | Key Objectives |
| :--- | :--- | :--- |
| **Sprint 1** | **Infrastructure & Foundations** | Yocto Setup, Simple LED Driver, React Skeleton. |
| **Sprint 2** | **Core System & Real-Time** | IRQ Driver (Button), C++ Daemon, IPC (Sockets), Python API. |
| **Sprint 3** | **IIO Integration & Telemetry** | DHT11 Driver (IIO), Device Tree, MQTT, Final Dashboard. |

---

## 3. Sprint 1: Infrastructure & Foundations
**Goal:** Establish a custom Linux image that boots and validate the cross-compilation toolchain.

| Issue ID | Task Name | Assignee | Status | Dependencies | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **#101** | **Setup Yocto Build Environment** | *[Imel23]* | **In Progress** | None | [Issue #101](#) |
| **#102** | **Dev. LED LKM (Simple Char Driver)** | *[Imel23]* | **Todo** | Blocked by #101 | [Issue #102](#) |
| **#103** | **Init. React Dashboard** | *[Imel23]* | **Todo** | None | [Issue #103](#) |

### Sprint 1 Deliverables & Definition of Done (DoD)

#### Issue #101: Setup Yocto Build Environment
**Status:** `meta-industrial-gateway` layer created. Debugging `local.conf` network settings.

**DoD:**
- [ ] Custom layer `meta-industrial-gateway` is pushed to the repo.
- [ ] The image builds successfully using `bitbake core-image-minimal`.
- [ ] The generated image boots correctly on QEMU (`runqemu`).
- [ ] The SDK is generated (`-c populate_sdk`) and installed for cross-development.

#### Issue #102: Dev. LED LKM (Kernel Module)
**DoD:**
- [ ] Source code compiles as an "out-of-tree" module against the kernel headers.
- [ ] Module loads (`insmod`) without Kernel Panic.
- [ ] Writing to the device node (`echo 1 > /dev/industrial_led`) triggers the physical LED (or log).
- [ ] Module unloads cleanly (`rmmod`) without memory leaks.

---

## 4. Sprint 2: Core Logic & Interrupt Handling
**Goal:** Handle hardware events (Button) and implement the core software architecture (C++/Python).

| Issue ID | Task Name | Assignee | Status | Dependencies | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **#201** | **Dev. Button LKM (IRQ Handling)** | *[Imel23]* | **Backlog** | #101 | [Issue #201](#) |
| **#202** | **C++ System Daemon (Multithread)** | *[Imel23]* | **Backlog** | #101 | [Issue #202](#) |
| **#203** | **Python API Gateway (FastAPI)** | *[Imel23]* | **Backlog** | None | [Issue #203](#) |

### Sprint 2 Deliverables & Definition of Done (DoD)

#### Issue #201: Button LKM (Interruptions)
**DoD:**
- [ ] The driver registers a hardware IRQ on the Button GPIO.
- [ ] Pressing the button triggers an immediate kernel log (Top half).
- [ ] (Optional) Implementation of a Tasklet or Workqueue for processing (Bottom half).

#### Issue #202: C++ System Daemon
**DoD:**
- [ ] Daemon compiles successfully using the Yocto SDK.
- [ ] Daemon listens on a Unix Domain Socket `/tmp/gateway.sock`.
- [ ] Multithreaded Architecture: 1 thread for socket communication, 1 thread for business logic.
- [ ] Systemd service created to launch the daemon at boot.

---

## 5. Sprint 3: IIO Integration & Full Stack
**Goal:** Complex sensor integration, Cloud telemetry, and final HMI.

| Issue ID | Task Name | Assignee | Status | Dependencies | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **#301** | **DHT11 Driver (IIO Subsystem)** | *[Imel23]* | **Backlog** | #101 | [Issue #301](#) |
| **#302** | **Device Tree Overlay (DTO)** | *[Imel23]* | **Backlog** | None | [Issue #302](#) |
| **#303** | **MQTT & UI Integration** | *[Imel23]* | **Backlog** | #203, #103 | [Issue #303](#) |

### Sprint 3 Deliverables & Definition of Done (DoD)

#### Issue #301: DHT11 via IIO
**DoD:**
- [ ] Driver registers correctly in `/sys/bus/iio/devices/`.
- [ ] `cat` on sysfs files returns valid temperature and humidity data.
- [ ] Device Tree Overlay correctly configures pinmuxing (P8.11).

#### Issue #303: MQTT & UI Integration
**DoD:**
- [ ] Python client publishes JSON data to the MQTT broker.
- [ ] React Dashboard displays data in real-time (via WebSocket or Polling).
- [ ] A visual alert is displayed on the UI if the temperature exceeds a critical threshold.