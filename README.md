# Intel 8086 Bidirectional Fan Controller

A temperature-controlled bidirectional DC fan system interfaced with an Intel 8086 microprocessor via dual 8255 Programmable Peripheral Interface (PPI) chips, featuring dynamic Mode 0/Mode 1 I/O switching and full Proteus VSM simulation.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Hardware Architecture](#hardware-architecture)
- [Software / Firmware](#software--firmware)
- [Circuit Design](#circuit-design)
- [Proteus Simulation](#proteus-simulation)
- [Memory Map & I/O Addressing](#memory-map--io-addressing)
- [Control Signal Encoding](#control-signal-encoding)
- [Temperature Thresholds](#temperature-thresholds)
- [Operating Modes](#operating-modes)
- [Building & Running](#building--running)
- [Project Structure](#project-structure)
- [Documentation](#documentation)
- [License](#license)

---

## Overview

This project demonstrates microprocessor-based embedded control using the classic Intel 8086 CPU and two 8255 PPI chips. The system reads temperature data from a sensor (simulated via DIP switches or ADC), controls a DC fan's direction (clockwise for exhaust, counter-clockwise for cooling), and allows runtime selection between **Mode 0 (Basic I/O)** and **Mode 1 (Strobed/Handshake I/O)** via a physical switch.

**Primary Use Case:** Educational / academic project demonstrating 8086–8255 interfacing, assembly programming, and Proteus VSM simulation.

---

## Features

| Feature | Description |
|---------|-------------|
| **Bidirectional Fan Control** | CW (exhaust) / CCW (cool) / OFF via H-Bridge or ULN2003 driver |
| **Dual 8255 PPI Architecture** | PPI #1 for sensor + fan I/O; PPI #2 for mode selection |
| **Dynamic Mode Switching** | Runtime selection: Mode 0 (simple) ↔ Mode 1 (strobed handshake) |
| **Temperature Thresholds** | ≤ 18°C → Cool (CCW) • ≥ 30°C → Exhaust (CW) • Else → OFF |
| **Proteus VSM Simulation** | Full schematic + firmware co-simulation |
| **8086 Assembly (MASM/TASM compatible)** | 16-bit real-mode `.COM` program, origin `100h` |
| **Polling-based Control Loop** | Continuous monitoring of switch + temperature |
| **Emergency/Mode Monitor** | Real-time mode switch detection during operation |

---

## Hardware Architecture

### Block Diagram

```
┌──────────────┐       ┌─────────────────────┐       ┌──────────────┐
│   8086 CPU   │◄─────►│  Address / Data Bus │◄─────►│  Decoding    │
│  (8086/88)   │       │   (AD0–AD15, A16–19)│       │  Logic       │
└──────────────┘       └─────────────────────┘       └──────┬───────┘
                                                             │
                    ┌────────────────────────────────────────┼────────────────────────────────────────┐
                    │                                        │                                        │
                    ▼                                        ▼                                        ▼
             ┌─────────────┐                          ┌─────────────┐                          ┌─────────────┐
             │  8255 #1    │                          │  8255 #2    │                          │  Fan Driver │
             │  (Core I/O) │                          │ (Mode Sel.) │                          │ (H-Bridge/  │
             │             │                          │             │                          │  ULN2003)   │
             │ Port A: OUT │                          │ Port A: IN  │                          │             │
             │ Port B: IN  │                          │             │                          │  Fan Motor  │
             │ Port C: I/O │                          │             │                          │  (DC)       │
             └──────┬──────┘                          └──────┬──────┘                          └──────┬──────┘
                    │                                        │                                        │
         ┌──────────┼──────────┐                             │                                        │
         ▼          ▼          ▼                             ▼                                        ▼
    ┌────────┐ ┌────────┐ ┌────────┐                  ┌────────┐                            ┌────────────┐
    │ Fan    │ │ Temp   │ │ Status │                  │ Mode   │                            │  DC Fan    │
    │ Control│ │ Sensor │ │ Flags  │                  │ Switch │                            │  (Bi-dir.) │
    │ Module │ │(ADC/   │ │        │                  │ (SPST) │                            │            │
    │        │ │ DIP)   │ │        │                  │        │                            │            │
    └────────┘ └────────┘ └────────┘                  └────────┘                            └────────────┘
```

### Component List

| Component | Qty | Role |
|-----------|-----|------|
| Intel 8086 Microprocessor | 1 | Main CPU |
| 8255 PPI | 2 | Parallel I/O interfaces |
| Temperature Sensor Module / ADC / DIP Switches | 1 | Temperature input (Port B, PPI #1) |
| DC Fan / Motor (bidirectional) | 1 | Output actuator |
| H-Bridge Driver (L293D) or ULN2003 | 1 | Fan direction/current drive |
| SPST Toggle Switch | 1 | Mode selection (Port A, PPI #2) |
| LEDs (optional) | 3+ | Visual status: CW / CCW / OFF |
| Clock Generator (8284A) | 1 | CPU clock |
| Latch (74LS373) & Buffer (74LS244) | As needed | Address/data demux |
| Power Supply (±5V, ±12V for motor) | 1 | System power |

---

## Software / Firmware

### Program Overview

- **File:** `src/fan_controller.asm.txt`
- **Format:** 16-bit real-mode `.COM` (ORG 100h)
- **Assembler:** MASM / TASM / NASM (with minor syntax adjustments)
- **Entry Point:** `inic1` (main loop)

### High-Level Flow

```
┌─────────────────────┐
│   Start (inic1)     │
└─────────┬───────────┘
          ▼
┌─────────────────────┐
│ Read Port C (PPI#1) │── Mode Select Switch
└─────────┬───────────┘
          │
    ┌─────┴─────┐
    ▼           ▼
 0xFE         0xFD        Other
 (Stop)      (Active)     (Loop)
    │           │
    ▼           ▼
┌─────────┐ ┌──────────────────┐
│ Stop Fan│ │ decision:        │
│ (0xFF)  │ │ Read Port B      │
└─────────┘ │ (Temp Sensor)    │
            └────────┬─────────┘
                     │
          ┌──────────┼──────────┐
          ▼          ▼          ▼
       ≥ 0x11      ≤ 0x0B      Else
    (30°C+)     (18°C-)      (Idle)
          │          │          │
          ▼          ▼          ▼
      enfriar     warm        stop
     (CW/Exh)   (CCW/Cool)   (Fan OFF)
          │          │          │
          └──────────┼──────────┘
                     ▼
            ┌──────────────┐
            │ emergency:   │
            │ Monitor Port │
            │ C for mode   │
            │ change       │
            └──────────────┘
```

### Key Subroutines

| Label | Function |
|-------|----------|
| `inic1` | Main entry; polls mode switch (Port C) |
| `decision` | Reads temperature (Port B), branches on thresholds |
| `enfriar` | Output 0xFE → Fan CW (exhaust) |
| `warm` | Output 0xFD → Fan CCW (cool) |
| `stop` | Output 0xFF → Fan OFF; re-checks temperature |
| `stop1` | Mode 0 (switch OFF): holds fan OFF, waits for mode change |
| `emergency` | Runtime mode monitor; returns to `decision` or `stop1` |

### Assembly Source (Annotated)

```asm
org 100h

; ──────────────────────────────────────────────
; I/O Port Equates (8255 #1 @ base 8000h)
; ──────────────────────────────────────────────
CONTROL EQU 8006H    ; Control Word Register
A       EQU 0080H    ; Port A → Fan Control (Output)
B       EQU 0082H    ; Port B → Temperature Sensor (Input)
C       EQU 0084H    ; Port C → Mode Switch / Status (I/O)

; ──────────────────────────────────────────────
; Main Loop: Mode Selection via Port C
; ──────────────────────────────────────────────
inic1:
    mov dx, C
    in  al, dx
    cmp al, 11111110b   ; 0xFE = Switch OFF (Mode 0)
    je  stop1
    cmp al, 11111101b   ; 0xFD = Switch ON  (Mode 1)
    je  decision
    jmp inic1           ; Wait for valid input

; ──────────────────────────────────────────────
; Temperature Decision Logic (Mode 1 Active)
; ──────────────────────────────────────────────
decision:
    mov dx, B
    in  al, dx          ; Read temperature sensor
    cmp al, 00010001b   ; 0x11 = ~30°C
    jge enfriar         ; ≥30°C → Exhaust (CW)
    cmp al, 00001011b   ; 0x0B = ~18°C
    jle warm            ; ≤18°C → Cool (CCW)
    jmp stop            ; Else → Fan OFF

; ──────────────────────────────────────────────
; Fan Control Outputs (Port A)
; ──────────────────────────────────────────────
enfriar:                ; Clockwise / Exhaust
    mov dx, A
    mov al, 11111110b   ; 0xFE
    out dx, al
    nop; nop; nop       ; Timing / settling
    jmp emergency

warm:                   ; Counter-Clockwise / Cool
    mov dx, A
    mov al, 11111101b   ; 0xFD
    out dx, al
    nop; nop; nop; nop
    jmp emergency

stop:                   ; Fan OFF (neutral)
    mov dx, A
    mov al, 11111111b   ; 0xFF
    out dx, al
    nop; nop; nop; nop

    ; Re-check temperature immediately
    mov dx, B
    in  al, dx
    cmp al, 00010001b
    jge enfriar
    cmp al, 00001011b
    jle warm
    jmp stop

; ──────────────────────────────────────────────
; Mode 0 (Switch OFF): System Halted
; ──────────────────────────────────────────────
stop1:
    mov dx, A
    mov al, 11111111b   ; Ensure fan OFF
    out dx, al
    nop; nop; nop

    mov dx, C
    in  al, dx
    cmp al, 11111110b   ; Still in stop mode?
    je  stop1
    cmp al, 11111101b   ; Switched to active?
    je  inic1
    jmp stop1

; ──────────────────────────────────────────────
; Emergency / Runtime Mode Monitor
; ──────────────────────────────────────────────
emergency:
    mov dx, C
    in  al, dx
    cmp al, 11111110b   ; Switch moved to OFF?
    je  stop1
    cmp al, 11111101b   ; Still ON?
    je  inic1
    jmp decision        ; Default: re-evaluate temp

    ret
```

---

## Circuit Design

### 8255 #1 – Core I/O (U2)

| Port | Mode | Direction | Connected To | Function |
|------|------|-----------|--------------|----------|
| Port A | Mode 0 / 1 | Output | Fan Driver (H-Bridge/ULN2003) | Fan direction control |
| Port B | Mode 0 / 1 | Input | Temperature Sensor / ADC / DIP | Temperature reading |
| Port C | Mode 0 / 1 | I/O | Status LEDs / Handshake | Status flags, STB/ACK (Mode 1) |

**Control Word (Mode 0):** `1001 0010b` = 0x92  
- Port A: Output | Port B: Input | Port C: Upper=Output, Lower=Input

**Control Word (Mode 1):** `1011 0110b` = 0xB6 (example)  
- Port A: Output (strobed) | Port B: Input (strobed) | Port C: Control signals

### 8255 #2 – Mode Selection (U3)

| Port | Mode | Direction | Connected To | Function |
|------|------|-----------|--------------|----------|
| Port A | Mode 0 | Input | SPST Toggle Switch | Mode select: 0=Mode 0, 1=Mode 1 |

**Control Word:** `1001 1011b` = 0x9B  
- Port A: Input | Others unused

### Address Decoding

| Register | Address | 8255 Chip |
|----------|---------|-----------|
| Port A (Fan) | 8000H | #1 |
| Port B (Temp) | 8002H | #1 |
| Port C (Mode/Status) | 8004H | #1 |
| Control Word | 8006H | #1 |
| Port A (Mode Sw) | 8008H | #2 (example) |

> **Note:** The assembly uses `0080h/82h/84h/86h` as offsets assuming segment = 0x0800. Adjust for your decoding logic.

### Fan Driver Interface

```
Port A Bit Pattern → H-Bridge Inputs → Motor Terminals
──────────────────────────────────────────────────────
0xFE (11111110)  → IN1=1, IN2=0      → CW  (Exhaust)
0xFD (11111101)  → IN1=0, IN2=1      → CCW (Cool)
0xFF (11111111)  → IN1=1, IN2=1      → BRAKE / OFF
```

> Use L293D, L298N, or dual ULN2003 for bidirectional drive. Add flyback diodes.

---

## Proteus Simulation

### Files

| File | Description |
|------|-------------|
| `simulation/ROOT.DSN` | Main schematic (ISIS) |
| `simulation/PROJECT.XML` | Project metadata |
| `simulation/FIRMWARE.XML` | Firmware linkage |
| `simulation/SCRIPTS/PWRRAILS.DAT` | Power rail definitions |

### Opening the Simulation

1. Install **Proteus 8.x** (Professional with VSM)
2. Open `simulation/ROOT.DSN`
3. Ensure the 8086 model has the firmware attached:
   - Right-click 8086 → **Edit Properties** → **Program File** → point to compiled `.hex` or `.bin`
   - Or use `FIRMWARE.XML` linkage
4. Run simulation (▶ button)
5. Toggle the **Mode Switch** (connected to PPI #2 Port A)
6. Adjust **Temperature Input** (DIP switches on PPI #1 Port B, or ADC model)
7. Observe **Fan LEDs** / motor current probes

### Schematic Highlights

- Two 8255 chips wired to 8086 multiplexed address/data bus (AD0–AD15)
- 74LS373 latches for address demultiplexing (ALE signal)
- 74LS138 or PAL/GAL for chip-select decoding (8000H–800FH range)
- Clock generator (8284A) providing CLK, READY, RESET
- Virtual instruments: logic analyzer on Port A/B/C, current probes on fan

---

## Memory Map & I/O Addressing

```
8086 Real Mode (Segment:Offset)
────────────────────────────────────────
FFFF0h ────────────────────── Reset Vector
       │
       ▼
0800:0000h ──► 80000h Physical ──► 8255 #1 Base
0800:0080h ──► 80080h Physical ──► Port A (Fan Out)
0800:0082h ──► 80082h Physical ──► Port B (Temp In)
0800:0084h ──► 80084h Physical ──► Port C (Mode/Status)
0800:0086h ──► 80086h Physical ──► Control Register
       │
       ▼
0800:0088h ──► 80088h Physical ──► 8255 #2 Base (Port A = Mode Switch)
```

> The assembly uses `ORG 100h` (`.COM` format) with implicit segment = CS. The `EQU` values (0080h, 0082h, etc.) are **offsets** from the segment base. Ensure your hardware decoding matches.

---

## Control Signal Encoding

| Operation | Port A Value | Binary | Description |
|-----------|-------------|--------|-------------|
| Fan CW (Exhaust) | 0xFE | `1111 1110` | Clockwise rotation |
| Fan CCW (Cool) | 0xFD | `1111 1101` | Counter-clockwise |
| Fan OFF / Brake | 0xFF | `1111 1111` | Both driver inputs high (brake) |
| Mode 0 (Stop) | 0xFE on Port C | `1111 1110` | Switch OFF → System halted |
| Mode 1 (Run) | 0xFD on Port C | `1111 1101` | Switch ON → Active control |

> Bits 0–1 of Port A drive H-Bridge; upper bits unused / status LEDs.

---

## Temperature Thresholds

| Condition | Hex Value | Decimal | Approx. Temp | Action |
|-----------|-----------|---------|--------------|--------|
| Hot / Exhaust | ≥ 0x11 | ≥ 17 | ≥ 30°C | Fan CW |
| Cold / Cool | ≤ 0x0B | ≤ 11 | ≤ 18°C | Fan CCW |
| Comfort Zone | 0x0C – 0x10 | 12 – 16 | 19–29°C | Fan OFF |

> **Calibration:** Values assume 8-bit sensor/ADC with linear mapping. Adjust `cmp` immediates in `decision:` for your sensor curve.

---

## Operating Modes

### Mode 0 – Basic I/O (Switch OFF)
- **Port C Input = 0xFE (11111110b)**
- Simple polled I/O, no handshaking
- System enters `stop1`: fan forced OFF, waits for switch change
- Use for: basic testing, fail-safe, low-speed operation

### Mode 1 – Strobed I/O (Switch ON)
- **Port C Input = 0xFD (11111101b)**
- 8255 Port A/B operate in **strobed mode** (STB/ACK/IBF/OBF on Port C)
- Temperature read / fan write use hardware handshake
- More reliable for noisy environments / faster sensors
- Active control loop: `inic1 → decision → enfriar|warm|stop → emergency → ...`

### Mode Switching (Runtime)
- Monitored in `emergency:` after every fan action
- Switch change detected within ~few µs (polling loop)
- Immediate transition: Mode 1 → Mode 0 forces fan OFF (`stop1`)

---

## Building & Running

### Prerequisites

- **Assembler:** MASM 6.x, TASM, or NASM
- **Linker:** LINK (for `.EXE`) or direct `.COM` output
- **Proteus 8.x** (for simulation)
- **DOSBox / FreeDOS / Real hardware** (for physical run)

### Assemble (MASM/TASM)

```bash
# MASM
masm fan_controller.asm;
link fan_controller.obj;
exe2bin fan_controller.exe fan_controller.com

# TASM
tasm fan_controller.asm
tlink /t fan_controller.obj    # /t = .COM output

# NASM (adjust syntax: remove 'h' suffix, use 0x prefix)
nasm -f bin -o fan_controller.com fan_controller.asm
```

### Run in DOSBox

```bash
mount c /path/to/project
c:
fan_controller.com
```

### Load in Proteus

1. Compile to `.hex` or `.bin` (Intel HEX preferred)
2. In Proteus: 8086 Properties → Program File → select `.hex`
3. Start simulation

---

## Project Structure

```
intel-8086-bidirectional-fan-controller/
├── assets/
│   └── circuit-schematic.jpeg       # Circuit diagram (PNG/JPG)
├── simulation/
│   ├── ROOT.DSN                     # Proteus ISIS schematic
│   ├── PROJECT.XML                  # Project metadata
│   ├── FIRMWARE.XML                 # Firmware linkage
│   └── SCRIPTS/
│       └── PWRRAILS.DAT             # Power rail definitions
├── src/
│   ├── fan_controller.asm.txt       # 8086 Assembly source
│   └── design_report.pdf            # Full project report (PDF)
├── LICENSE
└── README.md                        # This file
```

---

## Documentation

- **Design Report:** `src/design_report.pdf` — Complete project documentation including theory, circuit analysis, code walkthrough, and test results.
- **Schematic:** `assets/circuit-schematic.jpeg` — High-level wiring diagram.
- **Simulation Files:** `simulation/` — Ready-to-run Proteus VSM project.

---

## License

This project is licensed under the terms of the [LICENSE](LICENSE) file.

---

## Acknowledgments

- Intel 8086 / 8255 datasheets
- Proteus VSM by Labcenter Electronics
- Academic guidance: *Microprocessor Interfacing & Applications*

---

> **Tip for Contributors:** When modifying the assembly, keep the `.COM` origin at `100h` and ensure all `EQU` addresses match your hardware decoding. Test in Proteus before burning to EPROM/Flash for hardware deployment.

---

## Author

**Designed by Meesam Abbas**