# Octara Bio: pocket ultrasound (échographe de poche)

An open hardware design of a handheld diagnostic ultrasound system. It has three parts:
- a **dual-head probe** (linear 7.5 MHz + convex 3.5 MHz);
- a **pocket display unit** on a 1.5 m USB 3 cable;
- a **transport kit** with four more probes and a fitted case.

Every part is modelled in 3D at its real size. Every chip uses the manufacturer's drawing (document and page named in the parts list). The acoustics, imaging, power and heat are calculated, and the image is simulated.

![System](media/renders/ECHO_01_hero_systeme.png)



*Version française : [README.fr.md](README.fr.md)*

## What is inside

| | |
|---|---|
| **Linear head** | 128 elements, 7.5 MHz, pitch 0.20 mm, elevation focus 20 mm (lens R 10.8 mm) |
| **Convex head** | 128 elements, 3.5 MHz, radius 40 mm, pitch 0.30 mm, elevation focus 60 mm (lens R 32.4 mm) |
| **Acoustic stack** | PZT-5H, 2 matching layers (Desilets), tungsten-epoxy backing, RTV silicone lens. Values in [calc/params.json](calc/params.json) |
| **Probe electronics** | 64 TX/RX channels: 16× HV2701 (256 elements → 64 channels), 2× TI TX7332, 2× TI AFE5832LP, AMD Artix-7 XC7A100T (receive beamformer), Infineon FX3 (USB 3), 2× LT8365 (±60 V) |
| **Display unit** | 5.5" 1080×1920 screen; NXP i.MX 8M Plus + 4 GB LPDDR4 + 64 GB eMMC; Li-ion 1S 23.1 Wh; USB-C PD charging (BQ25895, TPS25751); Wi-Fi/BT (Murata 1MW) |
| **Kit** | Cardiac phased array (64 el., 2.7 MHz), endocavity (6.5 MHz, R10), motorised 3D/4D (FAULHABER AM1524 + MXL belt), passive CW Doppler pencil (2 MHz), rigid case with cut foam |
| **Calculated** | Axial / lateral resolution at focus: 0.15 / 0.32 mm (linear) and 0.33 / 1.62 mm (convex). Penetration about 75 / 162 mm. Up to 94 / 30 frames/s. Full results in [calc/note_de_calcul.md](calc/note_de_calcul.md) |

## Status: what is finished and what is not

| Item | State |
|---|---|
| Mechanics: 90 parts (probes, display unit, case) | **Finished**: STEP + STL for each part, collision checks in [docs/verification](docs/verification) |
| Digital board (probe), 10 layers | **Routed**, 0 errors. Gerber, drill, placement: [hardware/electronics/boards/dig_board](hardware/electronics/boards/dig_board) |
| Charge-port board (display unit), 4 layers | **Routed**, 0 errors. Gerber ready |
| 3D/4D motor board, 4 layers | **Routed**, 0 errors. Gerber ready |
| TX/RX board (probe) | **Placed, not routed.** TI gives the TX7332 pinout only on request. The AFE5832LP ball map comes from a forum schematic and must be checked |
| Main board (display unit) | **Placed, not routed.** The LPDDR4 routing (length and impedance matching) needs a professional PCB designer |
| Firmware and software (FPGA, FX3, application) | **Not written** |
| Calculations and B-mode simulation | Done (see `calc/` and `sim/`) |

The boards were routed by our own scripts, then checked by an independent Gerber reader for spacing, continuity and shorts. Impedance and length matching of the high-speed links are **not** done. Get every board reviewed by a PCB designer before ordering. Details: [docs/composants_reels.md](docs/composants_reels.md) (French).

## Buying the parts

**[docs/PARTS.md](docs/PARTS.md)** lists every orderable part with its manufacturer part number. The complete bills of materials are in [hardware/bom](hardware/bom).

## Repository layout

| Folder | Content |
|---|---|
| `hardware/mechanical/` | One STEP and one STL per part, sorted by sub-assembly; `parts.json` gives name, materials, size, quantity |
| `hardware/electronics/boards/<board>/` | Gerber + drill + pick-and-place (`gerber/`), routing data (`layout/`), parts list (`bom_*.json`), 3D model (`3d/*.step.zip`) |
| `hardware/bom/` | Bills of materials: electronics (by reference designator) and the full kit (with masses) |
| `hardware/source/` | Native CAD projects (Octara Engineer `.oeng`: a zip of `project.json` + exact B-rep solids) |
| `calc/` | Design values (`params.json`), calculation scripts and notes, figures |
| `sim/` | B-mode simulation scripts and results, screen images |
| `tools/cad/` | Scripts that generate the CAD, the boards (footprints from datasheets, router, Gerber writer, checks) and the exports |
| `media/` | Renders and LinkedIn images |
| `docs/` | Parts list, component data, verification logs |

The generator scripts drive a CAD engine through its local API; they document how every part was made. The neutral files (STEP, STL, Gerber, CSV) are all you need to use the design.

## Licences

Copyright © 2026 Sadouk et al. See [LICENSE.md](LICENSE.md):

| Content | Licence |
|---|---|
| Hardware | CERN-OHL-S-2.0 |
| Code | GPL-3.0-or-later |
| Documentation and media | CC BY-SA 4.0 |

Questions, reviews and contributions are welcome through GitHub issues and pull requests.
