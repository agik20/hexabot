# Hexabot Spider

**18-DOF servo-actuated hexapod robot** — 3 DOF per leg × 6 legs, 18× MG996R, wirelessly controlled from a joystick-based remote.

| | |
|---|---|
| Robot MCU | Arduino Mega 2560 |
| Controller MCU | Arduino Uno |
| Actuators | 18× MG996R (3 DOF per leg) |
| Power | 3S LiPo 2200 mAh (9.0–12.6 V) |
| Servo rail | 2× Hobbywing UBEC-10A (6.0 V, 9 servos each side) |
| Wireless | nRF24L01+ PA+LNA 2.4 GHz, pipe `0xE8E8F0F0E1LL` |
| Firmware | [`Hexapod_Arduino/`](Hexapod_Arduino/), [`Controller_Arduino_Code/`](Controller_Arduino_Code/) |
| Schematic | [`circuit-diagram/schematic/schematic.kicad_sch`](circuit-diagram/schematic/schematic.kicad_sch) (KiCad 10.0) |
| Visual | [`circuit-diagram/circuit_diagram_hexabot.svg`](circuit-diagram/circuit_diagram_hexabot.svg) |

> **Status:** READY FOR POWER-ON — controller pin conflict resolved. Controller subsystem is **FROZEN / DEFERRED** (2026-11-15); see [`docs/CONTROLLER_FREEZE.md`](docs/CONTROLLER_FREEZE.md). Core robot development proceeds independently.

## Layout

```
Hexabot Spider/
├── Hexapod_Arduino/            # Robot firmware (.ino) + MIT LICENSE
├── Controller_Arduino_Code/    # Remote firmware (.ino) + MIT LICENSE
├── circuit-diagram/            # KiCad schematic, netlist, rendered SVG/PNG
├── 3D/                         # Printable STL + 3MF parts
├── component-datasheets/       # Verified component datasheets
├── reference-paper/            # 5 PDFs — external research (not project work)
├── archive/                    # Legacy backups (STL zip, code zip, Gerber)
├── image/                      # Documentation images
└── docs/                       # All project docs
    ├── documentation.md        # Technical documentation (authority #5 in hierarchy)
    ├── CONTROLLER_FREEZE.md    # Frozen scope + restrictions
    ├── CHANGELOG_FIXES.md      # Bug fix log (newest first)
    ├── COMPONENT_DATASHEET_AUDIT_REPORT.md
    ├── paper.pdf               # Design paper
    └── document.pdf
```

## Source of truth (authority order)

If any source conflicts, the higher one wins.

1. `circuit-diagram/schematic/schematic.kicad_sch` — current schematic v1.0
2. `Hexapod_Arduino/Hexapod_Arduino.ino` — current robot firmware
3. `Controller_Arduino_Code/Controller_Arduino_Code.ino` — current controller firmware
4. `component-datasheets/` — verified component datasheets
5. `docs/documentation.md` — supplementary technical doc
6. `archive/` — legacy backups (reference only, not authoritative)

## License & attribution

Firmware is **MIT** — see the `LICENSE` files in [`Hexapod_Arduino/`](Hexapod_Arduino/LICENSE) and [`Controller_Arduino_Code/`](Controller_Arduino_Code/LICENSE).

Original authors: **Özgür Toprak Önsoy & Emre Kalem** (Eskişehir, TR, 11/2025). This repo extends their work; upstream attribution is preserved in the source headers.

`reference-paper/` and `docs/paper.pdf` are third-party publications kept for research — **do not redistribute**.

## Contributing / fixes

All bug fixes go into [`docs/CHANGELOG_FIXES.md`](docs/CHANGELOG_FIXES.md) — newest on top, only after verification. See that file's rules at the top.
