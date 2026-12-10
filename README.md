# BLOODBORNE WINDOWS DEVELOPMENT

<p align="center">
  <img src="Bloodborneicon.ico" width="96" alt="Bloodborne Windows Development icon">
</p>

<p align="center">
  **Bringing Bloodborne closer to a native Windows experience.**
</p>

<p align="center">
  <img src="https://flat.badgen.net/badge/PLATFORM/WINDOWS/0078D6?labelColor=1a0f0f&icon=windows">
  <img src="https://flat.badgen.net/badge/STATUS/EXPERIMENTAL/b22222?labelColor=1a0f0f">
  <a href="https://github.com/Singularity-618/Bloodborne-Windows-Development/stargazers">
    <img src="https://flat.badgen.net/github/stars/Singularity-618/Bloodborne-Windows-Development?label=STARS&labelColor=1a0f0f&color=c9a227&icon=github">
  </a>
  <a href="https://github.com/Singularity-618/Bloodborne-Windows-Development/commits/master">
    <img src="https://flat.badgen.net/github/last-commit/Singularity-618/Bloodborne-Windows-Development?label=LAST%20COMMIT&labelColor=1a0f0f&color=6b6b6b&icon=git">
  </a>
</p>

---

## About the project

**Bloodborne Windows Development** is an experimental community-driven development project focused on improving the Windows experience of Bloodborne.

Based on the original [Bloodborne PC Windows Port](https://github.com/Mrsuss60/bloodborne_pc_windows_port), this repository contains additional modifications, compatibility experiments, performance adjustments, and debugging work.

The objective is to make Bloodborne easier to launch and use directly from Windows, without requiring a separate emulator window.

This is an ongoing development project, not an official PC release or a complete native source port.

## Project highlights

- **Direct Windows launching:** Development focused on launching the game through Windows scripts and shortcuts.
- **Custom runtime modifications:** Changes to selected runtime and GPU components.
- **Vulkan diagnostics:** Additional GPU and Vulkan capability logging.
- **Shader diagnostics:** Improved identification of shader operations and unsupported execution paths.
- **Performance experimentation:** Adjustments and testing aimed at improving stability and frame pacing.
- **Graphics configuration:** Custom settings for resolution, sharpening, texture quality, and other rendering options.
- **Mouse and keyboard:** Windows control configuration and responsiveness adjustments.

## Development status

<blockquote>
**EXPERIMENTAL — ACTIVE DEVELOPMENT**

The game has successfully booted and reached playable gameplay on the development machine. Extended gameplay has also been tested.

Stability, performance, and graphical compatibility are still under investigation. Some visual issues and occasional unexpected exits remain unresolved.
</blockquote>

### Current development priorities

1. Improve runtime stability and investigate unexpected exits.
2. Investigate missing character models and graphical rendering issues.
3. Improve Vulkan compatibility and GPU resource handling.
4. Optimize performance without unnecessarily sacrificing image quality.
5. Improve Windows launching and installation instructions.

## Development hardware

The following hardware is used for development and testing. These specifications are **not minimum system requirements**.

| Component | Development system |
|---|---|
| Operating system | Windows 11 |
| GPU | NVIDIA GeForce GTX 1050 Ti 4 GB |
| CPU | Intel Core i3-9100 @ 3.60 GHz |
| RAM | 16 GB |
| Graphics API | Vulkan |

Performance varies depending on the scene, configuration, drivers, and hardware.

## Technical foundation

This project builds on the original Windows port and its integration of the [shadPS4](https://github.com/shadps4-emu/shadPS4) graphics components.

The underlying architecture includes:

- Native x86-64 execution of the PS4 game code.
- A specialized runtime implementing required PS4 system functionality.
- GPU command processing and shader translation through the shadPS4 Vulkan video core.
- Vulkan rendering and shader pipeline management.
- Windows-specific runtime, input, and memory handling.

This is not a game source-code reconstruction. The project works with the original game's executable and supporting runtime components.

## Building and game files

This repository is intended for development and testing.

Build requirements and setup instructions are based on the original project's Windows build environment. See the [original project](https://github.com/Mrsuss60/bloodborne_pc_windows_port) for its underlying architecture and build documentation.

You must provide your own legally obtained and properly prepared Bloodborne game files.

**No copyrighted Bloodborne game files are included in this repository.**

Do not upload game dumps, executable game files, proprietary assets, or game caches.

## Repository

**Project:** [Singularity-618/Bloodborne-Windows-Development](https://github.com/Singularity-618/Bloodborne-Windows-Development)

**Original project:** [Mrsuss60/bloodborne_pc_windows_port](https://github.com/Mrsuss60/bloodborne_pc_windows_port)

The original project and its contributors are credited for the work this development builds upon. Additional modifications in this repository are intended to be documented as development continues.

## Credits and licenses

This project builds upon the work of the original developers and open-source contributors.

Special thanks to:

- **Mrsuss60** — Original Windows port.
- **deadinside28** — Original Linux port architecture and implementation.
- **shadPS4 contributors** — Vulkan video core and shader recompiler.
- **droogie and bbhost contributors** — Related project contributions.
- **FireBurn** — FSR Vulkan and temporal upscaling work.
- **Thealexbarney** — LibAtrac9.
- **ocornut** — Dear ImGui.
- **Community patch authors and contributors** — Game compatibility, performance, and testing.

This repository retains the original project's license and third-party license notices. See `LICENSE` and the `licenses/` directory for details.

Bloodborne is a trademark and property of its respective rights holders. This is an independent, unofficial community development project and is not affiliated with Sony Interactive Entertainment or FromSoftware.

---

<p align="center">

**THE HUNT CONTINUES ON WINDOWS.**

</p>