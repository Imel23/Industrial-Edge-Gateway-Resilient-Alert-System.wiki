# Project Roadmap & Agile Management

## 1. Product Vision

Build an industrial-grade IIoT gateway for critical environment monitoring, offering high reliability, resilience to failures, and a modern control interface.

## 2. Architecture & CI/CD Strategy

The system follows a layered architecture (User Space, Kernel Space, Hardware). To ensure stability and prevent "integration hell," every sprint includes a mandatory **CI/CD verification** task to validate cross-compilation and build integrity.

## 3. Epic Structure

The roadmap is organized into **4 Epics** (major features) developed across **3 Sprints**:

| Epic | Description |
| :-- | :-- |
| **E01: System Foundation & Hardware** | Create a custom Linux image, configure hardware, and develop low-level kernel drivers. |
| **E02: Embedded Intelligence & Daemon** | Develop the C++ daemon that orchestrates hardware and exposes functionality via inter-process communication. |
| **E03: Connectivity & User Interface** | Implement the web API, MQTT bridge, and user interface for remote control and monitoring. |
| **E04: Validation, Security & CI/CD** | Ensure robustness, security, and automation of build and deployment across the entire system. |

## 4. Roadmap Overview (3 Sprints)

| Sprint | Primary Focus | Key Objectives | Duration |
| :-- | :-- | :-- | :-- |
| **Sprint 1** | **System Foundation & Hardware** | Yocto Image, Device Tree (Pinmux), Initial CI, LED Driver. | 2 weeks |
| **Sprint 2** | **Embedded Intelligence & UI Core** | IRQ Handling, Timers, DHT11 (IIO), React Skeleton. | 2-3 weeks |
| **Sprint 3** | **Integration & Validation** | C++ Daemon, Python API, MQTT, Full UI, System Validation, Security. | 3-4 weeks |

---

## 5. Sprint 1: System Foundation & Hardware

**Goal:** A booting custom Linux image where the Hardware Abstraction is defined and the CI pipeline is live.

| User Story | Title | Epic | Priority | Dependencies | Link |
| :-- | :-- | :-- | :-- | :-- | :-- |
| **US101** | Custom Yocto Image and SDK for Development | E01 | High | None | [#11](https://github.com/Imel23/Industrial-Edge-Gateway-Resilient-Alert-System/issues/11) |
| **US102** | Device Tree Overlay for Hardware Configuration | E01 | High | US101 | [#12](https://github.com/Imel23/Industrial-Edge-Gateway-Resilient-Alert-System/issues/12) |
| **US103** | Kernel Driver for LED Control | E01 | Medium | US102 | [#13](https://github.com/Imel23/Industrial-Edge-Gateway-Resilient-Alert-System/issues/13) |
| **US104** | CI/CD Pipeline on GitHub Actions | E04 | High | None | [#14](https://github.com/Imel23/Industrial-Edge-Gateway-Resilient-Alert-System/issues/14) |

### Sprint 1 Deliverables

**US101: Custom Yocto Image and SDK**
- Custom layer `meta-industrial-gateway` is created and pushed to the repository
- Image builds without errors and boots on BeagleBone Black or QEMU
- SDK is generated and can cross-compile a "Hello World" C++ program

**US102: Device Tree Overlay**
- `.dts` file defines pins for LED, button, and DHT11
- DTO compiles to `.dtbo` and loads successfully
- Pinmux status confirms correct pin configuration

**US103: Kernel Driver for LED**
- Driver uses `platform_driver_register` matching the DTO
- `/dev/industrial_led` controls hardware
- Module loads/unloads cleanly without memory leaks

**US104: CI/CD Pipeline**
- `.github/workflows/build.yml` file is created
- Pipeline compiles a test C++ program with the Yocto SDK
- Pipeline status is visible on the repository page

---

## 6. Sprint 2: Embedded Intelligence & UI Core

**Goal:** Handle hardware events, establish the UI foundation, and maintain build stability.

| User Story | Title | Epic | Priority | Dependencies | Link |
| :-- | :-- | :-- | :-- | :-- | :-- |
| **US201** | Kernel Driver for Button with IRQ Handling | E02 | High | US102 | [#15](https://github.com/Imel23/Industrial-Edge-Gateway-Resilient-Alert-System/issues/15) |
| **US202** | LED Blinking with Kernel Timers | E02 | Medium | US103 | [#16](https://github.com/Imel23/Industrial-Edge-Gateway-Resilient-Alert-System/issues/16) |
| **US203** | DHT11 Sensor Integrated via IIO Subsystem | E02 | High | US102 | [#17](https://github.com/Imel23/Industrial-Edge-Gateway-Resilient-Alert-System/issues/17) |
| **US204** | React Application Skeleton | E03 | Medium | None | [#18](https://github.com/Imel23/Industrial-Edge-Gateway-Resilient-Alert-System/issues/18) |
| **US205** | CI/CD for Kernel Modules and React | E04 | Medium | US104 | [#19](https://github.com/Imel23/Industrial-Edge-Gateway-Resilient-Alert-System/issues/19) |

### Sprint 2 Deliverables

**US201: Button Driver with IRQ**
- Driver registers hardware IRQ on button GPIO
- Debouncing logic is implemented
- Interrupt counter increments in `/proc/interrupts`

**US202: LED Blinking with Timers**
- LED driver uses `hrtimer` or `timer_list`
- Writing frequency to sysfs triggers hardware blinking
- Timer is properly canceled on module unload

**US203: DHT11 via IIO**
- Driver registers in `/sys/bus/iio/devices/`
- Reading `in_temp_raw` and `in_humidityrelative_raw` returns valid values
- Checksum validation ensures data integrity

**US204: React Skeleton**
- React project initialized with Vite
- Navigation structure created (sidebar + main view)
- Empty components created with mocked data
- Responsive layout implemented

**US205: CI/CD Update**
- Pipeline compiles all kernel modules against kernel headers
- Pipeline executes `npm run build` for React project
- Pipeline execution time is optimized

---

## 7. Sprint 3: Integration & Validation

**Goal:** Complete the application logic, connect all system layers, and validate end-to-end functionality.

| User Story | Title | Epic | Priority | Dependencies | Link |
| :-- | :-- | :-- | :-- | :-- | :-- |
| **US301** | Multithreaded C++ System Daemon | E02 | High | US201, US203 | [#20](https://github.com/Imel23/Industrial-Edge-Gateway-Resilient-Alert-System/issues/20) |
| **US302** | FastAPI and MQTT Bridge | E03 | High | US301 | [#21](https://github.com/Imel23/Industrial-Edge-Gateway-Resilient-Alert-System/issues/21) |
| **US303** | Full React UI Integration | E03 | High | US204, US302 | [#22](https://github.com/Imel23/Industrial-Edge-Gateway-Resilient-Alert-System/issues/22) |
| **US304** | Complete System Validation Plan | E04 | Medium | US303 | [#23](https://github.com/Imel23/Industrial-Edge-Gateway-Resilient-Alert-System/issues/23) |
| **US305** | Complete CI/CD Pipeline with Yocto Build | E04 | Medium | US205 | [#24](https://github.com/Imel23/Industrial-Edge-Gateway-Resilient-Alert-System/issues/24) |
| **US306** | MQTT and API Security | E04 | High | None | [#25](https://github.com/Imel23/Industrial-Edge-Gateway-Resilient-Alert-System/issues/25) |

### Sprint 3 Deliverables

**US301: C++ System Daemon**
- Daemon listens on Unix Domain Socket `/tmp/gateway.sock`
- Multithreaded: 1 thread for hardware polling, 1 for IPC
- Systemd service manages the daemon

**US302: FastAPI & MQTT**
- FastAPI exposes REST endpoints: `GET /sensors`, `POST /led/control`
- Telemetry published to MQTT broker every 5 seconds
- Swagger UI documentation accessible at `/docs`

**US303: Full UI Integration**
- End-to-end flow: Sensor → IIO → C++ → Python → MQTT → React
- Real-time sensor data displayed on dashboard
- Visual alert triggers when temperature exceeds threshold

**US304: System Validation**
- **Longevity:** System runs for 12h without crash, OOM, or kernel panic
- **Concurrency:** LED control works while DHT11 is actively polled
- **Latency:** Button press to UI update < 500ms
- **Load:** API responds correctly to 100 simultaneous requests

**US305: Complete CI/CD**
- Pipeline compiles complete Yocto image
- Pipeline executes unit tests (C++ daemon, Python API)
- Pipeline executes integration tests on QEMU
- Artifacts (image, SDK) are saved

**US306: Security**
- MQTT broker uses TLS (MQTTS)
- FastAPI uses HTTPS or is behind an HTTPS reverse proxy
- Authentication mechanism implemented (API key, JWT, or OAuth2)
- Secrets are not hardcoded in the code

---

## 8. Success Metrics

| Metric | Target | Frequency |
| :-- | :-- | :-- |
| **Velocity** | Number of User Stories completed per sprint | Per sprint |
| **Burn-down** | Progress toward sprint completion | Daily |
| **Test Coverage** | > 70% for critical code | Per sprint |
| **CI/CD Build Time** | < 15 minutes for complete build | Weekly |
| **Critical Bugs** | 0 blocking bugs in production | Continuous |

---

## 9. Next Actions

**This Week:**
1. Review Sprint 1 tickets on GitHub
2. Validate acceptance criteria
3. Set up Yocto development environment

**Sprint 1 Start:**
- Begin with **US101** (Yocto Image & SDK) - foundation for everything
- Then **US102** (Device Tree Overlay)
- Parallel: **US103** (LED Driver) and **US104** (CI/CD)

**Agile Rituals:**
- Daily Standup (5-10 min)
- Sprint Review (end of each sprint)
- Retrospective (identify improvements)
