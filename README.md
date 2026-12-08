# AetherOS *(Provisional Codename)*

> **A next-generation, zero-legacy operating system built from scratch in Rust and Zig — designed for modern hardware, capability security, Zero-Copy I/O, and native AI orchestration (MCP).**

[![Status](https://img.shields.io/badge/Status-Milestone%201%20(Early%20Boot%20%26%20HAL)-blue)]()
[![Languages](https://img.shields.io/badge/Stack-Rust%20%7C%20Zig%20%7C%20Vulkan-orange)]()
[![Target](https://img.shields.io/badge/Target-x86__64%20UEFI%20(ARM64%20%26%20RISC--V%20Ready)-green)]()

---

## Why Build a New OS From Scratch?

Mainstream operating systems carry over 30 years of legacy baggage—designed for spinning hard drives, single-core CPUs, and monolithic kernels where a single buggy driver can crash the entire machine.

**AetherOS** starts with a clean slate, targeting modern hardware only (UEFI, NVMe, multi-core CPUs, modern GPUs) to combine:
- **Linux-grade speed & freedom** (Zero-Copy data paths, tickless event-driven scheduling).
- **macOS-grade fluidity & security** (immutable base system, smartphone-style capability permissions, GPU-first rendering).
- **AI-Native architecture** (built-in Model Context Protocol bus with temporary, scoped permissions—without bloated background assistants).

---

## Core Architectural Pillars

1. **Hybrid Microkernel (`Rust` + `Zig`):**
   - **Boot & HAL in Zig:** Isolates hardware specifics (`hal/arch/x86_64`, ready for `aarch64` and `riscv64`).
   - **Microkernel in Rust (`#![no_std]`):** Memory-safe by design. All hardware drivers run isolated in **User Space**—no more Blue Screens from third-party drivers.
2. **Tickless & Zero-Copy Performance:**
   - **100% Event-Driven:** No periodic timer ticks waking idle cores; sub-millisecond hardware P-state reaction for stutter-free gaming and low power draw.
   - **Zero-Copy Buffers:** NVMe storage, RAM, network cards, and GPU share physical memory pages via capability handles instead of copying data multiple times.
3. **Immutable & Self-Healing System:**
   - Read-only signed core (~300–600 MB RAM idle footprint) with 1.5s snapshot rollbacks.
   - **On-Read Integrity:** BLAKE3 hash verification on system reads + local Reed-Solomon parity to repair corrupted sectors offline.
4. **Native Semantic Bus (MCP) & Capability Security:**
   - Apps start in an isolated sandbox with zero privileges.
   - Any local or cloud AI agent can automate workflows through structured system endpoints using **30-second scoped capability tokens** and human confirmation.
5. **Vulkan-First Compositor & Modular Compatibility:**
   - Direct GPU scene-graph compositor (smooth 120/240 FPS even on integrated GPUs, structurally ready for OpenXR VR/AR).
   - Native focus on modern engines (`Vulkan`, `WebGPU`, `Chromium/Servo`), with legacy `.exe` support isolated as an optional, removable `JIT + Cache` + `DXVK` plugin.

---

## Roadmap

- [ ] **Milestone 1 (Current):** Zig UEFI bootloader + `x86_64` HAL + Rust `#![no_std]` microkernel booting in QEMU (`OVMF`) with serial output, physical memory manager, interrupts, and framebuffer console.
- [ ] **Milestone 2:** Multi-core (SMP) tickless scheduler, Zero-Copy IPC, Capability tokens, and `aarch64` / `riscv64` HAL interface validation.
- [ ] **Milestone 3:** User-space PCIe/NVMe driver, self-healing filesystem (BLAKE3 + Reed-Solomon), and fast snapshot rollback.
- [ ] **Milestone 4:** Native MCP system bus + Vulkan compositor + basic window manager.

---

## Contributing & AI-Assisted Development

This project is built openly with strong architectural documentation (`ARCHITECTURE.md` and `AGENTS.md`) so both human contributors and AI coding agents maintain strict code quality, memory safety, and zero legacy bloat.

*Read this in Portuguese: [README.pt-BR.md](README.pt-BR.md)*
