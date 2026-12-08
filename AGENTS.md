# AGENTS.md — AetherOS Engineering & Critical Thinking Protocol

## 1. Project Identity & North Star
**AetherOS** (provisional codename) is an experimental, next-generation operating system built **100% from scratch** (zero Linux, BSD, or Windows code).
- **Target Hardware:** Modern hardware only (UEFI-only, NVMe, xHCI, multi-core CPUs, modern GPUs). **Strictly forbid legacy compatibility hacks** (no BIOS/CSM, no 32-bit support, no spinning HDD schedulers, no central registry).
- **Current Target (Milestone 1):** `x86_64` via modern UEFI, architected behind a strict Zig Hardware Abstraction Layer (`hal/arch/`) so `aarch64` (ARM64) and `riscv64` (RISC-V) can be added cleanly later without touching the Rust kernel.
- **Language Policy:**
  - All source code, identifiers, comments, commit messages, ADRs, and primary docs (`README.md`, `ARCHITECTURE.md`) MUST be written in **English**.
  - Whenever updating `README.md`, keep `README.pt-BR.md` synchronized.
  - When conversing with the repository owner (Lucas), respond in **Brazilian Portuguese** unless asked otherwise.

## 2. Architectural Non-Negotiables
1. **Hybrid Microkernel Stack:**
   - **Bootloader & HAL (`boot/`, `hal/`):** Written in **Zig** (+ minimal inline Assembly `<1%`). Handles UEFI handoff, page tables, interrupts, MMIO, and CPU registers.
   - **Microkernel & Core IPC (`kernel/`):** Written in **Rust (`#![no_std]`, `#![no_main]`)**. Handles virtual memory management, capability tokens, tickless event-driven scheduling, and Zero-Copy IPC.
2. **Zero-Copy by Design:** Never copy buffers across privilege boundaries when shared physical pages / DMA mappings can be passed via capability handles.
3. **Tickless & Event-Driven:** No periodic timer ticks waking idle cores. React to hardware interrupts and hardware P-state queues.
4. **Immutable & Self-Healing Vision:** Kernel and base system are read-only, verified via BLAKE3 hashes on read + local Reed-Solomon parity.
5. **AI-Native IPC (MCP Ready):** System services expose structured, capability-scoped semantic endpoints (Model Context Protocol style) rather than screen-scraping or root daemons.
6. **Drivers in User Space:** Hardware drivers (NVMe, GPU/Vulkan, Network) belong in isolated user-space processes—never inside the Rust microkernel.

## 3. Mandatory Adversarial Self-Critique Protocol
**CRITICAL RULE:** Before writing or modifying any architectural component, memory layout, ABI struct, or driver interface, the AI agent MUST stop and output a brief **"Engineering Audit"** containing:
1. **Decision Questioning:** Why is this the right approach? Could a simpler design achieve 90% of the benefit with 10% of the complexity?
2. **Alternatives Considered:** At least 2 concrete technical alternatives and why they were rejected.
3. **Risks, Edge Cases & Hardware Quirks:** Potential race conditions, cache coherency issues, UEFI/ACPI firmware bugs on real hardware, or portability traps for future ARM64/RISC-V support.
4. **Verification Plan:** How this exact piece will be tested in QEMU (`OVMF`) and validated against regressions.

Never blindly agree with a flawed premise—if a request introduces legacy bloat, breaks `hal/arch/` isolation, or creates unsafe memory aliasing, push back directly and propose a cleaner alternative.
