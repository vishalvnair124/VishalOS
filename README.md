# VishalOS ("Limitless") & V-Lang (`.vl`)

> **One Kernel. One Systems Language. Zero Legacy Bottlenecks.**  
> A from-scratch, capability-based exokernel/microkernel operating system and bare-metal programming language built to scale from microcontrollers, cameras, and rocket avionics to smartphones, everyday desktops, autonomous AI agents, and multi-GPU AI supercomputers.

---

## Table of Contents
1. [Core Philosophy & Why VishalOS Exists](#1-core-philosophy--why-vishalos-exists)
2. [Who VishalOS Is Built For (Multi-Persona Architecture)](#2-who-vishalos-is-built-for-multi-persona-architecture)
3. [System Architecture](#3-system-architecture)
4. [V-Lang (`.vl`) — Custom Systems Programming Language](#4-v-lang-vl--custom-systems-programming-language)
5. [Zero-Copy Kernel & Capability Security Model](#5-zero-copy-kernel--capability-security-model)
6. [Privacy by Default & Universal App Experience](#6-privacy-by-default--universal-app-experience)
7. [Native GPU, CUDA & AI Compute Stack](#7-native-gpu-cuda--ai-compute-stack)
8. [Hardware Scaling Profiles (Rocket to Data Center)](#8-hardware-scaling-profiles-rocket-to-data-center)
9. [Monorepo Folder Structure](#9-monorepo-folder-structure)
10. [Required Toolchain & Development Environment](#10-required-toolchain--development-environment)
11. [Detailed Engineering Roadmap & Milestones](#11-detailed-engineering-roadmap--milestones)

---

## 1. Core Philosophy & Why VishalOS Exists

Traditional operating systems (Linux, Windows, RTOS) force modern hardware through decades-old abstractions—paying heavy CPU penalties for context switches, kernel-to-user buffer copies (`read`/`write`), and monolithic driver vulnerabilities. **VishalOS is not a Linux or Ubuntu clone.** It is engineered from the ground up around four sovereign principles:

* **Zero-Copy Everything (`VRing`):** Shared lock-free ring buffers let applications, drivers, camera sensors, NVMe drives, and GPUs exchange data directly in physical memory without kernel copy overhead.
* **Capability-Based Security (`CapID`):** No `root` user and no ambient filesystem access. Every hardware and software resource (RAM frame, PCIe BAR, IRQ, file, camera sensor) is guarded by an unforgeable 64-bit capability token.
* **Compile-Time Hardware Scaling:** A single kernel codebase compiles down to a static, deterministic real-time profile (`< 256 KB` RAM) for embedded microcontrollers and rockets, or scales up to huge-page, NUMA-pinned multi-GPU AI server clusters.
* **Sovereign End-to-End Stack:** Built with **V-Lang (`.vl`)**, giving full control from inline assembly and MMIO hardware registers up to GPU compute kernels and adaptive UI compositors.

---

## 2. Who VishalOS Is Built For (Multi-Persona Architecture)

VishalOS presents a tailored interface, security boundary, and execution model to four distinct user groups on top of the exact same core kernel:

| User Persona | Primary Interface | Security & Isolation Model | Key Performance Advantage |
| :--- | :--- | :--- | :--- |
| **Everyday Users** | Adaptive UI (Watch, Phone, TV, Laptop) | Per-app revocable `CapID` permissions; virtual sandboxes | Instant boot, long battery life, runs `.exe`, `.apk`, `.hap`, and Linux apps seamlessly |
| **Autonomous AI Agents** | `VAgent-IPC` semantic intent bus | Time-bound, least-privilege `CapID` sandboxes | Direct memory interaction with apps and local models without UI pixel scraping |
| **AI & ML Developers** | V-Lang `@kernel` + CLI / Cluster Mesh | Hardware IOMMU & GPU queue isolation | Direct NVMe-to-VRAM DMA, zero syscall tax, unified CPU+GPU language |
| **Embedded & Avionics Engineers** | Compile-time static profile + `@mmio` HAL | Static compile-time capability baking | Microsecond hard real-time determinism for rockets, cameras, and robotics |

---

## 3. System Architecture

```text
+-------------------------------------------------------------------------+
|                        USERSPACE & APP ECOSYSTEM                        |
|  +---------------+  +---------------+  +------------+  +-------------+  |
|  | Native Vishal |  |  VAgent-IPC   |  | AI Runtime |  | Compat RTs  |  |
|  | Apps (.vapp)  |  | (AI Agents)   |  | (GPU/NPU)  |  | ELF/EXE/APK |  |
|  +-------+-------+  +-------+-------+  +------+-----+  +------+------+  |
+----------|------------------|-----------------|---------------|---------+
           |                  |                 |               |
           +------------------+--------+--------+---------------+
                                       |
                    [ VRing Zero-Copy Shared Memory IPC ]
                    [   Unforgeable 64-bit CapIDs       ]
                                       |
+--------------------------------------v----------------------------------+
|                         VISHALKERNEL (CORE)                             |
|  +-----------------+  +--------------------+  +----------------------+  |
|  | Dual Scheduler  |  | Capability Engine  |  | Memory & DMA Manager |  |
|  | (Hard-RT/NUMA)  |  | (CNode Tables)     |  | (PMM, VMM, @dma)     |  |
|  +-----------------+  +--------------------+  +----------------------+  |
|  +-------------------------------------------------------------------+  |
|  |     Hardware Abstraction Layer (HAL): x86_64 | ARM64 | RISC-V     |  |
|  +-------------------------------------------------------------------+  |
+-------------------------------------------------------------------------+
                                       |
+--------------------------------------v----------------------------------+
|  HARDWARE: Microcontrollers | Cameras | Phones | Laptops | GPU Servers  |
+-------------------------------------------------------------------------+
```

---

## 4. V-Lang (`.vl`) — Custom Systems Programming Language

**V-Lang** is a bare-metal, zero-garbage-collection systems programming language created specifically to build VishalKernel, hardware drivers, and GPU compute kernels in one unified syntax without C's undefined behavior or heavy compile times.

### Core Language Features
* **Hardware-Exact Types:** Arbitrary bit-width integers (`u1`, `u4`, `u12`, `u64`, `usize`) and explicit endian types (`be32`, `le64`) so network packets and PCIe registers require zero manual bit-shifting.
* **Explicit Memory Regions & Ownership:** Every pointer carries a compile-time region tag (`@stack`, `@dma`, `@mmio`, `@arena(pool)`). The compiler guarantees at compile time that a `@stack` pointer never leaks into a `@dma` hardware ring.
* **Bit-Accurate Structs (`@packed`):** Zero compiler padding and deterministic bitfield layout for CPU page tables and hardware descriptors.
* **Compile-Time Execution (`comptime`):** Generates interrupt vector tables, syscall dispatch tables, and hardware configurations at compile time rather than at boot.
* **Unified CPU + GPU Codegen:** Powered by **LLVM**, compiling `.vl` code directly to `x86_64`, `ARM64`, `RISC-V`, and `NVPTX`/`SPIR-V`.

### Example: Hardware MMIO UART Driver in `.vl`
```rust
@packed(size = 4)
struct UartControl {
    enable: u1,
    tx_irq: u1,
    rx_irq: u1,
    _reserved: u5,
    baud_div: u16,
    _pad: u8,
}

fn init_uart(base_addr: usize) -> void {
    let ctrl: *mmio UartControl = @ptr(base_addr + 0x04);
    ctrl.enable = 1;
    ctrl.tx_irq = 0;
    ctrl.baud_div = 115200;

    // Native inline assembly with explicit memory barrier
    asm volatile ("dsb sy" ::: "memory");
}
```

---

## 5. Zero-Copy Kernel & Capability Security Model

### 1. Capability-Based Security (`CNode`)
* Every kernel object—a physical RAM frame, a PCIe BAR, an IRQ line, a CPU thread, or an IPC endpoint—is referenced by an unforgeable **64-bit Capability Handle (`CapID`)** stored in a per-process **Capability Table (`CNode`)**.
* A process cannot even name a hardware device or file unless its parent explicitly grants it the `CapID` with specific rights (`READ`, `WRITE`, `MAP`, `GRANT`).
* On embedded/rocket profiles, capabilities are baked statically at compile time with zero runtime overhead.

### 2. Universal Zero-Copy Ring Buffer (`VRing`)
Every I/O path uses the exact same **lock-free Single-Producer Single-Consumer (SPSC) ring buffer** mapped into shared physical memory pages:
* **Submission Queue (`SQ`):** Producer writes a descriptor pointing to a pre-registered physical buffer (`BufID`) and increments `sq_tail` using an atomic release store.
* **Completion Queue (`CQ`):** Consumer (driver or hardware DMA) processes the buffer in place and writes status to `cq_head`.
* **Polling Mode (Zero Syscalls):** Under heavy AI or server load, VishalKernel pins dedicated polling threads so thousands of I/O operations complete per microsecond without a single context switch or `syscall` trap.

### 3. Dual-Mode Hybrid Scheduler
* **Deterministic Hard Real-Time Mode (Rockets, Cameras, Robotics):** Priority-ceiling scheduling with static memory allocation—guaranteeing microsecond-level interrupt latency with zero dynamic page faults.
* **Throughput / NUMA-Aware Mode (AI & Servers):** Lock-free work-stealing queues pinned to specific CPU cores and NUMA nodes so threads never migrate away from local RAM or PCIe GPUs.

---

## 6. Privacy by Default & Universal App Experience

### Universal App Loader (`vloader`)
Everyday users launch any application package without configuring virtual machines or dual-booting. `vloader` inspects the binary header and routes execution automatically:

| Package Format | Origin Ecosystem | How VishalOS Executes It |
| :--- | :--- | :--- |
| **`.vapp` / Native ELF** | Native VishalOS | Runs directly on VishalKernel via `VRing` IPC and native Vulkan/DRM compositor. |
| **`.elf` / AppImage** | Linux | Executed through a lightweight **POSIX Syscall Translation Layer**. |
| **`.exe` / `.msi`** | Windows | Executed inside an isolated **Win32/DirectX-to-Vulkan runtime** (Wine/Proton architecture). |
| **`.apk` / `.aab`** | Android | Executed inside a lightweight **AOSP Userspace Container** sharing display, audio, and GPU acceleration directly. |
| **`.hap`** | Huawei / HarmonyOS | Android-compatible `.hap` packages route to the AOSP runtime; pure ArkTS `.hap` packages route to an **OpenHarmony ArkRuntime** container. |

### Hardware-Enforced Privacy by Default
* **Zero Ambient Access:** Newly installed apps start with zero capabilities—no access to user directories, camera, microphone, contacts, or network unless granted an explicit `CapID`.
* **Virtual Sandbox Filesystem:** Apps scanning `C:\Users\`, `/home/`, or `/sdcard/` see an empty isolated sandbox. Selecting a file via the system file picker mints a **single-file, read-only `CapID`** for that exact file.
* **Sensor Kill-Switches & Synthetic Feeds:** Camera, mic, and GPS registers are controlled by trusted system brokers. Revoking access immediately unmaps the shared `VRing` or feeds synthetic blank frames/silence so apps receive zero real data without crashing.
* **Ephemeral Clipboard & Ghost Mode:** Clipboard access requires an explicit paste gesture. Users can launch any untrusted app or browser session in RAM-only **Ghost Mode**, wiping all state on window close.

---

## 7. Native GPU, CUDA & AI Compute Stack

* **Direct PCIe & IOMMU Isolation:** VishalKernel maps GPU Base Address Registers (`BAR0` control registers and `BAR1` VRAM aperture) directly into `ai_runtime` as `@mmio` capabilities and configures `VT-d` / `AMD-Vi` / `SMMU` so GPUs DMA tensors straight from NVMe drives or RDMA NICs into VRAM (**GPUDirect Storage equivalent**).
* **Low-Latency Doorbell Dispatch:** Userspace AI runtimes write compute command packets directly into GPU hardware ring buffers (~1–2 µs dispatch latency).
* **CUDA / PTX & Open Accelerator Support:**
  * Native `@kernel` functions in V-Lang compile directly to **NVPTX** (NVIDIA), **AMDGCN** (AMD), or **SPIR-V** (Intel/Mobile NPUs).
  * An OS-independent **Driver ABI Shim** allows official proprietary GPU compute runtimes (`libcudart`, `cuBLAS`) to bind cleanly to VishalKernel memory and interrupt primitives.
* **First-Class AI Agent Bus (`VAgent-IPC`):** Autonomous AI agents interact with apps via structured semantic intents over `VRing` inside time-bound, least-privilege `CapID` sandboxes—eliminating fragile UI scraping and preventing prompt-injection privilege escalation.

---

## 8. Hardware Scaling Profiles (Rocket to Data Center)

| Target Domain | Memory & CPU Profile | Kernel Configuration (`profiles/*.toml`) |
| :--- | :--- | :--- |
| **Rocket / Avionics / Camera** | ARM Cortex-R / RISC-V, 256 KB – 64 MB RAM | Single address space (MPU protection), deterministic static scheduler, direct SPI/I2C/MIPI-CSI DMA, zero dynamic allocation. |
| **Smartwatch / Embedded IoT** | ARM Cortex-M/A, 32 MB – 512 MB RAM | Ultra-light tickless kernel, aggressive deep-sleep power states, BLE/Wi-Fi offload stack. |
| **Smartphone / Laptop / TV** | ARM64 / x86_64, 4 GB – 64 GB RAM | Full MMU virtual memory isolation, native Vulkan/DRM GPU compositor, adaptive UI shell, `vloader` app sandboxes. |
| **AI Supercomputer / Server** | Multi-socket EPYC / Xeon / Grace, 256 GB – 8 TB RAM | Huge-page (`2 MB` / `1 GB`) flat memory mapping, zero-copy RDMA networking, direct PCIe GPU/TPU polling queues. |

---

## 9. Monorepo Folder Structure

```text
vishalos/
├── compiler/                   # V-Lang (.vl) Compiler Toolchain
│   ├── lexer/                  # Tokenizer for .vl source files
│   ├── parser/                 # AST builder (@packed, @mmio, region tags)
│   ├── sema/                   # Type checker & region/lifetime verifier
│   ├── codegen_llvm/           # LLVM IR emitter (x86_64, ARM64, RISC-V, NVPTX)
│   └── std_baremetal/          # Zero-dependency core types (u1..u64, slices)
│
├── kernel/                     # VishalKernel Core (Written in V-Lang)
│   ├── arch/                   # Hardware Abstraction Layer (HAL)
│   │   ├── x86_64/             # GDT, IDT, APIC, 4-level paging, syscall entry
│   │   ├── arm64/              # Exception vectors, GIC, MMU, PSCI
│   │   └── riscv64/            # Trap handlers, Sv39/Sv48 paging, PLIC
│   ├── boot/                   # Limine protocol handoff & memory map parser
│   ├── mm/                     # Physical frame allocator, VMM, DMA & slab pools
│   ├── sched/                  # Dual-mode scheduler (Real-Time + NUMA throughput)
│   ├── cap/                    # Capability tables (CNode) & permission checks
│   ├── ipc/                    # Zero-copy lock-free VRing shared memory engine
│   └── drivers/                # Core bus drivers (PCIe, IOMMU, UART, NVMe, GPU BAR)
│
├── profiles/                   # Compile-time target configurations
│   ├── rocket_rt.toml          # Static memory, MPU-only, hard real-time scheduler
│   ├── embedded_watch.toml     # Tickless low-power ARM/RISC-V, <64MB RAM
│   ├── phone_desktop.toml      # Full MMU, Vulkan compositor, app sandboxes
│   └── ai_server.toml          # Huge pages, NUMA pinning, PCIe GPU/RDMA polling
│
├── userspace/                  # Native VishalSys Services (Written in V-Lang)
│   ├── init/                   # Root capability manager (spawns system services)
│   ├── shell/                  # Minimal CLI diagnostic shell
│   ├── compositor/             # Adaptive UI engine (Watch / Phone / TV / Desktop)
│   ├── ai_runtime/             # Direct GPU doorbell dispatcher & PTX loader
│   ├── agent_bus/              # VAgent-IPC semantic intent router for AI agents
│   └── compat/                 # Sandboxed POSIX/Linux, Wine, & AOSP/HAP bridges
│
├── scripts/                    # ISO creation, QEMU launch, and GDB debug scripts
└── build.just                  # Master build pipeline (Compiler -> Kernel -> ISO)
```

---

## 10. Required Toolchain & Development Environment

Install the following tools on your Linux or WSL2 build environment before starting Phase 1:

* **Compiler Backend:** `llvm` (18+), `clang`, `lld`
* **Assembler & Binary Inspection:** `nasm`, `binutils` (`objdump`, `readelf`, `nm`)
* **Bootloader & ISO Tools:** `limine`, `xorriso`
* **Emulation & Debugging:** `qemu-system-x86_64`, `qemu-system-aarch64`, `qemu-system-riscv64`, `gdb-multiarch`
* **Build Orchestration:** `just` or `cmake`

---

## 11. Detailed Engineering Roadmap & Milestones

*Timelines below assume solo, focused development (~15–20 hours/week). Full-time engineering cuts durations roughly in half.*

### Phase 1: Minimum Viable V-Lang Compiler (`~4 – 6 weeks`)
* **Goal:** Compile a freestanding `.vl` file into a raw 64-bit ELF object file with zero standard library dependencies.
* **Deliverables:**
  1. Lexer and parser supporting functions, structs, pointers, `if`/`while`, arbitrary-width integers (`u1`–`u64`), and `asm volatile`.
  2. Type checker, compile-time memory region verifier (`@stack`, `@dma`, `@mmio`), and LLVM IR emitter targeting `x86_64-unknown-none-elf`.
  3. `@packed` struct layout enforcement.
* **Verification:** Compile a bare-metal test `.vl` file with `vlc` and verify clean freestanding machine code via `objdump -d`.

### Phase 2: VishalKernel Boot, Memory & Interrupts (`~6 – 8 weeks`)
* **Goal:** Boot VishalKernel via Limine in QEMU, manage physical/virtual RAM, and handle CPU faults cleanly.
* **Deliverables:**
  1. Higher-half linker script (`0xFFFFFFFF80000000`) and serial UART driver (`0x3F8`) printing boot logs.
  2. GDT, IDT, CPU exception handlers (Page Fault, Double Fault), and APIC hardware timer interrupts.
  3. Bitmap Physical Memory Manager (PMM), 4-level Virtual Memory Manager (VMM), and contiguous `@dma` allocator.
* **Verification:** Trigger an intentional page fault in QEMU and confirm VishalKernel catches it, prints the faulting virtual address over serial, and halts cleanly.

### Phase 3: Capability Security, Dual Scheduler & VRing IPC (`~8 – 10 weeks`)
* **Goal:** Run isolated processes communicating at zero-copy speed without traditional syscalls.
* **Deliverables:**
  1. 64-bit `CNode` capability engine governing RAM regions, IRQs, and I/O ports.
  2. Dual-mode scheduler (Hard Real-Time priority-ceiling + NUMA lock-free queues).
  3. Lock-free SPSC `VRing` shared-memory engine (`SQ`/`CQ`) with dedicated polling mode.
* **Verification:** Spawn two isolated Ring 3 processes in QEMU passing 1,000,000 messages/sec over `VRing` with zero kernel buffer copies.

### Phase 4: PCIe Bus, NVMe Storage & Multi-Architecture HAL (`~8 – 12 weeks`)
* **Goal:** Read/write real NVMe drives and port the kernel HAL to `ARM64` and `RISC-V`.
* **Deliverables:**
  1. Native PCIe configuration space enumerator and IOMMU isolation setup.
  2. Userspace NVMe driver mapping hardware submission/completion queues directly via `VRing`.
  3. Port `kernel/arch/` to `arm64` and `riscv64` and validate compile-time `.toml` profiles (`rocket_rt.toml` vs. `ai_server.toml`).
* **Verification:** Boot the same VishalKernel codebase on both `qemu-system-x86_64` and `qemu-system-aarch64` and read a file from an emulated NVMe drive.

### Phase 5: Native GPU/AI Compute, Adaptive UI & Universal Apps (`~12 – 16+ weeks`)
* **Goal:** Execute GPU compute workloads directly over PCIe, render the adaptive compositor, and launch multi-ecosystem apps.
* **Deliverables:**
  1. Map GPU PCIe BARs into `ai_runtime` and emit NVPTX/SPIR-V compute kernels from V-Lang `@kernel` functions.
  2. Implement `VAgent-IPC` semantic intent router with time-bound capability sandboxes.
  3. Vulkan/DRM display pipeline powering the adaptive compositor (`Watch` / `Phone` / `TV` / `Desktop`).
  4. `vloader` binary router and isolated `compat/` runtimes for Linux ELF, Windows `.exe`, and Android/HarmonyOS `.apk`/`.hap` packages.
* **Verification:** Dispatch a compute kernel to a passthrough GPU or Vulkan compute emulator from `ai_runtime` and render live telemetry on the adaptive compositor.

---

## License

TBD — Sovereign Architecture by Vishal.
