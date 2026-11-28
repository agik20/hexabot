# Hexabot Spider — Technical Documentation

**Project:** Hexabot Spider — 18-DOF Servo Actuated Hexapod Robot
**Microcontroller:** Arduino Mega 2560 (robot) / Arduino Uno (controller)
**Last Updated:** 2026-11-15
**Current Status:** READY FOR POWER-ON — controller pin conflict resolved; wiring gauge specification added 2026-09-16
**Controller Subsystem Status:** ❄️ **FROZEN — NON-BLOCKING — DEFERRED** (2026-11-15). All controller development, debugging, optimization, and hardware modification is frozen. Controller is an *optional future subsystem*, NOT a current project priority or dependency. See `CONTROLLER_FREEZE.md` for scope, restrictions, and resume authorization. Core robot development proceeds independently.

---

## 1. Document Control

### 1.1 Project Information

| Field | Value |
|-------|-------|
| Project name | Hexabot Spider |
| Type | 18-DOF hexapod robot (3 DOF/leg × 6 legs) |
| Primary MCU | Arduino Mega 2560 |
| Controller MCU | Arduino Uno |
| Actuator type | MG996R servo × 18 |
| Wireless link | nRF24L01+ PA+LNA (2.4 GHz) |
| Source code | `Hexapod_Arduino/Hexapod_Arduino.ino`, `Controller_Arduino_Code/Controller_Arduino_Code.ino` |
| Schematic | `circuit-diagram/schematic/schematic.kicad_sch` (KiCad 10.0) |
| Visual diagram | `circuit-diagram/circuit_diagram_hexabot.svg` |

### 1.2 Current Project Configuration

Verified against schematic v1.0 and current firmware source.

| Parameter | Value | Source |
|-----------|-------|--------|
| MCU (robot) | Arduino Mega 2560 | Schematic + Code |
| MCU (controller) | Arduino Uno | Code |
| Servo count | 18 (6 legs × 3 DOF) | Code + Schematic + 3D |
| Servo model | MG996R | Schematic labels; stall torque 11 kg·cm @ 6V per datasheet (servo-motor-mg996-360-degree.pdf) |
| Servo voltage | 6.0 V (per UBEC output) | Schematic J8/J9 |
| Servo pin range | D22–D39 | Code (`Leg()` calls) |
| Servo distribution | 9 per UBEC (right + left sides) | Schematic |
| Battery | Jetfire Li-Po 3S 2200mAh 30C | Schematic BT1 label |
| Battery voltage range | 9.0 V (empty) – 12.6 V (full) | 3S LiPo spec |
| Main fuse | ATM-30 (green, 30 A fast-acting) | Schematic F1 |
| Main switch | KCD1 rocker, positive rail | Schematic SW1 |
| Servo power | 2× Hobbywing UBEC-10A (6.0 V fixed) | Schematic J8, J9 |
| Bulk capacitors | 2× ESMG160ELL103MMP1S (10000 µF/16 V) | Schematic C1, C2 |
| nRF24 regulator (robot) | MP1584EN buck module (J29, SOIC8E) | Schematic J29 |
| nRF24 VCC (robot) | +3V3 from J29 | Schematic +3V3 net |
| nRF24 CE (robot) | D2 | Code `RF24 radio(2, 3)` |
| nRF24 CSN (robot) | D3 | Code `RF24 radio(2, 3)` |
| nRF24 SPI (robot) | D50 (MISO), D51 (MOSI), D52 (SCK) | Code `SPI.h` hardware |
| nRF24 IRQ (robot) | Not connected | Schematic |
| nRF24 pipe | `0xE8E8F0F0E1LL` | Both .ino files |
| nRF24 Baud (debug) | 9600 | Both .ino files |
| Robot CE (controller side) | D9 | Code `RF24 transmitter(9,10)` |
| Robot CSN (controller side) | D10 | Code `RF24 transmitter(9,10)` |
| Controller LCD pins | D3–D8 (LiquidCrystal) | Code |
| Controller joystick pins | A0–A3 | Code |
| Controller switch pins | D2, D11, D12, D13 | Code (relocated 2026-09-14) |
| Controller battery | 2× 18650 Li-ion series (~7.4 V nominal) | Parts list |

### 1.3 Source Hierarchy (Authority Order)

1. `circuit-diagram/schematic/schematic.kicad_sch` (current schematic v1.0)
2. `Hexapod_Arduino/Hexapod_Arduino.ino` (current robot firmware)
3. `Controller_Arduino_Code/Controller_Arduino_Code.ino` (current controller firmware)
4. `component-datasheets/` (verified component datasheets)
5. This `documentation.md` (supplementary — see Change Log)
6. `archive/` (legacy backups — reference only)
7. `ELECTRICAL_DESIGN_AUDIT_REPORT.md` (audit findings)

If any source conflicts, the higher-authority source wins. Historical items are labelled LEGACY.

### 1.4 Controller Freeze Status

| Field | Value |
|-------|-------|
| Subsystem | Remote Controller (Arduino Uno) — see §2.5, §4.6, §5.4 |
| Status | ❄️ **FROZEN — NON-BLOCKING — DEFERRED** |
| Freeze date | 2026-11-15 |
| Authority | Project owner |
| Resume condition | **Only by explicit authorization of the project owner** |
| Effect on robot P0/P1 | **None** — core robot development proceeds independently of the controller |

**Scope of freeze (all deferred, do NOT work on until authorized):**
Controller firmware (`Controller_Arduino_Code/Controller_Arduino_Code.ino`), controller hardware/PCB/schematic, joystick & analog inputs, controller buttons/switches, controller LCD, controller-side nRF24 communication, controller power/voltage regulation, controller enclosure/physical design, controller wiring/connectors, and controller documentation/troubleshooting.

**Restrictions (until authorized):** No new controller features; no debugging of controller issues; no firmware optimization; no hardware/schematic redesign; no investigation of controller electrical problems; no pin reassignment; controller limitations are NOT prerequisites for robot progress; do NOT auto-resume on a controller issue appearing in this doc; do NOT edit controller files just to make the doc look complete.

**Preserved (frozen ≠ deleted):** All existing controller firmware, schematic, hardware config, and known-issues documentation remain intact as a deferred subsystem. No cleanup/refactoring unless explicitly requested.

**Priority rule:** **P0** = core robot electronics/power/Mega firmware/18-servo actuation/safety/robot-side nRF24/validation. **P1** = core system verification. **P2 (deferred)** = all controller work. Where a task spans robot + controller, isolate the robot-side work and proceed without waiting on the controller.

**Deferred controller issues (do NOT mark as fixed):** C2 (controller nRF24 3.3 V), M2 (unused controller channels), M4 (LCD ghosting), and any controller-side wiring/connector/power items. Robot-side items (H1 reverse-polarity, H2 UVLO, M1 battery monitoring, J30/J31 footprints) are **not** controller work and remain in scope.

> Full notice: see **`CONTROLLER_FREEZE.md`** (authoritative) and the §16 Change Log entry `2026-11-15`.

---

## 2. System Overview

### 2.1 Project Description

Hexabot Spider is a 6-legged (hexapedal) robot with 18 degrees of freedom (3 DOF per leg: coxa, femur, tibia). It is actuated by 18× MG996R metal-gear servos and controlled wirelessly via nRF24L01+ PA+LNA modules (2.4 GHz) from a joystick-based remote controller running on an Arduino Uno.

### 2.2 System Objectives

- Tripod-gait locomotion (forward, backward, rotation)
- Analytical inverse kinematics for each leg
- Wireless remote control with dual joysticks
- Safe power distribution with protection components

### 2.3 Overall Architecture

```
                         Li-Po 3S 2200mAh (9.0–12.6 V)
                                 │
                           [SW1 KCD1]  ← positive rail
                                 │
                            [F1 ATM-30]  30 A fast-acting
                                 │
                       ┌─────────┴─────────┐
                       │                   │
                       ▼                   ▼
                 UBEC #1 (J8)         UBEC #2 (J9)
                  6.0 V / 10 A         6.0 V / 10 A
                    (9 servos            (9 servos
                     right side)         left side)
                       │                   │
              C2: 10000µF/16V         C1: 10000µF/16V
                       │                   │
                       ├───────────────────┤
                       │                   │
                    9× MG996R          9× MG996R
                  (RF,RM,RR)         (LF,LM,LR)
                       │
               Arduino Mega 2560
               VIN ← 6 V (from UBEC rail)
               Servo signals: D22–D39
               nRF24: CE=D2, CSN=D3
                       │
               ┌───────┘
               │
            MP1584EN (J29)
            buck converter
            6 V → 3.3 V
               │
            +3V3 rail
               │
            nRF24L01+ (J28)
          (CE=D2, CSN=D3, SPI=D50–D52)
                │
           [Wireless]  pipe: 0xE8E8F0F0E1LL
                │
            nRF24L01+ (Controller)
          Arduino Uno (CE=D9, CSN=D10)
          + 16×2 LCD + 2× joysticks + switches
```

### 2.4 Robot System

| Layer | Component | Details |
|-------|-----------|---------|
| Logic | Arduino Mega 2560 | ATmega2560 @ 16 MHz, 256 KB flash |
| Actuators | 18× MG996R | 6.0 V, ~0.5 A walking, ~2.5 A stall each |
| Power | 2× UBEC-10A | 6.0 V fixed, 10 A continuous each |
| Storage | Jetfire 3S 2200mAh 30C | 11.1 V nominal, 66 A max discharge |
| Radio | nRF24L01+ PA+LNA | SPI, CE=D2, CSN=D3, pipe `0xE8E8F0F0E1LL` |
| Regulation | MP1584EN (J29) | Buck 6 V → 3.3 V for nRF24 |
| Protection | ATM-30 fuse + KCD1 switch | On positive rail |

### 2.5 Remote Controller System

| Layer | Component | Details |
|-------|-----------|---------|
| Logic | Arduino Uno | ATmega328P |
| Input | 2× joystick modules | A0–A3 (X/Y axes) |
| Input | 2× toggle switches | D2, D11 (INPUT_PULLUP) |
| Input | 2× joystick buttons | D12, D13 (INPUT_PULLUP) |
| Display | 16×2 LCD (LiquidCrystal) | D3–D8 ⚠️ conflicts with switches |
| Radio | nRF24L01+ PA+LNA | CE=D9, CSN=D10, hardware SPI D11–D13 |
| Power | 2× 18650 Li-ion series | ~7.4 V nominal, 8.4 V full |

**Controller status:** Pin conflicts resolved 2026-09-14. Switches relocated from D2–D5 to D2, D11, D12, D13. No overlap with LCD (D3–D8) or nRF24 (D9–D10).

---

## 3. Electrical Architecture

### 3.1 Main Power Architecture

```
BT1 (+) → SW1 (KCD1) → F1 (ATM-30, 30 A) → VIN+ rail
                                                │
                              ┌─────────────────┴─────────────────┐
                              │                                   │
                        UBEC #1 (J8)                      UBEC #2 (J9)
                        input: 9–12.6 V                     input: 9–12.6 V
                        output: 6.0 V / 10 A                output: 6.0 V / 10 A
                              │                                   │
                         C2 10000µF                          C1 10000µF
                         (ESMG160)                           (ESMG160)
                              │                                   │
                        6 V rail (right)                    6 V rail (left)
                        → Arduino VIN                       → 9× MG996R (LF,LM,LR)
                        → 9× MG996R (RF,RM,RR)
                        → J29 (MP1584EN) input
```

### 3.2 Servo Power Architecture

Each UBEC supplies 9 servos on a dedicated 6.0 V rail with a 10000 µF bulk capacitor:

| UBEC | Supplies | Servo Count | Rail |
|------|----------|:-----------:|------|
| J8 (UBEC #1) | RF, RM, RR legs | 9 | Right |
| J9 (UBEC #2) | LF, LM, LR legs | 9 | Left |

### 3.3 Logic Power Architecture

The Arduino Mega 2560 is powered via its VIN pin from the 6 V servo rail. The onboard 5 V regulator powers the Mega's logic (ATmega2560, ATmega16U2 USB-to-serial).

### 3.4 nRF24 Power Architecture

```
6 V servo rail → J29 (MP1584EN buck) → +3V3 rail → nRF24 VCC (J28 pin 1)
                                                                       │
                                                                  100nF ceramic
                                                                  (C3/C4, local decoupling)
                                                                       │
                                                                     GND
```

The MP1584EN is a switching buck converter (not an LDO), rated 3 A continuous, efficient at the ~110 mA PA+LNA TX current. Output is labelled `+3V3` / `3V3_RF` in the schematic.

### 3.5 Grounding Architecture

All grounds are tied to a single common point:

- Servo GND (all 18)
- Arduino Mega GND
- nRF24 GND (J28 pin 8)
- UBEC GND outputs (J8, J9)
- Bulk capacitor negative terminals (C1, C2)

This is a single-point star ground — no ground loops between power stages.

### 3.6 Power Distribution Summary

| Rail | Voltage | Max Current | Source | Protected |
|------|---------|------------:|--------|-----------|
| Battery main | 9–12.6 V | 66 A (battery limit) | BT1 | F1 (30 A) |
| Servo right | 6.0 V | 10 A (UBEC #1) | J8 | — |
| Servo left | 6.0 V | 10 A (UBEC #2) | J9 | — |
| Logic (Mega VIN) | 6.0 V | ~0.1 A | Servo rail | F1 (shared) |
| nRF24 VCC | 3.3 V | 0.11 A (PA+LNA TX) | J29 MP1584EN | F1 (shared) |

---

## 4. Hardware Components

### 4.1 Main Controller (Robot)

| Component | Model / Part | Qty | Function | Key Spec | Status |
|-----------|-------------|----:|----------|----------|--------|
| MCU | Arduino Mega 2560 Rev3 | 1 | Main controller | ATmega2560, 16 MHz, 256 KB flash | CONFIRMED |
| Servo signals | D22–D39 | 18 | PWM to servos | Servo library, hardware timer | CONFIRMED |
| nRF24 CE | D2 | 1 | Chip enable | GPIO | CONFIRMED |
| nRF24 CSN | D3 | 1 | SPI chip select | GPIO | CONFIRMED |
| nRF24 SPI | D50–D52 | 1 | Hardware SPI (MISO/MOSI/SCK) | SPI library | CONFIRMED |

### 4.2 Servo System

| Component | Model / Part | Qty | Function | Key Spec | Status |
|-----------|-------------|----:|----------|----------|--------|
| Servo | MG996R | 18 | Joint actuation | 6.0 V, 14 kg·cm @ 6V, ~2.5 A stall | CONFIRMED |
| Coxa length | — | — | IK link | 38.0 mm | CONFIRMED |
| Femur length | — | — | IK link | 86.25 mm | CONFIRMED |
| Tibia length | — | — | IK link | 160.5 mm | CONFIRMED |
| Bearing | 695 (5×19×6 mm) | 18 | Servo output shaft support | — | CONFIRMED |

### 4.3 Power System

| Component | Model / Part | Qty | Function | Key Spec | Status |
|-----------|-------------|----:|----------|----------|--------|
| Battery | Jetfire Li-Po 3S 2200mAh 30C | 1 | Main power | 11.1 V nominal, 12.6 V max, 66 A max discharge | CONFIRMED |
| Main switch | KCD1 rocker | 1 | Power on/off (positive rail) | — | CONFIRMED |
| Main fuse | ATM-30 (green) | 1 | Overcurrent protection | 30 A fast-acting, 32 V max, 1 kA interrupt | CONFIRMED |
| UBEC #1 | Hobbywing UBEC-10A (6 V) | 1 | Right-side servo power | 10 A cont, 15 A peak, metal housing | CONFIRMED |
| UBEC #2 | Hobbywing UBEC-10A (6 V) | 1 | Left-side servo power | 10 A cont, 15 A peak, metal housing | CONFIRMED |
| Bulk cap C1 | ESMG160ELL103MMP1S | 1 | Left rail decoupling | 10000 µF / 16 V, 2920 mArms ripple | CONFIRMED |
| Bulk cap C2 | ESMG160ELL103MMP1S | 1 | Right rail decoupling | 10000 µF / 16 V, 2920 mArms ripple | CONFIRMED |
| nRF24 regulator | MP1584EN (J29, MSOP-8) | 1 | 6 V → 3.3 V buck | 3 A out, 1.5 MHz, >90% eff | CONFIRMED |
| nRF24 decoup. | CC0805KRX7R9BB104 | 2 | Local RF decoupling | 100 nF / 50 V, X7R, 0805 | CONFIRMED |

### 4.4 Wireless Communication

| Component | Model / Part | Qty | Function | Key Spec | Status |
|-----------|-------------|----:|----------|----------|--------|
| Radio (robot RX) | nRF24L01+ PA+LNA | 1 | 2.4 GHz receiver | 0 dBm TX, 110 mA peak | CONFIRMED |
| Radio (controller TX) | nRF24L01+ PA+LNA | 1 | 2.4 GHz transmitter | 0 dBm TX, 110 mA peak | CONFIRMED |
| Pipe address | `0xE8E8F0F0E1LL` | — | RF channel | Same on both sides | CONFIRMED |

### 4.5 Protection Components

| Component | Present | Specification | Status |
|-----------|:-------:|---------------|--------|
| Main fuse (F1) | ✅ | ATM-30, 30 A, positive rail | CONFIRMED |
| Main switch (SW1) | ✅ | KCD1, positive rail | CONFIRMED |
| Bulk capacitors (C1, C2) | ✅ | 10000 µF × 2, each UBEC rail | CONFIRMED |
| nRF24 decoupling (C3, C4) | ✅ | 100 nF ceramic near J28 | CONFIRMED |
| Reverse polarity protection | ❌ | — | UNKNOWN — not in schematic |
| Undervoltage lockout | ❌ | — | UNKNOWN — not in schematic |

### 4.6 Controller Hardware

| Component | Model / Part | Qty | Function | Key Spec | Status |
|-----------|-------------|----:|----------|----------|--------|
| MCU | Arduino Uno | 1 | Remote controller | ATmega328P, 16 MHz | CONFIRMED |
| LCD | 16×2 LiquidCrystal | 1 | Status display | D3–D8 ⚠️ pin conflict | CONFIRMED |
| Joystick 1 | — | 1 | Direction control | A0 (X), A1 (Y) | CONFIRMED |
| Joystick 2 | — | 1 | Rotation control | A2 (X), A3 (Y) | CONFIRMED |
| Toggle switch 1 | — | 1 | Function select | D2 (INPUT_PULLUP) ⚠️ conflict | CONFIRMED |
| Toggle switch 2 | — | 1 | Function select | D3 (INPUT_PULLUP) ⚠️ conflict | CONFIRMED |
| Joystick button 1 | — | 1 | Action | D4 (INPUT_PULLUP) ⚠️ conflict | CONFIRMED |
| Joystick button 2 | — | 1 | Action | D5 (INPUT_PULLUP) ⚠️ conflict | CONFIRMED |
| Controller battery | 2× 18650 Li-ion | 2 | Power | ~7.4 V nominal series | CONFIRMED |
| nRF24 regulator | Uno onboard 3.3 V LDO | 1 | Radio power | ~50 mA rated — insufficient for PA/LNA | ⚠️ WARNING |

---

## 5. Wiring & Pin Mapping

### 5.1 Arduino Mega Pin Map (Robot)

| Pin | Function | Connected To |
|-----|----------|-------------|
| D2 | nRF24 CE | J28 pin 2 |
| D3 | nRF24 CSN | J28 pin 3 |
| D22 | Servo PWM | J10 (RR Coxa) |
| D23 | Servo PWM | J11 (RR Femur) |
| D24 | Servo PWM | J12 (RR Tibia) |
| D25 | Servo PWM | J13 (RM Coxa) |
| D26 | Servo PWM | J14 (RM Femur) |
| D27 | Servo PWM | J15 (RM Tibia) |
| D28 | Servo PWM | J16 (RF Coxa) |
| D29 | Servo PWM | J17 (RF Femur) |
| D30 | Servo PWM | J18 (RF Tibia) |
| D31 | Servo PWM | J26 (LR Coxa) |
| D32 | Servo PWM | J23 (LR Femur) |
| D33 | Servo PWM | J21 (LR Tibia) |
| D34 | Servo PWM | J25 (LM Coxa) |
| D35 | Servo PWM | J22 (LM Femur) |
| D36 | Servo PWM | J20 (LM Tibia) |
| D37 | Servo PWM | J27 (LF Coxa) |
| D38 | Servo PWM | J24 (LF Femur) |
| D39 | Servo PWM | J19 (LF Tibia) |
| D50 | SPI MISO | J28 pin 6 |
| D51 | SPI MOSI | J28 pin 5 |
| D52 | SPI SCK | J28 pin 4 |
| VIN | 6 V servo rail | J8/J9 UBEC output (common) |
| GND | Common ground | All servo GND, nRF24 GND, UBEC GND |

### 5.2 Servo Pin Mapping

| Servo | Leg | Joint | Arduino Pin | Schematic Ref |
|-------|-----|-------|------------:|---------------|
| 1 | RF | Coxa | D28 | J16 |
| 2 | RF | Femur | D29 | J17 |
| 3 | RF | Tibia | D30 | J18 |
| 4 | RM | Coxa | D25 | J13 |
| 5 | RM | Femur | D26 | J14 |
| 6 | RM | Tibia | D27 | J15 |
| 7 | RR | Coxa | D22 | J10 |
| 8 | RR | Femur | D23 | J11 |
| 9 | RR | Tibia | D24 | J12 |
| 10 | LR | Coxa | D31 | J26 |
| 11 | LR | Femur | D32 | J23 |
| 12 | LR | Tibia | D33 | J21 |
| 13 | LM | Coxa | D34 | J25 |
| 14 | LM | Femur | D35 | J22 |
| 15 | LM | Tibia | D36 | J20 |
| 16 | LF | Coxa | D37 | J27 |
| 17 | LF | Femur | D38 | J24 |
| 18 | LF | Tibia | D39 | J19 |

### 5.3 nRF24 Pin Mapping (Robot)

| nRF24 Pin | Signal | Arduino Mega Pin | Schematic Ref |
|-----------|--------|-----------------:|---------------|
| 1 | VCC | +3V3 (J29 output) | J28 pin 1 |
| 2 | CE | D2 | J28 pin 2 |
| 3 | CSN | D3 | J28 pin 3 |
| 4 | SCK | D52 | J28 pin 4 |
| 5 | MOSI | D51 | J28 pin 5 |
| 6 | MISO | D50 | J28 pin 6 |
| 7 | IRQ | Not connected | — |
| 8 | GND | Common GND | J28 pin 8 |

### 5.4 Controller Pin Mapping

| Component | Pin | Arduino Uno Pin | Notes |
|-----------|-----|----------------:|-------|
| nRF24 CE | — | D9 | |
| nRF24 CSN | — | D10 | Hardware SS |
| nRF24 SPI | MOSI/MISO/SCK | D11/D12/D13 | Hardware SPI |
| LCD rs | — | D3 | Register select |
| LCD en | — | D4 | Enable |
| LCD d4–d7 | — | D5–D8 | Data bits 4–7 |
| Joystick 1 X | — | A0 | direction |
| Joystick 1 Y | — | A1 | unused |
| Joystick 2 X | — | A2 | unused |
| Joystick 2 Y | — | A3 | rotation |
| Potentiometer 1 | — | A4 | unused |
| Potentiometer 2 | — | A5 | unused |
| Toggle switch 1 | — | D2 | INPUT_PULLUP, no conflict |
| Toggle switch 2 | — | D11 | INPUT_PULLUP, relocated from D3 |
| Joystick button 1 | — | D12 | INPUT_PULLUP, relocated from D4 |
| Joystick button 2 | — | D13 | INPUT_PULLUP, relocated from D5 |

### 5.5 Power Connections

| Connection | From | To | Voltage | Expected Current | Wire | Notes |
|------------|------|----|--------:|-----------------:|------|-------|
| Battery + → Switch | BT1+ | SW1 | 9–12.6 V | Full system draw (≤30 A) | AWG 12 | Main power path; handles battery-to-distribution current including servo transients |
| Switch → Fuse | SW1 | F1 | 9–12.6 V | Full system draw (≤30 A) | AWG 12 | Protected path; same ampacity as upstream |
| Fuse → Distribution | F1 | Main DC bus | 9–12.6 V | Full system draw (≤30 A) | AWG 12 | Bus distribution point |
| Distribution → UBEC #1 | Main DC bus | J8 VIN+ | 9–12.6 V | Up to 10 A (UBEC #1 load) | AWG 14 | Right-side feed; 10 A rating with margin over UBEC continuous |
| Distribution → UBEC #2 | Main DC bus | J9 VIN+ | 9–12.6 V | Up to 10 A (UBEC #2 load) | AWG 14 | Left-side feed; same rationale |
| UBEC #1 → Servo Rail A | J8 VOUT+ | Right servo VCC bus | 6.0 V | Up to 9 A (9× MG996R) | AWG 14 | Fed from UBEC output; 14 AWG limits voltage drop to ~0.09 V/m at 9 A |
| UBEC #2 → Servo Rail B | J9 VOUT+ | Left servo VCC bus | 6.0 V | Up to 9 A (9× MG996R) | AWG 14 | Symmetric to right side |
| Servo Rail → Arduino VIN | Rail bus | Mega VIN | 6.0 V | ~0.1 A (logic + USB) | AWG 22–24 | Low current; onboard 5 V LDO handles logic |
| UBEC Rail → J29 input | Rail bus | J29 VIN | 6.0 V | ~0.2 A (MP1584EN input) | AWG 24–26 | Buck converter draws ~37 mA at 3.3 V/90% eff, input current ~110 mA at 6 V |
| J29 output → nRF24 VCC | J29 VOUT | J28 pin 1 | 3.3 V | Up to 0.11 A (PA+LNA TX) | AWG 26–28 | Logic-level; flex wire preferred for routing |
| Servo VCC branch → MG996R | Servo rail | Individual servo V+ | 6.0 V | Up to 2.5 A (stall per servo) | AWG 20 | Single servo branch; flexible enough for moving legs |
| Servo GND branch → MG996R | Common GND | Individual servo GND | 0 V | Return path | AWG 20 | Match signal wire gauge |
| Controller nRF24 VCC | Uno 3.3 V (or external regulator) | nRF24 VCC | 3.3 V | Up to 0.11 A (PA+LNA TX) | AWG 26–28 | ⚠️ Uno onboard 3.3 V LDO rated ~50 mA — insufficient for PA/LNA; add external regulator (e.g., AMS1117-3.3) |

**Power wiring rationale:**

- **AWG 12 (battery main):** The highest-current path in the system, carrying total servo + logic + radio current up to the 30 A fuse rating. Larger gauge reduces voltage drop from battery sag during transient loads and provides mechanical robustness for the main harness.
- **AWG 14 (UBEC feeds & servo rails):** Each UBEC is rated 10 A continuous / 15 A peak. AWG 14 (≈2.08 mm²) carries ~5 A per UBEC at normal walking with comfortable margin, and limits voltage drop to under 0.1 V/m even at 9 A stall transients.
- **AWG 20 (individual servo branches):** Each branch carries only one servo's current (idle ~0.1 A, walking ~0.5 A, stall ~2.5 A). AWG 20 (≈0.52 mm²) is flexible enough for the repeated bending at leg joints while safely handling stall current.
- **AWG 22–26 (low-current feeds):** Arduino logic and buck converter input draw minimal current (<0.2 A). Thinner wire is easier to route and less obtrusive.
- **AWG 26–28 (signal & logic):** PWM, SPI, and 3.3 V logic lines carry negligible current (mA range). Thin, flexible wire (e.g., servo extension cable) is appropriate and simplifies routing in confined spaces.

### 5.6 Ground Connections

All grounds tie together at a common point:
- Servo GND bus (all 18 servos)
- Arduino Mega GND
- nRF24 GND (J28 pin 8)
- UBEC GND outputs (J8, J9)
- Bulk capacitor negatives (C1, C2)

| Ground Path | From | To | Wire | Notes |
|-------------|------|----|------|-------|
| Main GND bus | Servo rail return | Common GND point | AWG 14 | Carries return current from all 18 servos; same gauge as positive rail |
| UBEC GND → rail | J8/J9 GND out | Servo rail GND bus | AWG 14 | Match positive feed gauge to avoid asymmetry |
| Arduino GND → rail | Mega GND | Common GND point | AWG 22–24 | Low current; matches power feed gauge |
| nRF24 GND → rail | J28 pin 8 | Common GND point | AWG 26–28 | Signal-grade ground; keep short |
| Controller GND | Uno GND | Controller nRF24 GND | AWG 26–28 | Common reference for radio |

### 5.7 Signal Wiring

| Signal | MCU Pin | Destination | Wire Gauge | Notes |
|--------|---------|-------------|-----------:|-------|
| Servo PWM | D22–D39 | 18× MG996R signal pins | AWG 26–28 | Flex wire; servo extension cable compatible |
| nRF24 CE | D2 | J28 pin 2 | AWG 26–28 | GPIO; low current |
| nRF24 CSN | D3 | J28 pin 3 | AWG 26–28 | GPIO; low current |
| SPI MISO | D50 | J28 pin 6 | AWG 26–28 | 5 V logic; keep away from high-current paths |
| SPI MOSI | D51 | J28 pin 5 | AWG 26–28 | 5 V logic |
| SPI SCK | D52 | J28 pin 4 | AWG 26–28 | 5 V logic |
| Controller LCD rs | D3 | LCD pin 4 | AWG 26–28 | 5 V logic |
| Controller LCD en | D4 | LCD pin 6 | AWG 26–28 | 5 V logic |
| Controller LCD d4–d7 | D5–D8 | LCD pins 11–14 | AWG 26–28 | 5 V logic bus |
| Controller nRF24 SPI | D11–D13 | nRF24 MOSI/MISO/SCK | AWG 26–28 | 5 V logic |
| Controller nRF24 CE/CSN | D9, D10 | nRF24 pins 2, 3 | AWG 26–28 | GPIO |
| Controller switches | D2, D11, D12, D13 | Toggle/buttons | AWG 26–28 | INPUT_PULLUP; pull-up to 5 V internally |
| Controller joysticks | A0–A3 | ADC inputs | AWG 26–28 | Analog; shielded preferred for noise immunity |

---

## 6. Power Analysis

### 6.1 Battery Specification

| Parameter | Value | Source |
|-----------|------:|--------|
| Capacity | 2200 mAh | Schematic BT1 label |
| Cells | 3S LiPo | 11.1 V nominal, 12.6 V full, 9.0 V empty |
| C-rating | 30C | Datasheet |
| Max continuous discharge | 66 A | CALCULATED (30 × 2.2) |
| Voltage under load (est.) | ~10.5–12.0 V | ESTIMATE |

### 6.2 Servo Current Requirement

| Condition | Current/Servo | Total (18×) | Per UBEC (9×) |
|-----------|-------------:|------------:|--------------:|
| Idle (holding) | ~0.1 A | ~1.8 A | ~0.9 A |
| Normal walking | ~0.5 A | ~9.0 A | ~4.5 A |
| High load (resisted) | ~1.5 A | ~27.0 A | ~13.5 A |
| Stall (blocked) | ~2.5 A | ~45.0 A | ~22.5 A |

*Values from MG996R datasheet typical. Actual values vary by manufacturer.*

### 6.3 UBEC Capacity

| Parameter | Rating | Required (per unit) | Status |
|-----------|--------|-------------------:|--------|
| Output voltage | 6.0 V fixed | 6.0 V | ✅ Match |
| Continuous current | 10 A | ~4.5 A (walking) | ✅ Sufficient (45% load) |
| Peak current | 15 A | ~13.5 A (high load) | ✅ Sufficient (90% of peak) |
| Simultaneous stall (9 servos) | 15 A peak | ~22.5 A | ⚠️ Exceeds rating |

**Verdict:** Each UBEC is adequate for expected operating load. Simultaneous stall of all 9 servos on one rail exceeds the 15 A instantaneous rating — this is a theoretical worst case unlikely in normal operation.

### 6.4 3.3 V Regulator (J29)

| Parameter | Value | Status |
|-----------|------:|--------|
| IC | MP1584EN (buck converter, not LDO) | CONFIRMED by schematic |
| Package | MSOP-8 | CONFIRMED |
| Input range | 4.5–28 V | ✅ Covers 6 V UBEC output |
| Output | Adjustable (set to 3.3 V) | CONFIRMED by +3V3 net label |
| Max output current | 3 A | ✅ Far exceeds nRF24 need |
| nRF24 TX current (PA+LNA) | ~110 mA | CONFIRMED |
| Efficiency | >90% | CONFIRMED |

The MP1584EN is a switching buck converter. It is efficient at the ~110 mA nRF24 load, producing negligible heat compared to what an LDO would dissipate (~0.05 W vs ~0.3 W for a linear regulator).

### 6.5 Voltage Drop

Wire resistance per meter (copper, stranded, PVC insulation):

| AWG | Resistance (Ω/m) | At 1 m round-trip @ rated current |
|-----|-----------------:|----------------------------------:|
| 12  | 0.0053 | 0.16 V @ 30 A (theoretical max; fuse limits to 30 A) |
| 14  | 0.0085 | 0.08 V @ 10 A |
| 16  | 0.0135 | 0.06 V @ 5 A |
| 18  | 0.0213 | 0.05 V @ 2.5 A |
| 20  | 0.0339 | 0.02 V @ 1 A |
| 22  | 0.0541 | 0.01 V @ 0.5 A |
| 24  | 0.0856 | 0.01 V @ 0.3 A |
| 26  | 0.136 | 0.01 V @ 0.1 A |
| 28  | 0.216 | 0.01 V @ 0.05 A |

**Estimated voltage drops (design basis, actual lengths TBD):**

| Stage | Current | Wire | Est. Length | Expected Drop | Acceptable? |
|-------|--------:|------|-----------:|-------------:|:-----------:|
| Battery → Distribution (main bus) | ≤30 A | AWG 12 | ~0.5 m | ~0.08 V | ✅ Yes |
| Distribution → UBEC #1 | ≤10 A | AWG 14 | ~0.3 m | ~0.03 V | ✅ Yes |
| Distribution → UBEC #2 | ≤10 A | AWG 14 | ~0.3 m | ~0.03 V | ✅ Yes |
| UBEC output → Servo rail A | ≤9 A | AWG 14 | ~0.5 m | ~0.04 V | ✅ Yes |
| UBEC output → Servo rail B | ≤9 A | AWG 14 | ~0.5 m | ~0.04 V | ✅ Yes |
| Servo rail → Rear servos (RR, LR) | ≤2.5 A | AWG 20 | ~0.8 m | ~0.05 V | ✅ Yes |
| nRF24 +3V3 from J29 | ≤0.11 A | AWG 26–28 | ~0.15 m | <0.01 V | ✅ Yes |

**⚠️ Final voltage-drop validation requires actual cable length and measured/validated load current.** The above estimates assume typical harness lengths. If wire runs exceed expectations (e.g., battery mounted far from distribution point), upgrade to AWG 10 for the main path or AWG 12 for UBEC feeds.

**Key concern:** The dominant voltage drop occurs on the servo rail bus under transient load (multiple servos moving simultaneously). The 10000 µF bulk capacitors (C1, C2) on each rail suppress the high-frequency component of this drop. For low-frequency sag during sustained high load, ensure the AWG 14 rail wires are as short as practical.

### 6.6 Estimated Runtime

| Condition | Battery Current | Runtime |
|-----------|---------------:|--------:|
| Idle (holding) | ~1.0 A | ~130 min (2.2 h) |
| Normal walking | ~3.1 A | ~43 min |
| High load (resisted) | ~8.5 A | ~16 min |

*Runtimes are estimates based on assumed average currents. Actual performance depends on terrain, load, and battery condition.*

---

## 7. Communication System

### 7.1 nRF24 Architecture

Dual nRF24L01+ PA+LNA modules form a point-to-point link:

- **Transmitter (controller):** Arduino Uno, CE=D9, CSN=D10
- **Receiver (robot):** Arduino Mega, CE=D2, CSN=D3
- **Pipe address:** `0xE8E8F0F0E1LL` (identical on both sides)
- **Data rate:** Default 1 Mbps (RF24 library default)
- **Output power:** 0 dBm (PA+LNA)

### 7.2 SPI Interface

| Signal | Robot (Mega) | Controller (Uno) |
|--------|-------------|-----------------|
| SCK | D52 (hardware) | D13 (hardware) |
| MOSI | D51 (hardware) | D11 (hardware) |
| MISO | D50 (hardware) | D12 (hardware) |
| CE | D2 (GPIO) | D9 (GPIO) |
| CSN | D3 (GPIO) | D10 (GPIO, hw SS) |

### 7.3 Packet Structure

10 integers (20 bytes) transmitted at ~100 Hz:

| Index | Source | Used by Robot? |
|:-----:|--------|:--------------:|
| 0 | Joystick 1 X (A0) | ✅ Direction |
| 1 | Joystick 1 Y (A1) | ❌ Unused |
| 2 | Joystick 2 X (A2) | ❌ Unused |
| 3 | Joystick 2 Y (A3) | ✅ Rotation |
| 4 | Potentiometer 1 (A4) | ❌ Unused |
| 5 | Potentiometer 2 (A5) | ❌ Unused |
| 6 | Toggle switch 1 (D2) | ❌ Unused |
| 7 | Toggle switch 2 (D3) | ❌ Unused |
| 8 | Joystick button 1 (D12) | ❌ Unused |
| 9 | Joystick button 2 (D13) | ❌ Unused |

Direction threshold: `< 200` = backward, `> 800` = forward.
Rotation threshold: `< 200` = rotate left, `> 800` = rotate right.

### 7.4 Protocol Notes

- No ACK or handshake — best-effort UDP-style delivery
- Robot polls `radio.available()` every loop (~100 Hz)
- Robot ignores indices 1,2,4,5,6,7,8,9 (only uses 0 and 3)
- Serial debug at 9600 baud on both sides

---

## 8. Mechanical Integration

### 8.1 3D Model Inventory

| Part | File | Size | Qty | Role |
|------|------|-----:|----:|------|
| Body | `Body.stl` | 1.7 MB | 1 | Main chassis lower body |
| Upper Body | `Upper_Body.stl` | 455 KB | 1 | Top shell / cover |
| Leg A | `Leg_A.stl` | 142 KB | 3 | Right-side legs (RF, RM, RR) |
| Leg B | `Leg_B.stl` | 141 KB | 3 | Left-side legs (LF, LM, LR) |
| Leg C | `Leg_C.stl` | 384 KB | 0 | Legacy — unused in final design |
| Shaft | `Shaft.stl` | 50 KB | 18 | Joint linkages |
| Washer | `Washer.stl` | 28 KB | multiple | Spacers / structural washers |
| Controller Body | `Controller Body.stl` | 624 KB | 1 | Remote housing |
| Controller Upper | `Controller Upper.stl` | 216 KB | 1 | Remote top cover |
| Assembly | `Hexapod+3MF.3mf` | 3.9 MB | 1 | Complete assembled model |

### 8.2 Servo Placement

Each leg has 3 servos at coxa, femur, and tibia joints. Leg types A and B are mirror images for left/right symmetry.

### 8.3 Electronics Placement

| Component | Location | Mounting |
|-----------|----------|----------|
| Arduino Mega | Main body, center | 4× M3 standoffs, ~20 mm above floor |
| UBEC #1 (J8) | Right side chassis | 3M tape or slot |
| UBEC #2 (J9) | Left side chassis | 3M tape or slot |
| nRF24 module | Top shell, near edge | Bracket or slot, antenna clearance required |
| Battery | Bottom chassis | Strap or pocket, balance connector accessible |

### 8.4 Cable Routing

- 18 servos × 3 wires = 54 wires entering the body
- Cable channels designed into 3D model
- Rear leg wires (RR, LR) are longest — prioritize thick gauge
- Moving joints require flex-rated wire or strain relief

**Wiring gauge summary by zone:**

| Zone | Wire Type | Recommended Gauge | Rationale |
|------|-----------|------------------:|-----------|
| Battery harness (BT1 → SW1 → F1 → distribution) | Power main | AWG 12 | Highest current path (≤30 A); minimizes voltage drop and heating |
| Distribution → UBEC inputs | Power feed | AWG 14 | 10 A per UBEC; adequate margin for transients |
| UBEC output → Servo rail bus | Power distribution | AWG 14 | Parallel bus topology; each rail carries 9 servo currents |
| Servo rail → Individual servos | Servo branches | AWG 20 | Single servo current (~0.5 A walk, ~2.5 A stall); flexible for joint movement |
| nRF24 +3V3 rail | RF power | AWG 26–28 | Low current (~0.11 A peak); short runs |
| All signal wires (PWM, SPI, LCD, joystick) | Signal | AWG 26–28 | Logic-level; flexibility and routing ease prioritized over ampacity |

**Parallel bus rule for servo power:** Distribute servo VCC in parallel from the rail bus, not in series (daisy-chain). A daisy-chain topology causes cumulative voltage drop — the rear servos (RR, LR) would see significantly lower voltage than the front servos (RF, RM), degrading torque and causing inconsistent gait. Each servo branch should connect directly to the rail bus with its own AWG 20 wire.

**Color coding:** Red = VCC (+), Brown = GND (−), Orange = Signal (PWM/data). Standardize across all harnesses.

**Flex-rated wire:** Use silicone-insulated stranded wire (e.g., 30 AWG × 28 AWG multi-cable) for all moving joint connections (coxa, femur, tibia). Solid-core wire will fatigue and break at repeated bend cycles.

---

## 9. Firmware Integration

### 9.1 Robot Firmware (`Hexapod_Arduino.ino`)

```cpp
// Pin mapping
#define CE 2
#define CS 3
RF24 radio(CE, CS);
const uint64_t pipe = 0xE8E8F0F0E1LL;

// IK/FK link lengths (mm)
const float COXA_LENGTH    = 38.0;
const float FEMUR_LENGTH   = 86.25;
const float TIBIA_LENGTH   = 160.5;

// Gait parameters
const float STEP_LENGTH    = 60.0;
const float STEP_HEIGHT    = 100.0;
const float DEFAULT_Z      = -40.0;
const float WALK_SMOOTHING = 0.4;
const float ROTATION_STEP  = DEG_TO_RAD(15.0);

// Leg definitions: (coxa_pin, femur_pin, tibia_pin, origin_x, origin_y)
Leg legs[6] = {
  Leg(28, 29, 30,  100.94, -57.11),   // RF
  Leg(25, 26, 27,    0.0, -105.72),   // RM
  Leg(22, 23, 24, -100.94, -57.11),   // RR
  Leg(31, 32, 33, -100.94,  57.11),   // LR
  Leg(34, 35, 36,    0.0,  105.72),   // LM
  Leg(37, 38, 39,  100.94,  57.11)    // LF
};
```

- Control protocol: `radioData[0]` = direction, `radioData[3]` = rotation
- Tripod gait with phase offset 0.5 between odd/even legs
- Loop period: 10 ms (100 Hz)
- Coxa angle constraint: 45°–135° (servo writes `90 + angle`)

### 9.2 Controller Firmware (`Controller_Arduino_Code.ino`)

```cpp
// LCD
const int rs = 3, en = 4, d4 = 5, d5 = 6, d6 = 7, d7 = 8;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

// Joysticks
const int x_pin = A0, y_pin = A1;   // Joystick 1
const int a_pin = A2, b_pin = A3;   // Joystick 2
const int pt1_pin = A4, pt2_pin = A5; // Potentiometers

// Switches (relocated 2026-09-14 to resolve LCD conflicts)
const int sw1_pin = 12, sw2_pin = 13;  // Joystick buttons
const int tg1_pin = 2, tg2_pin = 11;  // Toggle switches

// nRF24
RF24 transmitter(9, 10);  // CE=D9, CSN=D10
const uint64_t kanal = 0xE8E8F0F0E1LL;
```

- Transmits 10 integers at ~100 Hz
- LCD shows startup name and uptime (has ghosting bug — line not cleared)

### 9.3 Hardware Dependencies

| Dependency | Detail |
|------------|--------|
| RF24 library | Required on both boards (TMRh20 version) |
| Servo library | Built into Arduino IDE |
| SPI library | Built into Arduino IDE |
| LiquidCrystal | Built into Arduino IDE (controller only) |
| nRF24 power | Robot: J29 MP1584EN buck → 3.3 V. Controller: Uno 3.3 V pin (insufficient for PA/LNA) |

### 9.4 Known Firmware/Hardware Conflicts

See §12.1 for the controller pin conflict. The robot firmware has no known conflicts.

---
![1789623778649](image/documentation/1789623778649.png)
## 10. Safety & Protection

### 10.1 Main Fuse

F1: ATM-30 (green, 30 A fast-acting blade fuse) on the positive rail between switch and UBECs. Protects against catastrophic short circuits. Rating provides ~2.7× margin above total system worst-case draw (~11 A from battery at 12 V).

### 10.2 Main Power Switch

SW1: KCD1 rocker switch on the positive rail, upstream of the fuse. When OFF, the entire circuit is de-energized. Previously positioned on the negative rail (safety hazard) — resolved in schematic v1.0.

### 10.3 Bulk Capacitors

C1 and C2: 10000 µF / 16 V electrolytic capacitors across each UBEC output rail. Suppress transient current spikes from servo movement. Location: physically close to UBEC outputs.

### 10.4 Reverse Polarity

No reverse polarity protection is implemented. Connecting the battery backwards will damage components. **Always verify polarity before connecting the battery.**

### 10.5 Wiring Safety

- Use AWG 12 for main battery path (BT1 → SW1 → F1 → distribution) — highest current, lowest resistance
- Use AWG 14 for UBEC feeds and servo rail distribution — rated for 10 A per UBEC with margin
- Use AWG 20 for individual servo branches — handles single-servo stall current with flex for moving joints
- Use AWG 26–28 for all signal wiring (PWM, SPI, logic) — low current, prioritizes flexibility
- Use AWG 22–24 for low-current power feeds (Arduino VIN, J29 input)
- Secure all connections; avoid stress on solder joints
- Route servo signal wires away from power wires where possible to minimize EMI
- Use flex-rated silicone wire (stranded, not solid-core) at all moving joint connections
- Parallel bus topology for servo VCC — never daisy-chain servo power from one leg to the next
- Verify connector current ratings exceed wire ampacity at every high-current junction

**Ampacity reference (copper, PVC insulation, ambient 30 °C):**

| AWG | mm² | Ampacity (chassis wiring) | Typical use |
|-----|----:|--------------------------:|-------------|
| 12  | 3.31 | 20 A | Battery main, fuse input |
| 14  | 2.08 | 15 A | UBEC feeds, servo rail bus |
| 16  | 1.31 | 10 A | — |
| 18  | 0.82 | 7 A | — |
| 20  | 0.52 | 4 A | Individual servo branches |
| 22  | 0.33 | 2.2 A | Arduino VIN feed |
| 24  | 0.21 | 1.4 A | Buck converter input |
| 26  | 0.13 | 0.9 A | nRF24 3.3 V, signals |
| 28  | 0.08 | 0.5 A | Signal wiring |

**⚠️ Design recommendation only:** These ampacity values are from standard chassis-wiring tables. Actual rating depends on insulation type, bundling, ambient temperature, and airflow. Connector current ratings must also be verified — if a connector is rated below the wire ampacity, the connector becomes the limiting factor.

### 10.6 Pre-Power Checklist

Before applying power, verify (battery disconnected):

| # | Check | Status |
|---|-------|:------:|
| 1 | No VCC ↔ GND shorts (multimeter continuity) | ☐ |
| 2 | nRF24 VCC = 3.3 V at J28 pin 1 (measure after power) | ☐ |
| 3 | Fuse F1 installed (ATM-30, green) | ☑ |
| 4 | Bulk capacitors C1, C2 installed with correct polarity | ☐ |
| 5 | All 18 servo signal wires on correct Arduino pins (D22–D39) | ☐ |
| 6 | nRF24 CE=D2, CSN=D3 confirmed | ☐ |
| 7 | All grounds common (servo GND ↔ Arduino GND ↔ radio GND) | ☐ |
| 8 | No exposed conductors touching | ☐ |
| 9 | Battery polarity correct (red=+, black=−) | ☐ |
| 10 | Switch SW1 in OFF position | ☐ |
| 11 | Controller pin conflict resolved (switches on D2/D11/D12/D13) | ☑ |
| 12 | All power wires match specified gauge (AWG 12/14/20 per §5.5) | ☐ |
| 13 | All signal wires are AWG 26–28 flex wire | ☐ |
| 14 | Servo power distributed in parallel bus, not daisy-chain | ☐ |
| 15 | Controller nRF24 has adequate 3.3 V supply (external regulator if PA/LNA) | ☐ |

---

## 11. Verification & Validation

### 11.1 Schematic Verification

All 18 servo connectors (J10–J27), nRF24 module (J28), 3.3 V regulator (J29), 2× UBEC (J8, J9), fuse (F1), switch (SW1), and 2× bulk capacitor (C1, C2) present in `schematic.kicad_sch`. No duplicate reference designators.

### 11.2 Power Verification

| Check | Expected | Method |
|-------|---------|--------|
| Battery open-circuit voltage | 11.1–12.6 V | Multimeter |
| UBEC #1 output | 6.0 V ±5% | Multimeter at J8 VOUT+ |
| UBEC #2 output | 6.0 V ±5% | Multimeter at J9 VOUT+ |
| nRF24 VCC (J28 pin 1) | 3.3 V ±5% | Multimeter |
| No VCC-GND short | ∞ Ω | Multimeter continuity |

### 11.3 Communication Verification

Upload firmware to both boards. Controller serial output should show 10 space-separated values changing with joystick movement. Robot serial output should echo received radio data. Move joysticks — robot should respond to forward/backward and rotation.

### 11.4 Servo Verification

Test incrementally: 1 servo → 1 leg (3 servos) → one side (9 servos) → all 18 servos. Monitor 6 V rail voltage during each stage — should stay above 5.4 V under load.

### 11.5 Full-System Test

With all systems connected, run short gait cycles (5 s on, 10 s off). Monitor: battery voltage, 6 V rail voltage, component temperatures. Abort if voltage drops below 5.0 V on servo rail, any component exceeds 60 °C, or Arduino resets.

---

## 12. Known Issues & Open Items

### 12.1 Critical Blockers

| ID | Issue | Evidence | Risk | Status | Required Action |
|----|-------|----------|------|--------|----------------|
| C1 | Controller pin conflict: LCD (D3–D8) shares pins with switches (D2–D5) | `Controller_Arduino_Code.ino` lines 22–48 | Controller non-functional | ✅ RESOLVED | Switches relocated to D2, D11, D12, D13 (no overlap with LCD D3–D8 or nRF24 D9–D10). Verified against schematic v1.0. |
| C2 | Controller nRF24 powered from Uno onboard 3.3 V LDO (~50 mA rated) but PA+LNA draws ~110 mA | Uno spec sheet; nRF24 datasheet | Regulator overload, unstable radio | ❄️ DEFERRED — CONTROLLER FREEZE (2026-11-15); still OPEN | Add external 3.3 V regulator (e.g., AMS1117-3.3) for controller nRF24. **Not a robot prerequisite — do not block core development.** |

### 12.2 High Priority

| ID | Issue | Evidence | Risk | Status | Required Action |
|----|-------|----------|------|--------|----------------|
| H1 | No reverse polarity protection | Schematic has no diode/MOSFET on battery input | Battery reversed → component damage | 🔴 OPEN | Add Schottky diode (SB560) or ideal diode controller on battery positive rail. |
| H2 | No undervoltage lockout | No brown-out circuit in schematic | Battery deep-discharge damages cells | 🟡 OPEN | Add UVLO circuit or software brown-out detection via ADC on battery voltage. |
| H3 | Servo power daisy-chain | No parallel bus topology documented | Voltage drop on rear servos (RR, LR) | ✅ RESOLVED | Parallel bus topology specified in §5.7 and §8.4. AWG 14 rail bus with AWG 20 individual branches. |

### 12.3 Medium Priority

| ID | Issue | Risk | Status | Required Action |
|----|-------|------|--------|----------------|
| M1 | No battery voltage monitoring | Cannot detect low battery in field | 🟡 OPEN | Add voltage divider to A6/A7 with low-battery alert. |
| M2 | 8 of 10 controller channels unused | Wasted hardware potential | ❄️ DEFERRED — CONTROLLER FREEZE (2026-11-15); still OPEN | Implement side-movement, speed control, or gait selection. Controller-only — not a robot prerequisite. |
| M3 | No LED status indicators | Hard to debug in field | 🟡 OPEN | Add RGB LED for power/comm/battery status. |
| M4 | LCD ghosting bug | Stale digits on second line | ❄️ DEFERRED — CONTROLLER FREEZE (2026-11-15); still OPEN | Clear line with spaces before each `lcd.print()`. (Controller LCD — deferred. Low priority if LCD is removed per C1.) |

### 12.4 Low Priority

| ID | Issue | Status |
|----|-------|--------|
| L1 | No telemetry (IMU, velocity) | OPEN |
| L2 | No manual servo test mode | OPEN |
| L3 | No physical emergency stop | OPEN |

### 12.5 Unknowns Requiring Measurement

| ID | Question | How to Resolve | Status |
|----|----------|---------------|--------|
| U1 | Actual MG996R stall current (measured) | Measure with ammeter | UNKNOWN |
| U2 | Servo wire gauge | Check wire specification or measure resistance | DESIGN-DEFINED |
| U3 | Main power cable gauge | Check cable specification | DESIGN-DEFINED |
| U4 | KCD1 switch DC current rating | Check switch datasheet | UNKNOWN |
| U5 | nRF24 antenna placement in final assembly | Physical inspection | UNKNOWN |
| U6 | Actual cable lengths in final harness | Measure after assembly | UNKNOWN |
| U7 | Voltage drop at furthest servo under load | Measure under Step 7 of §13.4 | UNKNOWN |
| U8 | Connector current ratings at each junction | Check component datasheets | UNKNOWN |
| U4 | KCD1 switch DC current rating | Check switch datasheet | UNKNOWN |
| U5 | nRF24 antenna placement in final assembly | Physical inspection | UNKNOWN |

---

## 13. Assembly & Commissioning

### 13.1 Mechanical Assembly

1. Print all parts (PETG recommended for load-bearing leg parts)
2. Assemble leg joints: insert shafts, secure with washers and servos
3. Mount servos to legs; align servo horns to 90° before mounting
4. Assemble body: lower chassis + upper shell
5. Verify 6 legs × 3 DOF = 18 servos match mechanical assembly

### 13.2 Electrical Assembly

1. Mount Arduino Mega on standoffs in body
2. Mount UBEC #1 (right) and UBEC #2 (left) on chassis
3. Install ATM-30 fuse in 3D-printed holder on positive rail
4. Install KCD1 rocker switch on positive rail (upstream of fuse)
5. Connect bulk capacitors C1, C2 across each UBEC output
6. Wire nRF24 module: CE=D2, CSN=D3, SPI=D50–D52, VCC from J29 +3V3, GND common
7. Wire MP1584EN (J29): input from 6 V rail, output to +3V3 net
8. Connect all 18 servos to D22–D39 per §5.2
9. Common all grounds

### 13.3 Wiring Sequence

Follow §5.5 for wire gauge recommendations. Color code: Red = VCC, Brown = GND, Orange = Signal.

**Wiring order (highest-current first):**

1. **Main power harness (AWG 12):** Battery → KCD1 switch → ATM-30 fuse → distribution point. Verify continuity and no shorts before proceeding.
2. **UBEC feeds (AWG 14):** Distribution → UBEC #1 VIN+, Distribution → UBEC #2 VIN+. Route separately to avoid coupling.
3. **Servo rails (AWG 14):** UBEC #1 VOUT+ → right servo rail bus, UBEC #2 VOUT+ → left servo rail bus. Install bulk capacitors C1, C2 across each rail immediately at the UBEC output.
4. **Individual servo branches (AWG 20):** From rail bus to each servo V+ and GND. **Parallel topology only** — no daisy-chaining. Label each wire by leg/joint (e.g., "RF-coxa-VCC", "RF-coxa-GND", "RF-coxa-SIG").
5. **Arduino power (AWG 22–24):** Rail bus → Mega VIN, rail bus → J29 (MP1584EN) VIN.
6. **nRF24 +3V3 (AWG 26–28):** J29 VOUT → J28 pin 1. Add 100 nF ceramic decoupling capacitor (C3/C4) at J28.
7. **Signal wiring (AWG 26–28):** Servo PWM (D22–D39), nRF24 SPI/CE/CSN (D2, D3, D50–D52). Keep signal wires routed away from high-current servo power wires.
8. **Controller wiring:** Uno → nRF24 (CE=D9, CSN=D10, SPI=D11–D13), LCD (D3–D8), joysticks (A0–A3), switches (D2, D11, D12, D13). Verify controller nRF24 has adequate 3.3 V supply.
9. **Grounding:** Connect all servo GND wires, Arduino GND, nRF24 GND, UBEC GND, and capacitor negatives to a common ground point. Verify low resistance (<0.1 Ω) between all ground points.

**Verification after wiring:** Before powering on, measure resistance between VCC and GND at each rail section. Expected: >10 kΩ (no shorts). Measure resistance along each power path to confirm continuity.

### 13.4 First Power-On

**DO NOT skip steps. Power up incrementally.**

```
Step 1: Logic only (battery connected, servo power disconnected)
  - Verify: Arduino LED on, Serial output at 9600 baud
  - Verify: nRF24 VCC = 3.3 V at J28 pin 1
  - Verify: No overheating components

Step 2: nRF24 communication test
  - Upload firmware to both boards
  - Power controller, check serial for joystick values
  - Move joysticks, verify radioData[0] and radioData[3] change on robot

Step 3: Single servo test
  - Connect only Servo 1 (RF Coxa, D28)
  - Verify neutral position (90°) on startup
  - Verify 6 V rail stays above 5.4 V

Step 4: One leg test (3 servos)
  - Connect RF leg (D28, D29, D30)
  - Run sweep test
  - Monitor 6 V rail voltage

Step 5: One side test (9 servos)
  - Connect all Right-side servos (D22–D30)
  - Run gait test at low speed
  - Monitor: rail voltage, servo temperature, Arduino stability

Step 6: All 12 servos
  - Connect all servos except LF leg
  - Run gait test
  - Monitor: UBEC temperature, voltage sag

Step 7: Full load (all 18 servos)
  - Connect all servos
  - Place robot on stable surface
  - Run short gait cycles (5 s on, 10 s off)
  - Monitor: battery voltage, rail voltage, component temperatures
  - ABORT if: rail voltage drops below 5.0 V, any component >60 °C, Arduino resets
```

### 13.5 Troubleshooting

| Symptom | Possible Cause | Action |
|---------|---------------|--------|
| Robot doesn't power on | Fuse blown, switch OFF, loose connection | Check fuse, switch position, continuity |
| Servos twitch/jitter | Power sag, noise on signal line | Check 6 V rail under load, add decoupling |
| nRF24 communication fails | Wrong pipe address, CE/CSN wrong, 3.3 V missing | Verify pipe address, check pins, measure 3.3 V |
| Arduino resets under load | Voltage sag on VIN, insufficient bulk capacitance | Check rail voltage, verify C1/C2 polarity |
| Controller LCD shows garbled text | Pin conflict with switches | Resolve C1 conflict first |

---

## 14. Design Decisions

### 14.1 Dual UBEC vs Single XL4016

**Decision:** Use 2× Hobbywing UBEC-10A (6.0 V fixed) instead of 1× XL4016 adjustable buck.

**Reason:** XL4016's realistic continuous current with passive cooling is ~4–5 A (TO-220 thermal limitation). 18× MG996R at 6 V walking current (~9 A total) exceeds this. Dual UBEC provides 20 A total continuous with proper thermal management (metal housing).

**Alternative considered:** Single high-current buck converter (e.g., MP1584EN in parallel configuration).

**Why rejected:** Complex to implement safely; UBEC is a proven, off-the-shelf solution with built-in protection.

**Current implementation:** J8 and J9, each feeding 9 servos at 6.0 V.

### 14.2 6.0 V Servo Rail vs 5.0 V

**Decision:** Set UBEC output to 6.0 V.

**Reason:** MG996R rated 4.8–7.2 V. At 6.0 V, torque is ~25% higher than at 5.0 V. Current draw increases ~30%, but remains well within UBEC 10 A headroom at normal walking loads (~4.5 A per UBEC).

### 14.3 MP1584EN Buck for nRF24 3.3 V

**Decision:** Use MP1584EN switching buck converter (J29) instead of LDO.

**Reason:** nRF24 PA+LNA draws ~110 mA during TX. An LDO dropping 6 V → 3.3 V at 110 mA would dissipate (6−3.3) × 0.11 = 0.3 W — manageable but inefficient. The MP1584EN buck is >90% efficient, dissipating ~0.03 W, and provides ample current headroom (3 A rated).

**Alternative considered:** AMS1117-3.3 LDO.

**Why rejected:** LDO inefficiency and thermal output unnecessary when a buck converter is already specified in the schematic.

**Current implementation:** J29 MP1584EN, MSOP-8 package, input from 6 V rail, output to +3V3 net feeding nRF24.

### 14.4 Fuse Placement

**Decision:** ATM-30 30 A fast-acting fuse on positive rail, downstream of switch.

**Reason:** Protects against catastrophic short circuits. 30 A provides ~2.7× margin above total system worst-case draw while still clearing fault currents. Fast-acting type matches automotive blade fuse standards for low-voltage DC circuits.

### 14.5 Switch on Positive Rail

**Decision:** KCD1 rocker switch on positive rail (resolves previous issue where switch was on negative rail).

**Reason:** When switch is OFF on the positive rail, the entire circuit (including UBEC input capacitors) is de-energized. Previous negative-rail placement left the circuit live on the positive side — a safety hazard.

---

## 15. References

### 15.1 Source Files

| File | Path | Role |
|------|------|------|
| Robot firmware | `Hexapod_Arduino/Hexapod_Arduino.ino` | Primary source of truth for pin mapping, IK/FK, gait |
| Controller firmware | `Controller_Arduino_Code/Controller_Arduino_Code.ino` | Primary source for controller pin mapping, protocol |
| KiCad schematic | `circuit-diagram/schematic/schematic.kicad_sch` | Primary source for electrical connections, component references |
| Visual schematic | `circuit-diagram/circuit_diagram_hexabot.svg` | Human-readable diagram |
| Schematic audit | `circuit-diagram/schematic/AUDIT_REPORT.md` | Automated ERC and connectivity verification |
| Electrical audit | `ELECTRICAL_DESIGN_AUDIT_REPORT.md` | Cross-verification results |

### 15.2 Datasheets

| Component | File |
|-----------|------|
| MG996R Servo | `component-datasheets/0900766b813d6b80.pdf` |
| UBEC 10A-Car | `component-datasheets/UBEC10ACar.pdf` |
| ATM-30 Fuse | `component-datasheets/8790.pdf` |
| ESMG160 Capacitor | `component-datasheets/ESMG160ELL103MMP1S _ Nippon Chemi-Con Corporation.pdf` |
| MP1584EN Buck | `component-datasheets/MP1584EN-LF-Z.pdf` |
| nRF24L01 | `component-datasheets/nRF24L01_Product_Specification_v2_0.pdf` |
| CC0805 Ceramic Cap | `component-datasheets/CC0805KRX7R9BB104.pdf` |
| Arduino Mega 2560 | `component-datasheets/A000067-datasheet.pdf` |

### 15.3 External References

- RF24 library documentation: https://github.com/tmrh20/RF24
- Arduino Servo library: https://www.arduino.cc/reference/en/libraries/servo/
- KiCad 10.0: https://www.kicad.org/

---

## 16. Change Log

| Date | Version | Change |
|------|---------|--------|
| 2026-11-15 | 2.2 | **Controller Freeze established.** Marked the entire Remote Controller subsystem as FROZEN — NON-BLOCKING — DEFERRED (new §1.4 Controller Freeze Status + header banner). Controller is now an optional future subsystem, not a current priority or dependency. Deferred controller issues C2, M2, M4 re-tagged `DEFERRED — CONTROLLER FREEZE` (still OPEN, not fixed). Priority rule P0/P1/P2 applied: robot core (P0) and core validation (P1) proceed independently; all controller work is P2/deferred. Created `CONTROLLER_FREEZE.md` (authoritative notice + resume authorization). No controller firmware/schematic code or hardware was modified; no unrelated sections rewritten. |
| 2026-09-16 | 2.1 | Added comprehensive wiring gauge specifications: AWG ratings for all power paths (battery/main, UBEC feeds, servo rails, individual branches, signal wiring). Added voltage drop estimates, ampacity reference table, parallel bus topology rule, flex wire requirements, and wiring sequence. Updated status to READY FOR POWER-ON. Resolved C1 pin conflict documentation. |
| 2026-09-14 | 2.0 | Complete restructure per user request. New section hierarchy per technical documentation standard. J29 correctly identified as MP1584EN buck converter (not LDO). Historical XL4016/legacy info moved to §14 Design Decisions. Redundant content eliminated. Single source of truth (§1.2) added. Confidence levels applied throughout. |
| 2026-09-14 | 1.10 | Added 3D design section, firmware appendices. |
| 2026-09-14 | 1.7 | Updated to reflect schematic v1.0 (dual UBEC, J29 regulator, fuse, bulk caps). Controller pin conflict (C5) remains blocker. |
| 2026-09-13 | 1.6 | Final electrical audit. 4 prior critical issues RESOLVED; new critical issue C5 (controller pin conflict). |
| 2026-09-11 | 1.5 | C4 RESOLVED: Bulk capacitors added. |
| 2026-09-11 | 1.4 | C3 RESOLVED: ATM-30 fuse added. |
| 2026-09-10 | 1.3 | XL4016 replaced with dual UBEC 10A-Car. |
| 2026-09-10 | 1.0 | Initial comprehensive electrical audit. |
