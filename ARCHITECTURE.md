# AetherOS Architecture Blueprint

## Vision
Build a lightweight (~300–600 MB idle RAM), ultra-responsive, capability-secure, AI-native operating system from scratch for modern multi-core hardware—combining macOS-grade UI fluidity, Linux-grade freedom/I/O performance, and modular compatibility for external apps without polluting the core.

## Layered Architecture

| Layer | Language / Tech | Responsibility | Key Constraint |
| :--- | :--- | :--- | :--- |
| **0. Firmware & Boot** | Zig (`x86_64-uefi`) | UEFI boot, GOP framebuffer, ACPI/MADT discovery, initial page tables, `BootInfo` handoff. | Zero legacy BIOS/MBR code. |
| **1. HAL (Hardware Abstraction)** | Zig (`hal/arch/*`) + ~1% Asm | CPU control registers, APIC/GIC/PLIC interrupts, MMU page table manipulation, PCIe enumeration. | Kernel in Rust NEVER imports `arch`-specific instructions directly. |
| **2. Microkernel Core** | Rust (`#![no_std]`) | Physical/Virtual memory allocator, Capability table, Tickless scheduler (<0.5ms reaction), Zero-Copy IPC. | No drivers, no filesystem, no network stack in Kernel Mode. |
| **3. System Services (User Space)** | Rust | NVMe storage driver, BLAKE3 + Reed-Solomon self-healing FS, WireGuard-style P2P mesh net, thermal/PWM bus. | Crash-isolated; auto-restarted in milliseconds without reboot. |
| **4. Semantic IPC / Native MCP** | Rust | Structured system bus allowing local or cloud AI agents to automate tasks via short-lived session capabilities. | Human confirmation required for destructive actions; zero background bloat. |
| **5. Compositor & UI** | Rust + Vulkan | Scene-graph GPU compositor (120/240 FPS even on iGPUs), native vector UI toolkit + DMA-BUF surfaces for external apps. | Built on 3D Vulkan primitives (OpenXR VR/AR ready in the future). |
| **6. Modular Compatibility** | Optional Plugin | Modern runtimes first (`WebGPU`, `Vulkan`, `Chromium/Servo`). Optional `JIT + Cache` + `DXVK` plugin for `.exe`. | Completely removable; zero registry or kernel hooks. |

## Roadmap

- [ ] **Milestone 1 (Foundation — Current):** Zig UEFI bootloader + `x86_64` HAL + Rust `#![no_std]` microkernel booting in QEMU (`OVMF`), serial logging, physical frame allocator, GDT/IDT/APIC interrupts, and initial framebuffer console.
- [ ] **Milestone 2 (Core Microkernel & IPC):** Multi-core (SMP) tickless scheduler, Zero-Copy shared memory IPC, Capability security tokens, and clean `hal/arch/aarch64` + `riscv64` interface validation.
- [ ] **Milestone 3 (User-Space Drivers & Self-Healing Storage):** PCIe + NVMe user-space driver, native filesystem with BLAKE3 on-read verification and Reed-Solomon parity, plus fast immutable snapshot rollback.
- [ ] **Milestone 4 (Semantic MCP Bus & Vulkan Compositor):** Structured MCP system bus with 30-second scoped capability keys + hardware-accelerated Vulkan compositor and basic window manager.
