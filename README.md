# Arc OS

![Status](https://img.shields.io/badge/Status-In%20Active%20Development%20(Coming%20Soon)-blue)
![Architecture](https://img.shields.io/badge/Architecture-ARM64%20Hybrid-orange)
![Beta Target](https://img.shields.io/badge/Beta%20Target-SM--A145P-green)
![Developer](https://img.shields.io/badge/Developer-Solo%20Project-purple)

**Arc OS** is an independent, high-performance mobile operating system currently in active development. Built from the ground up with a custom **Rust-based userspace** running atop the stock Android kernel, Arc OS eliminates heavy Android UI layers in favor of a fast, modular, hardware-accelerated mobile experience.

> **Device Availability:** Initial **Beta releases** target the **Samsung Galaxy A14 (`SM-A145P`)** first, with support for **additional smartphones and ARM64 devices** planned in future updates.

---

## Architecture & Core Design

* **Hybrid Kernel & Rust Userspace:** Retains the stock Android kernel for reliable low-level hardware and driver compatibility while replacing the entire userspace and system logic with a custom native **ARM64** stack written in **Rust**.
* **Matte-Titanium Industrial UI:** Features a custom-engineered graphical shell and windowing system with a matte-titanium industrial aesthetic, native touchscreen input handling, and a built-in custom on-screen keyboard.
* **Hardware-Accelerated & Modular:** Designed without traditional Android framework overhead, enabling direct hardware-accelerated rendering, responsive system process management, and secure, sandboxed app execution.

---

## App Ecosystem & `.apkg` Format

* **Proprietary `.apkg` Package Format:** Standalone, independent application packaging and installation system that operates without relying on traditional app stores.
* **Integrated Android APK Converter:** Includes built-in tooling to convert and run existing Android `.apk` packages inside the Arc OS environment.
* **Developer-Friendly Stack:** Supports native **ARM64** binaries alongside **Rust**, **TypeScript**, and **JavaScript** for building modern mobile applications.

---

## Built-In System Suite

Arc OS ships with a cohesive suite of native core applications designed around its industrial UI:
* **Web Browser:** Fast, lightweight native browser.
* **Camera:** Direct hardware-integrated camera app.
* **System & Process Manager:** Real-time process control and advanced system settings.
* **Native Games:** Built-in playable titles optimized for Arc OS graphics rendering.

---

## Development Roadmap

- [x] Hybrid architecture & stock kernel integration strategy
- [x] Matte-titanium UI design system & custom on-screen keyboard
- [x] `.apkg` format specification & Android APK converter design
- [ ] Full Rust userspace & hardware-accelerated shell completion
- [ ] Initial **Beta Release** for Samsung Galaxy A14 (`SM-A145P`)
- [ ] Expanding hardware support to additional smartphones

---

## About the Creator

**Arc OS** is independently designed, engineered, and built entirely from scratch by **Islam Surchy**, a **15-year-old solo developer from Kurdistan**. Every layer of the project—from system architecture and UI design to the `.apkg` ecosystem and tooling—is developed single-handedly without an external team.
