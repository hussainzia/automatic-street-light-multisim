# Automatic Street Lighting System (LDR + Transistor)

An automatic street light that switches **ON in darkness** and **OFF in daylight** using a Light Dependent Resistor (LDR) and a 2N2222A NPN transistor switch. Designed and simulated in **NI Multisim 14.3**.

Open Ended Lab, Applied Physics Lab (GSL-113), Bahria University Karachi Campus, BS(RIS).

![Multisim schematic](images/multisim_schematic.png)

## How it works

1. The LDR (R1) and a 100 kΩ resistor (R4) form a **voltage divider** across the 12 V supply.
2. In daylight the LDR has low resistance, so the divider voltage stays below about 0.7 V and the transistor is **OFF**.
3. In darkness the LDR's resistance rises, so the divider voltage rises, base current flows through R2, Q1 **saturates**, and the LED (street lamp) turns **ON**.

```
V_node = Vcc × R_LDR / (R4 + R_LDR)
I_LED  = (Vcc − V_F − V_CE(sat)) / R3 = (12 − 1.83 − 0.15) / 1 kΩ ≈ 10 mA
```

## Components

| Ref | Component | Value | Purpose |
|-----|-----------|-------|---------|
| V1 | DC supply | 12 V | Power |
| U1 | Fuse | 1 A | Short-circuit protection |
| R1 | LDR (simulated with a variable resistor) | 100 kΩ | Light sensor |
| R4 | Resistor | 100 kΩ | Voltage divider with the LDR |
| R2 | Resistor | 1 kΩ | Base current limit |
| Q1 | NPN transistor | 2N2222A | Switch |
| R3 | Resistor | 1 kΩ | LED current limit |
| LED1 | Yellow LED | ~1.8 V | Street lamp |

> Multisim 14.3 has no LDR model, so R1 is a 100 kΩ variable resistor. Press **A** / **Shift+A** during simulation to make it darker or brighter.

## Simulation results (Vcc = 12 V)

| LDR (kΩ) | Condition | Divider node | V_CE | LED current | Lamp |
|---:|---|---:|---:|---:|:---:|
| 5 | Bright daylight | 0.569 V | 10.3 V | 0.112 mA | OFF |
| 10 | Dusk | 0.725 V | 1.84 V | 8.38 mA | Partial |
| 15 | Getting dark | 0.752 V | 0.197 V | 10.0 mA | ON |
| 20 | Dark | 0.764 V | 0.176 V | 10.0 mA | ON |
| 30 | Dark | 0.777 V | 0.162 V | 10.0 mA | ON |
| 50 | Night | 0.787 V | 0.154 V | 10.1 mA | ON |
| 100 | Full night | 0.795 V | 0.149 V | 10.1 mA | ON |

The lamp is OFF in bright light and fully ON from about 15 kΩ upwards. The measurements match the hand calculations (0.57 V in daylight, about 10 mA at night).

## Breadboard layout (illustration)

![Breadboard illustration, day and night](images/breadboard_day_night.png)

## Possible improvements

- Use an **LM358 comparator** or a **Schmitt trigger** for a sharp, flicker-free switch at dusk.
- Drive a real lamp through a **relay or MOSFET**, with a **1N4007 flyback diode** across the relay coil.
- Replace R4 with a **potentiometer** so the switching light level can be adjusted.

## Repository contents

| Path | Description |
|------|-------------|
| `images/multisim_schematic.png` | Multisim schematic with probe readings |
| `images/breadboard_day_night.png` | Breadboard illustration (day / night) |
| `report/Automatic_Street_Light_Lab_Report.pdf` | Full lab report |
| `Automatic_Street_Light_OEL.ms14` | Multisim 14.3 design file (open in NI Multisim) |

## Tools

- NI Multisim 14.3 (Education Edition)

---
*The report and illustration were prepared with AI assistance (Claude).*
