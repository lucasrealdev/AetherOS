---
name: qemu-uefi-debug
description: Build, boot, and debug AetherOS in QEMU with OVMF (UEFI) for x86_64, including serial console capture and triple-fault diagnostics.
---

# QEMU + UEFI Debug Workflow

## Standard Test Command (`x86_64`)
When testing boot and kernel initialization, run QEMU with OVMF UEFI firmware and serial output redirected to stdout:

```bash
qemu-system-x86_64 \
  -machine q35,accel=kvm:tcg \
  -cpu qemu64,+rdrand,+sse4.2 \
  -m 512M \
  -smp 2 \
  -drive if=pflash,format=raw,readonly=on,file=/usr/share/OVMF/OVMF_CODE.fd \
  -drive format=raw,file=fat:rw:build/esp \
  -serial stdio \
  -no-reboot \
  -no-shutdown
```

## Debugging Protocol
- **Triple Faults:** Add `-d int,cpu_reset` to QEMU flags to inspect the exact exception vector (`#PF` Page Fault, `#GP` General Protection Fault, `#UD` Invalid Opcode) and faulting `RIP`/`CR2` address.
- **Page Table Bugs:** Verify `CR3` physical address alignment (4 KiB), `PRESENT | WRITABLE` flags, and higher-half kernel mapping before jumping from Zig UEFI bootloader to Rust kernel.
- **Serial First:** Always validate output over `COM1` (`0x3F8`) serial port before debugging GOP framebuffer graphics.
