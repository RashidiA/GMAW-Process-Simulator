# GMAW Process Window Simulator

**Live app: https://rashidia.github.io/GMAW-Process-Simulator/**

An interactive, browser-only simulator for **GMAW (MIG) weld penetration** on **automotive mild-steel sheet**. It turns the factory Excel "Process Window Simulator" into a web app. It is a single HTML file written in plain JavaScript, with no Python, server, build step or internet connection needed.

Companion to the [Spot Weld Process Simulator](https://github.com/RashidiA/Spot-Weld-Process-Simulator) and the Laser Edge Fillet simulator, and uses the same style of process window, 3D weld lobe and slice views.

## Quick start

1. Easiest: open the live app at <https://rashidia.github.io/GMAW-Process-Simulator/> (no install).
2. Or open `GMAW_Process_Simulator.html` in any modern browser (Chrome, Edge, Firefox, Safari, phone or desktop).
3. Or host it as a static page (for example GitHub Pages); rename the file to `index.html` if you want it to be the default page.

## Calibrated conditions

| Item | Value |
|---|---|
| Process | GMAW (MIG), edge fillet on lap joint |
| Material | Automotive mild-steel sheet |
| Shielding gas | Ar 80% + CO2 20% (information only, not a factor in the formula) |
| Wire diameter | Selectable: 0.8, 0.9 or 1.0 mm (default 1.0 mm) |
| Wire stick-out | Selectable: 9.5 mm (default), 12.7, 15.9, 19.0 or 22.2 mm |

## Model (same as the Excel sheet)

```
P = k * ( I^4 / ( (0.4 * S) * V^2 ) ) ^ 0.333 * 25.4   [mm]
```

| Symbol | Meaning |
|---|---|
| P | Weld penetration, mm |
| I | Weld current, A |
| S | Travel speed, cm/min (x 0.4 is roughly in/min) |
| V | Arc voltage, V |
| k | Wire-diameter constant: 0.00223 (0.8 mm), 0.0019 (0.9 mm), 0.00157 (1.0 mm) |
| 25.4 | Converts inch to mm |

**Stick-out correction** (from the reference table, base 9.5 mm): 12.7 mm gives 11% less penetration, 15.9 mm gives 18%, 19.0 mm gives 24% and 22.2 mm gives 29%. Values between table entries are interpolated.

**Growth in time** (cross-section animation): D(t) = P * sqrt(t / T).

**Check value:** I = 120 A, S = 375 cm/min, V = 25 V, 1.0 mm wire and 9.5 mm stick-out give **0.518 mm**, matching the Excel cell. The 1.0 mm Excel grid values were reproduced within 0.0005 mm.

## Acceptance window

- **Minimum:** 0.30 mm penetration (automotive requirement). Below it there is a risk of lack of fusion.
- **Maximum:** the weld must never penetrate 100% of the sheet, because that can leave a leak path. The default maximum is **70% of sheet thickness** (0.56 mm on 0.8 mm sheet), which reproduces the colours of the factory-proven Excel window. It is adjustable from 40% to 100%.

Both limits are sliders so you can match your own procedure.

## Features

| Tab | What it shows |
|---|---|
| **Process window** | Excel-style grid (current 20-200 A by speed 125-875 cm/min), or a smooth map with limit lines. Green = acceptable, yellow = too low, red = leak risk. Click a cell to set the operating point. |
| **3D window** | Three-parameter weld lobe (current, voltage, speed). The blue surface is the minimum limit, the red surface is the leak limit, and the lobe lies between them. A slice plane can be fixed at voltage, current or speed and moved with a slider. Beside it is the same slice as a 2D map with labelled contours, a colour bar and a click-to-move crosshair. Drag to rotate, scroll or pinch to zoom. |
| **Weld section** | Animated edge-fillet cross-section with a 45-degree torch, concave bead, growing pool and min/max lines. It shows lack of fusion or leak / burn-through. |
| **Slices** | Penetration against current and against speed at the chosen setting. |
| **Model & notes** | Formula, stick-out table and shielding-gas comparison. |

Other features:

- Live readouts: penetration, % of thickness, status, arc energy (kJ/mm) and the acceptable current and speed ranges.
- **Suggest current** button for the selected speed.
- CSV export and print.
- English and Malay (BM), switched with the EN | BM button.
- Works on phones, with no horizontal scroll.

## Inputs

| Input | Range |
|---|---|
| Weld current | 20-200 A |
| Travel speed | 100-900 cm/min |
| Arc voltage | 15-35 V |
| Sheet thickness | 0.5-3 mm |
| Upper sheet thickness | 0.5-3 mm |
| Wire diameter | 0.8 / 0.9 / 1.0 mm |
| Wire stick-out | 9.5-22.2 mm |

## Limitations

- The model is **empirical**, with about **90% agreement** with experiments. It is valid only for the calibrated wire diameters, stick-out values, Ar 80% / CO2 20% gas and mild-steel sheet.
- The 0.8 and 0.9 mm wire constants and the stick-out factors come from the reference table; only the 1.0 mm / 9.5 mm case was checked against the Excel grid.
- The bead and pool shapes in the cross-section are schematic. Only penetration is calculated.
- This is a **teaching and process-development tool, not a welding procedure specification**. Always confirm settings with test welds and destructive testing.

## Files

| File | Purpose |
|---|---|
| `GMAW_Process_Simulator.html` | The whole app (HTML, CSS and JavaScript in one file) |
| `README.md` | This document |

## Author

Asari-Rashidi (RashidiA), for teaching and process development.
