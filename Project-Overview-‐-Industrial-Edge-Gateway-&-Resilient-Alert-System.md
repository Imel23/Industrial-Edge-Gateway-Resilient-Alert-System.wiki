#  Industrial Edge Gateway & Resilient Alert System

## Overview
The **Industrial Edge Gateway & Resilient Alert System** is a professional-grade embedded solution designed for critical environment monitoring. The system bridges high-performance hardware interfacing with modern IIoT (Industrial IoT) architectures.

**Goals and Motivation:** In industrial settings, environmental data must be processed with high reliability, and safety alerts (such as visual alarms or emergency stops) must operate independently of high-level application failures. This project demonstrates how to handle low-level hardware constraints (Kernel IRQs, Timers) while providing high-level connectivity (MQTT, REST).

---

## System Block Diagram
The following diagram illustrates the interaction between the User Space (C++ Daemon/Python API), the Kernel Space (LKM Drivers/IIO Subsystem), and the Physical Hardware (BeagleBone Black).

```mermaid
graph TD
    subgraph User_Space [User Space]
        GUI[React Dashboard] <--> PyAPI[Python/FastAPI Gateway]
        PyAPI <--> MQTT[MQTT Broker]
        PyAPI <-->|Unix Domain Socket| Daemon[C++ System Daemon]
    end

    subgraph Kernel_Space [Kernel Space]
        Daemon <--> VFS[Virtual File System /dev, /sys]
        VFS <--> LED_LKM[Custom LED Driver LKM]
        VFS <--> BTN_LKM[Custom Button IRQ Driver]
        VFS <--> IIO[IIO Subsystem / DHT11]
    end

    subgraph Hardware [Hardware Layer]
        LED_LKM --> Phys_LED[Physical LED P9.14]
        Phys_BTN[Reset Button P9.23] --> BTN_LKM
        Phys_DHT[DHT11 Sensor P8.11] --> IIO
    end

```

---

## Target Build System

This project utilizes the **Yocto Project** (Release: *Scarthgap 5.0 LTS*) to create a custom, minimal, and secure Linux distribution.

## Hardware Platform

The selected hardware platform is the **BeagleBone Black** (AM335x ARM Cortex-A8).

* **Support:** This platform is natively supported by the `meta-beagleboard` BSP layer.
* **Sourcing:** Hardware includes the BeagleBone Black Rev C, DHT11 sensor, and basic electronic components.
* **QEMU:** A virtual `qemuarm` target is also supported for CI/CD and rapid development.

---

## Open Source Projects Used

* **Paho MQTT Python:** For IIoT telemetry and remote command handling.
* **FastAPI:** Modern web framework for the local diagnostic interface.
* **libgpiod:** For efficient GPIO character device interactions in user space.

---

## Project Context & Evolution

### Previously Discussed Content

The project builds upon the foundations of modern embedded systems:

* **Yocto Layers:** Custom layer creation (`meta-industrial-gateway`) and BitBake recipe management.
* **Cross-Compilation:** Utilizing Yocto-generated SDKs for C++ and Kernel development.
* **POSIX System Programming:** Multithreaded daemon architecture and Unix Domain Sockets for IPC.

### New Content & Advanced Implementation

This project introduces several advanced topics:

**Kernel-Level Implementations:**

* **Loadable Kernel Modules (LKM):** Implementation of custom character drivers for the LED and Button.
* **Interrupt Handling:** Using Hardware IRQs in kernel space for real-time button response.
* **Kernel Timers:** Implementing precise blinking logic within the kernel using `ktime` and `hrtimers`.

**System Integration:**

* **Industrial I/O (IIO) Subsystem:** Integrating the DHT11 sensor using the standard Linux IIO framework.
* **Device Tree Overlays (DTO):** Dynamic hardware configuration and pinmuxing for the AM335x SoC.
* **MQTT Protocol:** Implementing industrial M2M communication for cloud telemetry.
* **GitHub Actions CI/CD:** Automating builds and simulation tests via QEMU in a cloud environment.

---

## Source Code Organization

* **Yocto Implementation:** The main repository hosts the `meta-industrial-gateway` layer.
* **Application Code:** The C++ System Daemon and Kernel Drivers are located in the `src/` directory.
* **Gateway & UI:** The Python/MQTT gateway and the React GUI are located under `src/api/` and `src/gui/`.

[**Repository Link**](https://github.com/Imel23/Industrial-Edge-Gateway-Resilient-Alert-System)






