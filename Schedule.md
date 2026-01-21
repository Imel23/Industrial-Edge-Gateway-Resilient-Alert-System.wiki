# Project Schedule & Agile Management

[← Back to Project Overview](https://github.com/Imel23/Industrial-Edge-Gateway-Resilient-Alert-System/wiki/Project-Overview-%E2%80%90-Industrial-Edge-Gateway-&-Resilient-Alert-System)

## 1. Dashboard & Methodology
We utilize an **Agile Scrum** approach with 10-day sprints. Task tracking, backlog management, and blocker identification are handled via our GitHub Project Board.

### 🔗 [Link to Live GitHub Project Board](https://github.com/users/Imel23/projects/1/views/1)

---

## 2. Roadmap Overview (3 Sprints)

| Sprint | Primary Focus | Key Objectives |
| :--- | :--- | :--- |
| **Sprint 1** | **Infrastructure & Foundations** | Yocto Setup, Simple LED Driver, React Skeleton, Basic MQTT. |
| **Sprint 2** | **Core System & Real-Time** | IRQ Driver (Button), Kernel Timers (Blinking), C++ Daemon, Python API. |
| **Sprint 3** | **IIO Integration & Automation** | DHT11 Driver (IIO), Device Tree, GitHub Actions CI/CD, Final Integration. |

---

## 3. Sprint 1: Infrastructure & Foundations
**Goal:** Establish a custom Linux image that boots and validate the cross-compilation toolchain.

| Issue ID | Task Name | Assignee | Status | Dependencies | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **#101** | **Setup Yocto Build Environment** | *[Imel23]* | **In Progress** | None | [Issue #101](#) |
| **#102** | **Dev. LED LKM (Simple Char Driver)** | *[Imel23]* | **Todo** | Blocked by #101 | [Issue #102](#) |
| **#103** | **Init. React Dashboard** | *[Imel23]* | **Done** | None | [Issue #103](#) |
| **#104** | **Implement Basic MQTT Python Client**| *[Imel23]* | **Todo** | None | [Issue #104](#) |

### Sprint 1 Deliverables & Definition of Done (DoD)

#### Issue #101: Setup Yocto Build Environment
**DoD:**
- [ ] Custom layer `meta-industrial-gateway` is pushed to the repo.
- [ ] The image builds successfully using `bitbake core-image-minimal`.
- [ ] The generated image boots correctly on QEMU (`runqemu`).
- [ ] The SDK is generated (`-c populate_sdk`) and installed.

#### Issue #102: Dev. LED LKM (Kernel Module)
**DoD:**
- [ ] Source code compiles as an "out-of-tree" module.
- [ ] Module loads (`insmod`) without Kernel Panic.
- [ ] Writing to `/dev/industrial_led` triggers the physical LED.
- [ ] Module unloads cleanly (`rmmod`).

#### Issue #103: Init. React Dashboard
**DoD:**
- [ ] React application scaffolds successfully (`create-react-app` or `vite`).
- [ ] Application runs locally on port 3000.
- [ ] Basic "Industrial Gateway" header and empty status cards are visible.

#### Issue #104: Implement Basic MQTT Python Client
**DoD:**
- [ ] Python script connects to a public broker (e.g., `test.mosquitto.org`) or local broker.
- [ ] Script successfully publishes a "Hello World" JSON message.
- [ ] Script subscribes to a command topic and prints received messages to console.

---

## 4. Sprint 2: Core Logic, Timers & Interrupts
**Goal:** Handle hardware events (Button), precise timing (Blinking), and core architecture.

| Issue ID | Task Name | Assignee | Status | Dependencies | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **#201** | **Dev. Button LKM (IRQ Handling)** | *[Imel23]* | **Backlog** | #101 | [Issue #201](#) |
| **#202** | **C++ System Daemon (Multithread)** | *[Imel23]* | **Backlog** | #101 | [Issue #202](#) |
| **#203** | **Python API Gateway (FastAPI)** | *[Imel23]* | **Backlog** | None | [Issue #203](#) |
| **#204** | **Implement Kernel Timers (Blinking Logic)** | *[Imel23]* | **Backlog** | #102 | [Issue #204](#) |

### Sprint 2 Deliverables & Definition of Done (DoD)

#### Issue #201: Button LKM (Interruptions)
**DoD:**
- [ ] Driver registers hardware IRQ on Button GPIO.
- [ ] Pressing the button triggers immediate kernel log (Top half).
- [ ] Interrupt counter increments correctly in `/proc/interrupts`.

#### Issue #202: C++ System Daemon
**DoD:**
- [ ] Daemon compiles via Yocto SDK.
- [ ] Listens on Unix Domain Socket `/tmp/gateway.sock`.
- [ ] Multithreaded: 1 thread for IPC, 1 thread for logic.
- [ ] Systemd service created to launch daemon at boot.

#### Issue #203: Python API Gateway (FastAPI)
**DoD:**
- [ ] FastAPI server runs on port 8000.
- [ ] Endpoint `GET /status` returns JSON data fetched from the C++ Daemon.
- [ ] Endpoint `POST /control` sends commands (e.g., LED ON) to the C++ Daemon via Socket.
- [ ] Auto-generated Swagger UI docs (`/docs`) are accessible.

#### Issue #204: Implement Kernel Timers (Blinking Logic)
**DoD:**
- [ ] Upgrade LED Driver (#102) to use `hrtimer` or `timer_list`.
- [ ] Writing a frequency (e.g., "500ms") to sysfs triggers hardware blinking handled by the Kernel.
- [ ] Blinking persists independently of user-space application status.

---

## 5. Sprint 3: IIO Integration & Automation
**Goal:** Complex sensor integration, Cloud telemetry, and CI/CD.

| Issue ID | Task Name | Assignee | Status | Dependencies | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **#301** | **DHT11 Driver (IIO Subsystem)** | *[Imel23]* | **Backlog** | #101 | [Issue #301](#) |
| **#302** | **Device Tree Overlay (DTO)** | *[Imel23]* | **Backlog** | None | [Issue #302](#) |
| **#303** | **MQTT & UI Integration** | *[Imel23]* | **Backlog** | #203, #103 | [Issue #303](#) |
| **#304** | **Setup GitHub Actions CI/CD** | *[Imel23]* | **Backlog** | None | [Issue #304](#) |

### Sprint 3 Deliverables & Definition of Done (DoD)

#### Issue #301: DHT11 via IIO
**DoD:**
- [ ] Driver registers in `/sys/bus/iio/devices/`.
- [ ] `cat` returns valid temperature/humidity.
- [ ] Data reading is reliable (checksum validation implemented).

#### Issue #302: Device Tree Overlay (DTO)
**DoD:**
- [ ] Custom `.dts` source file created mapping P9.14 (LED), P9.23 (Button), and P8.11 (DHT11).
- [ ] DTO compiles to `.dtbo` successfully.
- [ ] Overlay loads via U-Boot or configfs.
- [ ] `pinmux` status confirms pins are configured correctly (e.g., input vs output/pull-up).

#### Issue #303: MQTT & UI Integration
**DoD:**
- [ ] Full end-to-end data flow: Sensor -> IIO -> C++ -> Python -> MQTT -> React.
- [ ] Visual alert on UI when temperature exceeds threshold.
- [ ] Latency between button press and UI update is < 1 second.

#### Issue #304: Setup GitHub Actions CI/CD
**DoD:**
- [ ] GitHub Action triggers on push to `main`.
- [ ] Pipeline successfully builds the C++ Daemon.
- [ ] Pipeline runs unit tests (or QEMU boot test) and reports status.