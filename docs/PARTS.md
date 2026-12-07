# Parts to buy

Every orderable part of the design, with its manufacturer part number. Quantities are per probe or per display unit as built in this repository.
The full line-by-line lists are in [hardware/bom/nomenclature_cartes.csv](../hardware/bom/nomenclature_cartes.csv) (electronics, every reference designator) and [hardware/bom/nomenclature_coffret.csv](../hardware/bom/nomenclature_coffret.csv) (every mechanical part of the kit, with masses).
Datasheets are not copied here: get them from the manufacturer with the part number. The column *Drawing read* says which document and page each footprint was taken from.

## Integrated circuits, modules, connectors and other active or special parts

| Manufacturer | Part number | Qty | Board(s) | Package | Drawing read | Note |
|---|---|---|---|---|---|---|
| ams OSRAM | `AS5600-ASOM` | 1 | vol_board | SOIC-8 4.9 x 3.9 | ams DS000365 v1-06 p. 3, 35-36 (lands: IPC-7351 nominal, not given by ams) |  |
| STMicroelectronics | `STM32G031G8U6` | 1 | vol_board | UFQFPN28 (A0B0) 4 x 4 | ST DS12992 rev. 4 p. 33, 104-105 |  |
| Texas Instruments | `DRV8428RTER` | 1 | vol_board | WQFN-16 (RTE0016C) 3 x 3 | TI SLOSE54C p. 3, 46-47 (4219117/B); mark p. 38-40 |  |
| Microchip | `HV2701TQ-G` | 16 | afe_board | TQFP-48 (Y8X) 7 x 7 | Microchip DS20005391E p. 18-20 (C04-300-Y8X) |  |
| Texas Instruments | `AFE5832LPZAV` | 2 | afe_board | NFBGA-289 (ZAV) 15 x 15 | TI MPBG777 (4208156/A) | TI gives the full datasheet (ball map) only on request. The ball map used here (tools/cad/pcb/afe5832lp_balls.json) comes from a schematic posted on TI's E2E forum: **verify it against TI's document before fabrication.** |
| Texas Instruments | `TX7332ZBX` | 2 | afe_board | NFBGA-260 (ZBX0260A) 17 x 11 | TI MPBGAO3 (4223805/A) | TI gives the pinout and design data only on request (ti.com/drr/opn/TX7332-DESIGN). **The TX/RX board is not routed for this reason.** |
| Murata | `GRJ32DR72A225KE11L` | 3 | afe_board | 1210 | Murata reference sheet 2026-06, p. 2 and 27 (end band: 0.3 minimum only) |  |
| Samtec | `QSH-060-01-L-D` | 1 | afe_board | 0.5 mm socket, 2 x 60 + ground | Samtec QSH rev. BJ sheet 1; footprint rev. M |  |
| Analog Devices | `LT8365EMSE#PBF` | 2 | afe_board | MSOP-16E (MSE16(12)) | ADI LT8365 rev. 0 p. 27 (05-08-1871 rev. D) |  |
| Coilcraft | `XAL4030-472MEC` | 2 | afe_board | shielded inductor 4.0 x 4.0 x 3.1 | Coilcraft doc. 806 (02/25/26) p. 4 |  |
| AMD | `XC7A100T-1CSG324C` | 1 | dig_board | CSBGA-324 (CSG324) 15 x 15 | AMD UG475 v1.20 fig. 4-9 |  |
| Infineon | `CYUSB3014-BZXC` | 1 | dig_board | FBGA-121 10 x 10 | Infineon 001-52136 *Z fig. 30; AN70707 |  |
| Winbond | `W25Q128JVEIQ` | 1 | dig_board | WSON-8 (E) 8 x 6 | Winbond W25Q128JV rev. M 10.4; land: IPC-7351B nominal (none published) |  |
| Abracon | `ASTX-H11-40.000MHZ-T` | 1 | dig_board | TCXO 3.2 x 2.5 x 1.0 | Abracon ASTX-H11 (05.13.15) p. 2 |  |
| Abracon | `ASTX-H11-19.200MHZ-T` | 1 | dig_board | TCXO 3.2 x 2.5 x 1.0 | Abracon ASTX-H11 (05.13.15) p. 2 |  |
| Samtec | `QTH-060-03-L-D` | 1 | dig_board | 0.5 mm terminal strip, 2 x 60 + ground | Samtec QTH rev. BS sheet 1, 3; footprint rev. M |  |
| Texas Instruments | `TPS62130RGTR` | 3 | dig_board | VQFN-16 (RGT0016C) 3 x 3 | TI tps62130 p. 40-41 (4222419/E) |  |
| Murata | `DFE252012F-1R0M=P2` | 4 | dig_board, unit_board | metal-alloy inductor 2.5 x 2.0 x 1.2 | Murata J(E)TE243A-0017D-01 p. 1, 5 (no marking) |  |
| Texas Instruments | `TPS7A2033PDBVR` | 1 | dig_board | SOT-23-5 (DBV0005A) | TI tps7a20 p. 56-57 (4214839/K) |  |
| Texas Instruments | `TPS7A2025PDBVR` | 1 | dig_board | SOT-23-5 (DBV0005A) | TI tps7a20 p. 56-57 (4214839/K) |  |
| KEMET | `T520V107M010ATE025` | 1 | dig_board | EIA 7343-19 (V) | KEMET T2076_T52X-530 (2026-10-26) p. 9, 37, 43 |  |
| Bosch Sensortec | `BMI270` | 1 | dig_board | LGA-14 3.0 x 2.5 | Bosch BST-BMI270-DS000 8.1, 8.3 |  |
| Texas Instruments | `TMP117AIDRVR` | 1 | dig_board | WSON-6 (DRV0006B) 2 x 2 | TI tmp117 p. 40-41 (4223922/A) |  |
| Hirose | `DF36-20S-0.4V(52)` | 1 | dig_board | micro-coax receptacle, 20 x 0.4 mm | Hirose EDC3-320369-03; DF36 catalogue p. 5 (contours scaled from the drawing) |  |
| Texas Instruments | `TPD4E05U06DQAR` | 2 | dig_board | USON-10 (DQA0010A) 1 x 2.5 | TI tpd4e05u06 p. 28-29 (4220328/A) |  |
| C&K | `PTS810 SJM 250 SMTR LFS` | 1 | dig_board | tactile switch 4.2 x 3.2 x 2.5 | C&K PTS 810 series p. B-32 |  |
| Kingbright | `APTF1616LSEEZGKQBKC` | 2 | dig_board | RGB LED 1.6 x 1.6 x 0.7 | Kingbright DSAO4453 rev. V.9B p. 1 |  |
| GCT | `USB4525-03-A` | 2 | unit_board, unit_subboard | USB Type-C receptacle, 24 contacts, mid-mount | GCT USB4525 rev. A2 sheets 1-2 |  |
| NXP | `MIMX8ML8DVNLZAB` | 1 | unit_board | FCBGA-548 (SOT2047-1) 15 x 15 | NXP SOT2047-1 (98ASA01539D), ball map extracted from the drawing |  |
| Micron | `MT53E1G32D2FW-046 WT:B` | 1 | unit_board | TFBGA-200 (FW) 10 x 14.5 | Micron 200b z32m rev. F fig. 6 and 9 |  |
| Kioxia | `THGAMVG9T23BAIL` | 1 | unit_board | WFBGA-153 11.5 x 13 | Kioxia P-WFBGA153-1113-0.50 |  |
| NXP | `PCA9450CHNY` | 1 | unit_board | HVQFN-56 (SOT949-6) 7 x 7 | NXP PCA9450 rev. 2.3 fig. 26-29 (98ASA01369D) |  |
| Texas Instruments | `BQ25895RTWR` | 1 | unit_board | WQFN-24 (RTW) 4 x 4 | TI bq25895 rev. C p. 62-64 (4206244/C, 4211120-3/D) |  |
| Texas Instruments | `TPS25751DREFR` | 1 | unit_board | WQFN-38 (REF0038A) 6 x 4 | TI tps25751 p. 80-81 (4226763/C) |  |
| Analog Devices (Maxim) | `MAX98357AETE+` | 1 | unit_board | TQFN-16 (T1633+4) 3 x 3 | Maxim 21-0136 rev. S, 90-0031 rev. C (archived copies) |  |
| Murata | `LBEE5HY1MW` | 1 | unit_board | LGA-72 7.9 x 7.3 | Murata Type 1MW rev. R p. 49 (fig. 26) |  |
| Hirose | `U.FL-R-SMT-1(60)` | 1 | unit_board | coaxial receptacle 2.6 x 2.6 x 1.25 | Hirose EDC3-302540-60 rev. 2 |  |
| Hirose | `BM28B0.6-40DS/2-0.35V(53)` | 1 | unit_board | board-to-FPC receptacle, 0.35 mm | Hirose EDC-363042-53-00 rev. 1 sheet 1 (contours scaled from the drawing) |  |
| Hirose | `BM28B0.6-24DS/2-0.35V(53)` | 1 | unit_board | board-to-FPC receptacle, 0.35 mm | Hirose EDC-364666-53-00 rev. 1 sheet 1 (contours scaled from the drawing) |  |
| Hirose | `BM28B0.6-10DS/2-0.35V(53)` | 1 | unit_board | board-to-FPC receptacle, 0.35 mm | Hirose EDC-365298-53-00 rev. 1 sheet 1 (contours scaled from the drawing) |  |
| Hirose | `BM28B0.6-20DS/2-0.35V(53)` | 2 | unit_board, unit_subboard | board-to-FPC receptacle, 0.35 mm | Hirose EDC-365212-53-00 rev. 1 sheet 1 (contours scaled from the drawing) |  |
| Texas Instruments | `TUSB1002AIRGER` | 1 | unit_board | VQFN-24 (RGE0024H) 4 x 4 | TI tusb1002a p. 35-36 (4219016/A) |  |
| Texas Instruments | `TPS25200DRVR` | 1 | unit_board | WSON-6 (DRV0006A) 2 x 2 | TI tps25200 rev. F p. 28-29 (4222173/D) |  |
| Texas Instruments | `BQ27441DRZR-G1A` | 1 | unit_board | VSON-12 (DRZ0012A) 4 x 2.5 | TI bq27441-g1 p. 25-26 (4218895/B) |  |
| Kingbright | `APA2106SGC` | 1 | unit_subboard | right-angle LED 2.1 x 1.0 x 0.6 | Kingbright DSAD1020 rev. V.9 p. 1, 4 |  |
| Texas Instruments | `TPD8S300ARUKR` | 1 | unit_subboard | WQFN-20 (RUK0020B) 3 x 3 | TI tpd8s300a p. 33-34 (4222676/A) |  |
| TDK InvenSense | `MMICT5848-00-012` | 1 | unit_subboard | MEMS microphone 3.50 x 2.65 x 0.98, bottom port | TDK DS-000479 rev. 1.0 p. 37, 39 |  |

## Passive components

| Manufacturer | Part number | Value | Qty | Board(s) | Package |
|---|---|---|---|---|---|
| Murata | `GRM155R71C104KA88D` | 100 nF 16 V X7R | 97 | afe_board, dig_board, unit_board, unit_subboard, vol_board | 0402 |
| Murata | `GRM155R61A475MEAAD` | 4.7 uF 10 V X5R | 13 | dig_board, vol_board | 0402 |
| Murata | `GRM033R60J104KE19D` | 100 nF 6.3 V | 91 | dig_board, unit_board, vol_board | 0201 |
| Murata | `GRM188R61A226ME15D` | 22 uF 10 V X5R | 8 | dig_board, vol_board | 0603 |
| Murata | `GRM033R61A103KA01D` | 10 nF | 41 | afe_board, dig_board, unit_board, vol_board | 0201 |
| Murata | `GRM155R61A105KE15D` | 1 uF 10 V X5R | 47 | afe_board, dig_board, unit_subboard, vol_board | 0402 |
| Yageo | `RC0402FR-07` | 34 k 1 % | 1 | vol_board | 0402 |
| Yageo | `RC0402FR-0710KL` | 10 k 1 % | 6 | dig_board, vol_board | 0402 |
| Yageo | `RC0402FR-074K7L` | 4.7 k 1 % | 6 | dig_board, vol_board | 0402 |
| Murata | `GRM188R72A104KA35D` | 100 nF 100 V X7R | 6 | afe_board, unit_subboard | 0603 |
| Yageo | `RC0402FR-0749R9L` | 49.9 ohm 1 % | 8 | afe_board | 0402 |
| Murata | `GRM32ER72A105KA01L` | 1 uF 100 V X7R | 2 | afe_board | 1210 |
| Murata | `GRM21BR61C106KE15L` | 10 uF 16 V | 5 | afe_board, dig_board | 0805 |
| Murata | `GRM155R60J106ME15D` | 10 uF 6.3 V | 6 | dig_board, unit_board | 0402 |
| Yageo | `RC0402FR-07330RL` | 330 ohm 1 % | 1 | dig_board | 0402 |
| Yageo | `RC0402FR-0722RL` | 22 ohm 1 % | 4 | dig_board | 0402 |
| Yageo | `RC0402FR-076K04L` | 6.04 k 1 % | 1 | dig_board | 0402 |
| Yageo | `RC0402FR-07200RL` | 200 ohm 1 % | 1 | dig_board | 0402 |
| Murata | `GRM155R71H332KA01D` | 3.3 nF 50 V X7R | 3 | dig_board | 0402 |
| Yageo | `RC0402FR-0775KL` | 75 k 1 % | 1 | dig_board | 0402 |
| Yageo | `RC0402FR-07300KL` | 300 k 1 % | 2 | dig_board | 0402 |
| Yageo | `RC0402FR-07150KL` | 150 k 1 % | 2 | dig_board | 0402 |
| Yageo | `RC0402FR-07120KL` | 120 k 1 % | 1 | dig_board | 0402 |
| Yageo | `RC0402FR-07100KL` | 100 k 1 % | 3 | dig_board, unit_subboard | 0402 |
| Yageo | `RC0402FR-071KL` | 1 k 1 % | 7 | dig_board, unit_subboard | 0402 |

## Not in the electronic BOM above

- **TX/RX board (afe_board) and main board (unit_board):** placed but **not routed**. Their parts are listed in `hardware/electronics/boards/*/bom_*.json` and in the CSV.
- **Display module, battery, speaker, transducer arrays:** they are modelled to the dimensions of the design (see `params.json` and the calculation note). They are not tied to one supplier's part number: choose a part that matches the dimensions and the electrical values given there.
- **Mechanical purchased parts** (screws, standoffs, LEMO coaxial connectors, FAULHABER AM1524 motor, bearings, MXL belt, case hardware): see `nomenclature_coffret.csv` and the part names in `hardware/mechanical/parts.json`.
