---
name: os-architecture-critic
description: Deep architectural review, trade-off analysis, and hardware quirk audit for AetherOS before writing complex kernel, HAL, IPC, or graphics code.
---

# OS Architecture Critic Skill

Use this skill whenever designing a new subsystem, reviewing a pull request, or evaluating whether a "dream OS" feature is practical for Milestone 1–4.

## Audit Checklist
1. **Monolithic Leak Check:** Does this put something in the Rust kernel that belongs in a user-space server? (Drivers, filesystems, parsers, and network stacks MUST stay in user space).
2. **Portability Check:** If we compile for `aarch64` or `riscv64` tomorrow, does this Rust code break? If yes, move the hardware detail to `hal/arch/x86_64/`.
3. **Real Hardware vs. QEMU Trap:** Identify where QEMU is too forgiving (e.g., uninitialized memory zeroed by QEMU, missing `volatile` on MMIO, overly optimistic ACPI/UEFI assumptions, NVMe queue timeouts on real SSDs).
4. **Complexity vs. Value:** Propose a pragmatic MVP version first (e.g., fast 1.5s immutable reboot before live kernel hot-swap; simple 2D/3D Vulkan quads before complex spatial shaders).
5. **Security / Capability Check:** Can a malicious user-space process forge a pointer, exhaust kernel heap, or trigger a denial-of-service through this API?
