<!-- MYSTIVARA — GitHub Profile -->

<div align="center">

<h1>Mystivara</h1>

<p><strong>Android Systems &amp; Native Software Engineer</strong></p>

<p>
  Building deterministic native engines, platform frameworks, and typography infrastructure for Android &amp; HyperOS.
</p>

<p>
  <a href="https://mystivara-creator.github.io"><img src="https://img.shields.io/badge/Website-mystivara--creator.github.io-0F172A?style=flat-square&logo=googlechrome&logoColor=38BDF8" alt="Official Website" /></a>
  <a href="https://t.me/VaraProjects"><img src="https://img.shields.io/badge/Telegram-Updates-0F172A?style=flat-square&logo=telegram&logoColor=38BDF8" alt="Telegram Channel" /></a>
  <a href="https://t.me/VaraProjectsDiscussion"><img src="https://img.shields.io/badge/Telegram-Community-0F172A?style=flat-square&logo=telegram&logoColor=94A3B8" alt="Telegram Community" /></a>
  <a href="https://instagram.com/mystivara"><img src="https://img.shields.io/badge/Instagram-@mystivara-0F172A?style=flat-square&logo=instagram&logoColor=94A3B8" alt="Instagram" /></a>
</p>

</div>

---

## Overview

Independent systems developer focused on **Android internals, Linux kernel interfaces, and native ARM64 engineering**. My work centers on turning low-level hardware and OS behavior into reliable, low-overhead software—prioritizing measurable stability, clean architecture, and reversible system control.

<table>
<tr>
<td width="50%" valign="top">

**Focus Areas**
- Native C++ system daemons & zero-overhead runtime tuning
- Android platform internals, HyperOS frameworks & Zygisk modules
- Linux kernel interfaces, CPU/GPU scheduling, thermal & I/O policies
- System-wide typography & font rasterization engines

</td>
<td width="50%" valign="top">

**Engineering Principles**
- Capability-aware adaptation over static hardware assumptions
- Zero sub-shell overhead and predictable resource footprints
- Evidence-based verification before retaining system mutations
- Clean-room design with deterministic, reversible recovery paths

</td>
</tr>
</table>

---

## Mystivara Ecosystem

Official website and release hub: **[mystivara-creator.github.io](https://mystivara-creator.github.io)**

### Flagship — [CoreFlow Engine](https://github.com/mystivara-creator/CoreFlow-Engine)

> Next-generation native C++ system engine for Android providing real-time dynamic kernel and OS tuning with zero sub-shell overhead.

CoreFlow Engine replaces static tweak scripts with a controlled runtime loop built around hardware capability discovery, coordinated mutation ownership, thermal-aware actuation, and verifiable recovery:

```text
Discover  ──▶  Evaluate  ──▶  Actuate  ──▶  Verify  ──▶  Retain / Restore
```

### Selected Projects

| Project | Domain | Summary | Target / Stack |
| :--- | :--- | :--- | :--- |
| **[CoreFlow-Engine](https://github.com/mystivara-creator/CoreFlow-Engine)** | System Engine | Native C++ real-time kernel & OS tuning engine with zero sub-shell overhead | `C++` · `Linux` · `Android` |
| **[CoreSurface](https://github.com/mystivara-creator/CoreSurface)** | Platform Module | Flagship feature unlock framework for Xiaomi, Redmi, and POCO devices | `HyperOS` · `Shell` |
| **[CoreSurface-Leica-Companion](https://github.com/mystivara-creator/CoreSurface-Leica-Companion)** | Companion Framework | Clean-room guarded flashable builder for the CoreSurface Leica Camera Bridge | `HyperOS 2–4` · `Android 14–17` |
| **[CoreType](https://github.com/mystivara-creator/CoreType)** | Typography Engine | Native Apple CoreText-parity San Francisco Pro & iOS 26.4 Emoji engine | `ARM64` · `HyperOS 1–4` · `Android 12–17` |
| **[PixelType](https://github.com/mystivara-creator/PixelType)** | Typography Engine | System-wide Google Sans Flex (Material 3 Expressive) engine with `epoll` watcher & Zygisk FreeType Retina rasterizer | `C++` · `Zygisk` · `Shell` |
| **[Umbrella-Project](https://github.com/mystivara-creator/Umbrella-Project)** | Custom Kernel | Device-specific Android/Linux kernel engineered for reliability, responsiveness, and energy efficiency | `Linux Kernel` · `Python` |
| **[Android-Kernel-Builder](https://github.com/mystivara-creator/Android-Kernel-Builder)** | Build Automation | Automated Android kernel compilation pipeline powered by GitHub Actions | `TypeScript` · `GitHub Actions` |

---

## Technical Stack

| Layer | Technologies |
| :--- | :--- |
| **Systems & Native** | `C++`, `Rust`, `CMake`, `ARM64`, `Zygisk`, `FreeType` |
| **Platform & Kernel** | `Android Internals`, `HyperOS`, `Linux Kernel`, `KernelSU`, `sysfs` / `procfs` |
| **Application & Scripting** | `Kotlin`, `Python`, `TypeScript`, `Bash / POSIX Shell` |
| **Tooling & CI/CD** | `Git`, `GitHub Actions`, `HTML / CSS` |

---

## Contribution Activity

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mystivara-creator/mystivara-creator/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/mystivara-creator/mystivara-creator/output/github-contribution-grid-snake.svg" />
    <img src="https://raw.githubusercontent.com/mystivara-creator/mystivara-creator/output/github-contribution-grid-snake.svg" alt="GitHub contribution activity" width="100%" />
  </picture>
</div>

---

<div align="center">
  <sub>
    <a href="https://mystivara-creator.github.io">Website</a> &nbsp;·&nbsp;
    <a href="https://github.com/mystivara-creator?tab=repositories">Repositories</a> &nbsp;·&nbsp;
    <a href="https://t.me/VaraProjects">Telegram Channel</a> &nbsp;·&nbsp;
    <a href="https://t.me/VaraProjectsDiscussion">Discussion</a> &nbsp;·&nbsp;
    <a href="https://instagram.com/mystivara">Instagram</a>
  </sub>
</div>
