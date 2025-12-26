# Bochs CPU Emulator Library Extraction Analysis

## Executive Summary

Extracting the Bochs CPU emulator into a standalone library for use in Binary Ninja is **moderately difficult** but achievable. The main challenges are:

1. **Tight coupling** between CPU, memory, and I/O subsystems
2. **Global state** dependencies (timers, logging, configuration)
3. **Compile-time configuration** via preprocessor macros
4. **setjmp/longjmp exception handling** mechanism

The good news: Bochs already has clean abstraction points that can be leveraged, and the instrumentation framework provides a template for callback-based integration.

---

## Architecture Overview

### Core Components

```
┌─────────────────────────────────────────────────────────────┐
│                      Bochs Emulator                         │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌──────────────┐  ┌────────────────────┐ │
│  │  CPU Core   │  │    Memory    │  │      Devices       │ │
│  │  (cpu/)     │◄─┤  (memory/)   │◄─┤     (iodev/)       │ │
│  │             │  │              │  │                    │ │
│  │ - Decoder   │  │ - Physical   │  │ - PIC/APIC         │ │
│  │ - Executor  │  │ - Handlers   │  │ - PIT              │ │
│  │ - TLB/MMU   │  │ - ROM/RAM    │  │ - Keyboard         │ │
│  │ - FPU/SSE   │  │              │  │ - VGA, etc.        │ │
│  └─────────────┘  └──────────────┘  └────────────────────┘ │
│         │                │                    │            │
│         └────────────────┼────────────────────┘            │
│                          ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐│
│  │              PC System (pc_system.h)                    ││
│  │  - Timer management    - A20 line control               ││
│  │  - Interrupt control   - Reset handling                 ││
│  └─────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
```

### Key Files

| Component | Location | Description |
|-----------|----------|-------------|
| CPU Class | `cpu/cpu.h` (~6000 lines) | Main `BX_CPU_C` class with all registers, state, instruction handlers |
| CPU Loop | `cpu/cpu.cc` | Fetch-decode-execute loop (`cpu_loop()`) |
| Decoder | `cpu/decoder/` | Instruction decoding, opcode tables |
| Memory Access | `cpu/access.h`, `cpu/access*.cc` | Virtual/linear/physical memory access |
| Memory System | `memory/memory-bochs.h` | `BX_MEM_C` class, memory handlers |
| I/O Interface | `iodev/iodev.h` | Device registration, I/O port handlers |
| PC System | `pc_system.h` | Timer, interrupt, A20 management |
| Instrumentation | `instrument/` | Callback hooks for tracing/debugging |

---

## Dependency Analysis

### 1. Memory Subsystem Dependencies

The CPU accesses memory through multiple paths:

```cpp
// Virtual memory access (most common)
BX_CPU_C::read_virtual_byte(segment, offset)
  → agen_read(segment, offset, len)       // Address generation
  → read_linear_byte(segment, laddr)      // Linear address access
    → translate_linear()                   // TLB/paging
    → access_read_physical()              // Physical memory

// Physical memory (page walks, etc.)
BX_MEM_C::readPhysicalPage(cpu, paddr, len, data)
```

**Key coupling points:**
- `BX_MEM(0)` global memory instance
- Memory handlers for MMIO (`registerMemoryHandlers`)
- Direct host memory pointers for fast access (`getHostMemAddr`)

### 2. I/O Subsystem Dependencies

I/O instructions (`IN`, `OUT`) call directly into the device layer:

```cpp
// cpu/io.cc
BX_INP(addr, len)   → bx_devices.inp(addr, len)
BX_OUTP(addr, val)  → bx_devices.outp(addr, val, len)
```

**Key coupling points:**
- `bx_devices` global device manager
- I/O port handler registration
- Bulk I/O for repeat instructions

### 3. Timer/Interrupt Dependencies

The CPU relies on `bx_pc_system` for:

```cpp
BX_TICK1() / BX_TICKN(n)     // Timer advancement
BX_RAISE_INTR() / BX_CLEAR_INTR()  // Interrupt signaling
bx_pc_system.IAC()           // Interrupt acknowledge
```

### 4. Global State Dependencies

| Global | Purpose | Location |
|--------|---------|----------|
| `bx_cpu` / `bx_cpu_array` | CPU instances | `bochs.h` |
| `bx_mem` | Memory instance | `memory-bochs.h` |
| `bx_devices` | Device manager | `iodev/iodev.h` |
| `bx_pc_system` | System timers/interrupts | `pc_system.h` |
| `io`, `genlog` | Logging | `logio.h` |
| `bx_dbg` | Debug flags | `bochs.h` |

### 5. Exception Handling

Bochs uses `setjmp/longjmp` for exception handling:

```cpp
// cpu/cpu.h
static jmp_buf BX_CPU_C::jmp_buf_env;

// cpu/exception.cc
void BX_CPU_C::exception(unsigned vector, ...) {
  // ... setup exception state ...
  longjmp(jmp_buf_env, 1);  // Return to cpu_loop
}

// cpu/cpu.cc
void BX_CPU_C::cpu_loop() {
  if (setjmp(jmp_buf_env)) {
    // Exception occurred, handle it
  }
  // Normal execution
}
```

---

## Instrumentation Framework (Existing Abstraction)

Bochs has a built-in instrumentation framework that demonstrates how callbacks can be used:

```cpp
// instrument/stubs/instrument.h
void bx_instr_before_execution(unsigned cpu, bxInstruction_c *i);
void bx_instr_after_execution(unsigned cpu, bxInstruction_c *i);
void bx_instr_lin_access(unsigned cpu, bx_address lin, bx_address phy,
                          unsigned len, unsigned memtype, unsigned rw);
void bx_instr_interrupt(unsigned cpu, unsigned vector);
void bx_instr_exception(unsigned cpu, unsigned vector, unsigned error_code);
```

This is an excellent template for the library interface.

---

## Feasibility Assessment

### What Would Work Well

1. **Self-contained instruction execution**: The decoder and instruction handlers are well-isolated
2. **Register state**: All CPU state is in the `BX_CPU_C` class
3. **TLB/paging**: MMU is part of the CPU class
4. **FPU/SIMD**: Softfloat library and SSE/AVX implementations are CPU-internal
5. **Instrumentation hooks**: Existing callback points for tracing

### Challenges

| Challenge | Difficulty | Notes |
|-----------|------------|-------|
| Memory abstraction | Medium | Need to provide callbacks for memory access |
| I/O abstraction | Medium | Replace `bx_devices` with callback interface |
| Timer removal | Easy | Can be removed for synchronous execution |
| Interrupt injection | Easy | Modify `signal_event()` to be callable |
| Logging removal | Easy | Replace macros with stubs or callbacks |
| Configuration | Medium | Many `#if BX_*` compile-time options |
| Exception handling | Hard | setjmp/longjmp complicates C++ integration |

---

## Proposed Library Architecture

### Interface Design

```cpp
// bochs_cpu_lib.h

class BochsCPUCallbacks {
public:
    // Memory access callbacks
    virtual uint8_t read_byte(uint64_t phys_addr) = 0;
    virtual void write_byte(uint64_t phys_addr, uint8_t value) = 0;
    virtual void read_block(uint64_t phys_addr, void* data, size_t len) = 0;
    virtual void write_block(uint64_t phys_addr, const void* data, size_t len) = 0;

    // I/O port callbacks
    virtual uint32_t io_read(uint16_t port, unsigned len) = 0;
    virtual void io_write(uint16_t port, uint32_t value, unsigned len) = 0;

    // Interrupt/Exception callbacks
    virtual void on_exception(unsigned vector, unsigned error_code) = 0;
    virtual void on_interrupt(unsigned vector) = 0;

    // Instruction callbacks (optional, for tracing)
    virtual void before_execution(const BxInstruction* instr) {}
    virtual void after_execution(const BxInstruction* instr) {}
};

class BochsCPU {
public:
    BochsCPU(BochsCPUCallbacks* callbacks, const CPUConfig& config);

    // Execution control
    void reset();
    void step();                    // Execute one instruction
    void run(size_t max_insns);     // Execute multiple instructions

    // State access
    uint64_t get_reg(Register reg);
    void set_reg(Register reg, uint64_t value);
    CPUState get_state();
    void set_state(const CPUState& state);

    // Interrupt injection
    void raise_interrupt(unsigned vector);
    void raise_nmi();

    // Mode queries
    CPUMode get_mode();  // Real, Protected, Long64, etc.
};
```

### Implementation Approach

#### Phase 1: Minimal Changes (Weeks of effort)

1. Create a thin wrapper around `BX_CPU_C`
2. Replace memory macros with callback invocations
3. Replace I/O macros with callback invocations
4. Remove or stub timer/device dependencies
5. Provide simplified logging interface

#### Phase 2: Cleaner Abstraction (More significant refactoring)

1. Replace `setjmp/longjmp` with C++ exceptions or error codes
2. Create proper memory interface class
3. Remove global state dependencies
4. Make configuration runtime instead of compile-time

---

## Specific Changes Required

### 1. Memory Interface

Replace in `cpu/access*.cc`:

```cpp
// Current
BX_MEM(0)->readPhysicalPage(BX_CPU_THIS, paddr, len, data);

// Library version
callbacks->read_block(paddr, data, len);
```

### 2. I/O Interface

Replace in `cpu/io.cc`:

```cpp
// Current
Bit32u value = BX_INP(port, len);

// Library version
Bit32u value = callbacks->io_read(port, len);
```

### 3. Timer/Tick Interface

For single-stepping, simply remove tick calls:

```cpp
// Current
BX_TICK1();

// Library version (synchronous mode)
// Remove or make optional
```

### 4. Interrupt Interface

Add method to inject interrupts:

```cpp
void BochsCPU::raise_interrupt(unsigned vector) {
    cpu->signal_event(BX_EVENT_PENDING_INTR);
    // Set up interrupt state
}
```

### 5. Configuration

Create runtime configuration:

```cpp
struct CPUConfig {
    CPULevel level = CPU_LEVEL_6;  // 386, 486, P6, etc.
    bool support_x86_64 = true;
    bool support_fpu = true;
    bool support_sse = true;
    bool support_avx = false;
    // ... etc
};
```

---

## Effort Estimate

| Task | Effort | Notes |
|------|--------|-------|
| Create wrapper class | 2-3 days | Basic interface |
| Memory callbacks | 3-5 days | Replace all access paths |
| I/O callbacks | 1-2 days | Simpler than memory |
| Remove timer deps | 1 day | Just comment out |
| Logging abstraction | 1 day | Replace macros |
| Build system | 2-3 days | CMake, static library |
| Testing/debugging | 5-10 days | Verify correctness |
| **Total (Phase 1)** | **2-4 weeks** | Minimal working version |
| Exception handling refactor | 1-2 weeks | Optional Phase 2 |
| Runtime configuration | 1 week | Optional Phase 2 |

---

## Alternative Approaches

### 1. Use Unicorn Engine Instead

[Unicorn](https://www.unicorn-engine.org/) is a CPU emulator library based on QEMU that already provides a clean API. However:
- Less accurate than Bochs for edge cases
- May not support all x86 features you need

### 2. Fork and Heavily Modify Bochs

Create a stripped-down fork focused on:
- CPU-only operation
- Clean C API
- Static linking friendly

### 3. Use Bochs as External Process

Run Bochs with custom instrumentation, communicate via:
- Shared memory
- Pipes/sockets
- Custom debug protocol

---

## Recommendations

### For Binary Ninja Integration

1. **Start with Phase 1** approach - minimal changes to get a working library
2. **Focus on single-stepping** - most useful for analysis tools
3. **Use callback interface** - matches Binary Ninja's architecture patterns
4. **Consider Unicorn first** - if it meets your needs, it's already a library

### Build Configuration for Library

```bash
./configure \
    --disable-debugger \
    --disable-plugins \
    --disable-networking \
    --disable-usb \
    --disable-sb16 \
    --disable-es1370 \
    --disable-gameport \
    --enable-cpu-level=6 \
    --enable-x86-64 \
    --enable-fpu \
    --enable-vmx=2 \
    --enable-svm \
    --enable-avx \
    --enable-evex
```

---

## Files to Include in Library

### Essential

```
cpu/
├── cpu.h, cpu.cc          # Core CPU class
├── init.cc                # Initialization
├── decoder/               # Full decoder
├── access*.cc             # Memory access (modified)
├── io.cc                  # I/O (modified)
├── arith*.cc, logical*.cc # All instruction implementations
├── data_xfer*.cc
├── ctrl_xfer*.cc
├── shift*.cc, bit*.cc
├── mult*.cc, flag_ctrl*.cc
├── stack*.cc, segment_ctrl*.cc
├── paging.cc, exception.cc
├── tasking.cc, crregs.cc
├── fpu/, softfloat3e/     # FPU emulation
├── sse*.cc, mmx.cc, avx/  # SIMD
├── cpuid.cc, cpudb/       # CPU identification
├── msr.cc                 # MSR handling
├── smm.cc                 # SMM support
├── vmx.cc, svm.cc         # Virtualization (optional)
└── apic.cc                # APIC (may be needed for interrupts)
```

### Exclude

```
iodev/           # Devices
gui/             # Graphics
bx_debug/        # Debugger
bios/            # BIOS images
misc/            # Utilities
```

---

## Conclusion

Extracting the Bochs CPU emulator into a library is a feasible project that would take **2-4 weeks** for a minimal working version. The main work involves:

1. Creating callback interfaces for memory and I/O
2. Removing or abstracting global state dependencies
3. Building a clean wrapper API

The existing instrumentation framework provides a good template, and the CPU code itself is relatively self-contained once external dependencies are abstracted away.

For Binary Ninja specifically, this would enable:
- Accurate x86/x64 instruction emulation
- Full CPU state tracking
- Support for all modern x86 extensions
- Custom memory mapping for binary analysis
