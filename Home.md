# Project Overview: Industrial Edge Gateway

## 1. Goals and Motivation

The goal is to build a production-grade Industrial Edge Gateway. The system monitors environmental conditions (Temperature/Humidity) and manages critical visual alerts through dedicated kernel-space logic.
Motivation: Demonstrating a professional "Edge-to-Cloud" pipeline where low-level hardware constraints (Kernel IRQs, Timers) meet high-level connectivity (MQTT, REST).

System Architecture Diagram

## 2. Technical Specifications

* Build System: Yocto Project (Release: Scarthgap 5.0 LTS).

* Hardware Platform: BeagleBone Black (AM335x ARM Cortex-A8).

* Simulation: Full QEMU ARM support for CI/CD validation.

## 3. Software Components & Open Source Projects

* Paho MQTT Python: Used for cloud telemetry and remote command subscription. [Reference](https://pypi.org/project/paho-mqtt/)

* FastAPI: Modern web framework for the local diagnostic dashboard. [Reference](https://fastapi.tiangolo.com/)

* libgpiod: C library for GPIO character device interaction. [Reference](https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git/)

## 4. Course Content Coverage

Previous Content: Utilizing Yocto layers, BitBake recipes, and cross-compilation environments (from Assignments 1-4).

Previously Discussed Content:

* Kernel Programming: Character drivers and LKM management.

* System Programming: POSIX threads (pthreads) and I/O Multiplexing (poll).

* IIO Subsystem: Integration of DHT11 via the industrial I/O kernel framework.

* Device Tree Overlays (DTO): Dynamic hardware configuration for the AM335x.

* MQTT Protocol: Industrial messaging for remote monitoring.
