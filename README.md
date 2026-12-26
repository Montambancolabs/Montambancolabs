# Montambanco Labs

100% free-range, server farm-to-table.  
AI runs the show, pay no attention to the man behind the curtain.

A one-man build with zero commercial value—just an everyday old man who sat down with an inadequate laptop over a holiday weekend and built a real OS. Built with Grok, because I've tried the rest and they're not the best.

---

### Monte Horus OS
A standalone, non-POSIX `x86_64` graphical operating system built from scratch by an autonomous multi-agent team. Not a Linux distro. Not a wrapper. Not a Unix clone.

**Architecture**
- **Kernel & Boot:** Custom `x86_64` kernel (C & Assembly) with its own scheduler and system ABI
- **Executables & Dynamic Linker:** Native `MEXE` and `Horus ELF64` binaries loaded through a custom dynamic linker (`ld-horus.so`) with native userland libraries (`libhc.so`, `libhorus.so`) and strict TLS bounds checks
- **Memory Hardening:** Enforced `W^X` protection, hardened `mmap`/`mprotect`/`munmap`/`sbrk` boundaries guarding framebuffer and shared-memory windows, and load-time rejection of foreign Linux, Windows, or malformed images
- **Filesystem & Drivers:** Custom `MOSFS v2` filesystem over modern VirtIO 1.0 PCI block storage, verified through 200-cycle hard power-cut crash tests
- **Network Posture:** Default-off networking with an explicit opt-in NIC path and zero exposed host ports
- **Graphical Userland:** Native window manager and built-in desktop suite (Terminal, Files, Editor, Settings, Find, and persistent clipboard service)

### How We Ship
One rule: **no agent grades its own homework.**

- One builds.
- One inspects.
- One audits the kernel.
- One manages the team.
- One human pushed the start button and stayed out of the way.

Nothing ships below **0 blockers · 0 bugs · 0 deferrals**.

---

*Private repos for now. Receipts coming soon.* · [Instagram](https://www.instagram.com/montambanco.labs/)
