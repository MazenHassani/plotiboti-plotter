# PlotiBoti

A DIY pen plotter robot with 3D-printed parts. The STL files are for the motor mounts, gear system, servo arm, and pen holder. The gcode files are ready to print on a Creality Ender 3.

The idea was a low-cost plotter that could draw on paper using a regular pen and stepper motors.

**Built:** 2021-2022

## What's in here
- `*.stl` - 3D printable parts (motor gear, stepper mount, pen nut, servo arm)
- `*.gcode` - Pre-sliced files for Ender 3

---

## 🧩 Parts List (3D Printed)

| File | Description |
|------|-------------|
| `MotorGearV2.stl` | Motor gear — attaches to the NEMA17 shaft to drive belt/rack movement |
| `PenNut.stl` | Pen nut — clamps and holds the pen in the carriage |
| `Servo_and_barrel_V2.stl` | Servo arm/barrel — mounts the SG90 servo for pen lift/lower |
| `StepperMountV2.stl` | Stepper mount — bracket for fixing the NEMA17 motors to the frame |

## 🖨️ Print Settings

All gcode files were sliced for a **Creality Ender 3**.

Recommended settings if re-slicing:
- **Material:** PLA
- **Layer height:** 0.2 mm
- **Infill:** 20%
- **Supports:** Not required for most parts
- **Bed temp:** 60 °C / **Nozzle temp:** 200 °C

## ⚡ Electronics BOM

| Component | Qty | Notes |
|-----------|-----|-------|
| NEMA17 stepper motor | 2 | X and Y axes |
| SG90 micro servo | 1 | Pen lift mechanism |
| Arduino Uno (or Nano) + CNC Shield | 1 | Or any GRBL-compatible board |
| A4988 / DRV8825 stepper drivers | 2 | Fits CNC shield sockets |
| 12V DC power supply | 1 | ≥2A recommended |
| Jumper wires, USB cable | — | For wiring and flashing |

## 💾 Software

- **Firmware:** [GRBL](https://github.com/grbl/grbl) — open-source G-code motion controller for Arduino
- **G-code sender:** [Universal Gcode Sender (UGS)](https://winder.github.io/ugs_website/) — easy GUI to stream gcode to the plotter
- **Vector → Gcode:** [Inkscape](https://inkscape.org/) with the **gcodetools** plugin — converts SVG drawings into plotter-ready gcode

## 🔧 Assembly Order

1. **Print all STL parts** using the provided gcode files (or re-slice to taste)
2. **Mount the stepper motors** onto the frame using `StepperMountV2` brackets
3. **Attach motor gears** (`MotorGearV2`) to the stepper shafts
4. **Mount the servo** using `Servo_and_barrel_V2` for the pen lift mechanism
5. **Secure the pen** in the carriage using `PenNut`
6. **Wire the electronics** — steppers and servo to the CNC shield / GRBL board, connect power supply
7. **Flash GRBL firmware** onto the Arduino ([instructions here](https://github.com/grbl/grbl/wiki/Compiling-Grbl))
8. **Connect via UGS**, configure GRBL steps/mm, and test movement
9. **Load your gcode** and plot!
