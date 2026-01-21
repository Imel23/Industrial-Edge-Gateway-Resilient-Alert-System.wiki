# Project Schedule & Agile Management

## 1. System Architecture & CI/CD Strategy
The system follows a layered architecture. To ensure stability and prevent "integration hell," every sprint includes a mandatory **CI/CD verification** task to validate cross-compilation and build integrity.

---

## 2. Roadmap Overview (3 Sprints)

| Sprint | Primary Focus | Key Objectives |
| :--- | :--- | :--- |
| **Sprint 1** | **BSP & Infrastructure** | Yocto Image, **Device Tree (Pinmux)**, Initial CI, LED Driver. |
| **Sprint 2** | **Kernel & Frontend Core** | IRQ Handling, Timers, **DHT11 (IIO)**, **React Skeleton**. |
| **Sprint 3** | **Integration & Cloud** | C++ Daemon, Python API, MQTT, **System Validation**. |

---

## 3. Sprint 1: BSP, Device Tree & Infrastructure
**Goal:** A booting custom Linux image where the Hardware Abstraction is defined and the CI pipeline is live.



| Issue ID | Task Name | Assignee | Status | Dependencies | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **#101** | **Setup Yocto Build & SDK** | *[Imel23]* | **In Progress** | None | [Issue #101](https://github.com/Imel23/Industrial-Edge-Gateway-Resilient-Alert-System/issues/7) |
| **#102** | **Device Tree Overlay (DTO)** | *[Imel23]* | **Todo** | #101 | [Issue #102](https://github.com/Imel23/Industrial-Edge-Gateway-Resilient-Alert-System/issues/8) |
| **#103** | **Dev. LED LKM (Platform Driver)** | *[Imel23]* | **Todo** | #102 | [Issue #103](https://github.com/Imel23/Industrial-Edge-Gateway-Resilient-Alert-System/issues/9) |
| **#104** | **Setup CI/CD (GitHub Actions)**| *[Imel23]* | **Todo** | None | [Issue #104](https://github.com/Imel23/Industrial-Edge-Gateway-Resilient-Alert-System/issues/10) |

### Sprint 1 Deliverables & Definition of Done (DoD)

#### Issue #101: Setup Yocto Build & SDK
- [ ] Custom layer `meta-industrial-gateway` is pushed to the repo.
- [ ] Image builds and boots on target/QEMU via `runqemu`.
- [ ] SDK is generated (`-c populate_sdk`) and verifiable.

#### Issue #102: Device Tree Overlay (DTO)
- [ ] `.dts` defines LED (Output), Button (Input), and DHT11 (Data) pins.
- [ ] DTO compiles to `.dtbo` and loads successfully.
- [ ] Pinmux status confirms pins are correctly claimed by the OS.

#### Issue #103: Dev. LED LKM (Platform Driver)
- [ ] Driver uses `platform_driver_register` matching the DTO.
- [ ] `/dev/industrial_led` controls hardware.
- [ ] Module unloads cleanly without memory leaks or errors.

#### Issue #104: Setup CI/CD (Initial)
- [ ] GitHub Action workflow `.yml` created.
- [ ] Pipeline successfully compiles a C++ dummy app using a Dockerized SDK.

---

## 4. Sprint 2: Kernel Deep Dive & Frontend Core
**Goal:** Handle hardware events, establish the UI foundation, and maintain build stability.

| Issue ID | Task Name | Assignee | Status | Dependencies | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **#201** | **Button LKM (IRQ Handling)** | *[Imel23]* | **Backlog** | #102 | [Issue #201](#) |
| **#202** | **Kernel Timers (Blinking)** | *[Imel23]* | **Backlog** | #103 | [Issue #202](#) |
| **#203** | **DHT11 Driver (IIO Subsystem)** | *[Imel23]* | **Backlog** | #102 | [Issue #203](#) |
| **#204** | **React Dashboard Skeleton** | *[Imel23]* | **Backlog** | None | [Issue #204](#) |
| **#205** | **CI: Kernel & UI Build Check** | *[Imel23]* | **Backlog** | #104 | [Issue #205](#) |

### Sprint 2 Deliverables & Definition of Done (DoD)

#### Issue #201: Button LKM (Interruptions)
**DoD:**
- [ ] Driver registers hardware IRQ on Button GPIO.
- [ ] Debouncing logic is implemented.
- [ ] Interrupt counter increments correctly in `/proc/interrupts`.

#### Issue #202: Kernel Timers (Blinking)
**DoD:**
- [ ] Upgrade LED Driver to use `hrtimer` or `timer_list`.
- [ ] Writing a frequency to sysfs triggers hardware blinking handled by the Kernel.

#### Issue #203: DHT11 via IIO
**DoD:**
- [ ] Driver registers in `/sys/bus/iio/devices/`.
- [ ] `cat` returns valid temperature/humidity values.
- [ ] Checksum validation is implemented for data integrity.

#### Issue #204: React Dashboard Skeleton
- [ ] App bootstrapped with Vite/React.
- [ ] UI components for "Sensor Data" and "LED Control" created with mock data.
- [ ] Responsive layout (Sidebar + Main View) implemented.
- [ ] `npm run build` executes without errors.

#### Issue #205: CI Update (Verification)
- [ ] GitHub Actions updated to run `npm build` for the React frontend.
- [ ] Pipeline compiles all new Kernel modules (#201, #203) against kernel headers.

---

## 5. Sprint 3: Application Layer & Final Validation
**Goal:** Complete the data loop and perform rigorous system-wide testing.



| Issue ID | Task Name | Assignee | Status | Dependencies | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **#301** | **C++ System Daemon (Multithread)** | *[Imel23]* | **Backlog** | #201, #203 | [Issue #301](#) |
| **#302** | **Python API & MQTT Bridge** | *[Imel23]* | **Backlog** | #301 | [Issue #302](#) |
| **#303** | **Full UI Integration** | *[Imel23]* | **Backlog** | #204, #302 | [Issue #303](#) |
| **#304** | **Final System Validation** | *[Imel23]* | **Backlog** | All | [Issue #304](#) |
| **#305** | **CI: Full System Pipeline** | *[Imel23]* | **Backlog** | #205 | [Issue #305](#) |

### Sprint 3 Deliverables & Definition of Done (DoD)

#### Issue #301: C++ System Daemon
**DoD:**
- [ ] Listens on Unix Domain Socket `/tmp/gateway.sock`.
- [ ] Multithreaded: 1 thread for hardware polling, 1 for IPC.
- [ ] Systemd service is created to manage the daemon.

#### Issue #302: Python API & MQTT
**DoD:**
- [ ] FastAPI server bridges UDS commands to REST endpoints.
- [ ] Telemetry is published to an MQTT broker in JSON format.
- [ ] Auto-generated Swagger UI docs are accessible at `/docs`.

#### Issue #303: Full UI Integration
**DoD:**
- [ ] End-to-end flow: Sensor -> IIO -> C++ -> Python -> MQTT -> React.
- [ ] Real-time updates visible on the dashboard without manual refresh.
- [ ] Visual alert triggers on UI when temperature thresholds are exceeded.

#### Issue #304: Final System Validation
- [ ] **Longevity:** System runs for 12 hours without Out-of-Memory (OOM) or Kernel Panics.
- [ ] **Concurrency:** LED toggle works while DHT11 is being actively polled.
- [ ] **End-to-End Latency:** Button press to UI update is < 500ms.
- [ ] **Deployment:** `bitbake` generates a final `.img` with all services auto-enabled at boot.

#### Issue #305: CI Final (Integration)
- [ ] Pipeline performs a "Full Stack" check: Compiles C++ Daemon, Python dependencies, and React build in one unified workflow.

