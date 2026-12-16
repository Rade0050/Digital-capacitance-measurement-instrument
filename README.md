# Digital Capacitance Meter — Circuit & PCB Design

**200 µF measurement range · Analog signal processing · Battery-powered instrumentation**

![KiCad](https://img.shields.io/badge/EDA-KiCad%209-314CB0?style=flat-square) ![Hardware](https://img.shields.io/badge/Hardware-Analog%20%26%20Digital-475569?style=flat-square) ![PCB](https://img.shields.io/badge/PCB-Dual%20Board-287D55?style=flat-square) ![Status](https://img.shields.io/badge/Status-Academic%20Design-C28B26?style=flat-square)

An academic hardware design for a portable capacitance measurement instrument, developed jointly by **Rade Jevtović and Aleksandar Nikolić** at the Faculty of Technical Sciences, University of Novi Sad.

The instrument is designed to measure capacitance up to 200 µF without a microcontroller. A pair of NE555 timers converts capacitance into pulse duration, an analog filter produces a measurement voltage, and a MAX1498 ADC provides a digital readout. The circuit also includes battery power conversion and an independent audible overrange alarm.

<p align="center">
  <img src="assets/images/main-pcb-front.jpg" alt="KiCad 3D view of the main measurement PCB" width="340">
  <img src="assets/images/enclosure-closed.png" alt="Concept rendering of the enclosed instrument" width="340">
</p>
<p align="center"><em>Main measurement board and enclosure concept. These are design visualizations, not photographs of a manufactured instrument.</em></p>

[Technical report (English)](docs/project-documentation-en.docx) · [Main KiCad project](kicad/projekat3.kicad_pro) · [Display board](kicad/lcd/lcd.kicad_pro) · [BOM export](kicad/projekat3.csv)

## Design requirements

| Requirement | Proposed implementation |
|---|---|
| Capacitance measurement up to 200 µF | NE555 pulse-width conversion and RC averaging |
| Digital readout | MAX1498ECJ+ and four HDSP-A153 seven-segment LED digits |
| Audible warning above the measurement range | TLV3701 comparator, BC847 transistor and SMI-1324 buzzer |
| Portable power supply | 18650 battery and MT3608 boost converter |
| Mechanical integration | Main PCB and separate display PCB linked by a 14-pin FFC |
| Schematic capture and layout | KiCad 9.0, two-layer main PCB |

The assignment originally requested an LCD. The documented implementation instead uses a four-digit LED display compatible with the selected MAX1498 display interface. The listed specifications are design objectives, not measured performance claims.

## Measurement signal path

```mermaid
flowchart TD
    REF[NE555 periodic timing reference] --> PULSE[NE555 monostable]
    CX[Unknown capacitance Cx] --> PULSE
    PULSE --> LPF[RC low-pass filter]
    LPF --> ADC[MAX1498 ADC and display driver]
    LPF --> CMP[TLV3701 threshold comparator]
    ADC --> DISP[Four LED digits]
    CMP --> SW[BC847 switching stage]
    SW --> BUZ[Audible alarm]
```

The timing reference starts a measurement cycle. The capacitor under test determines the length of the monostable pulse. Averaging the pulse train yields an analog voltage that is proportional to capacitance under the nominal design assumptions. The same voltage is used for the digital readout and overrange detection.

### Timing and analog conditioning

The astable timer uses R4 = 47 kΩ, R5 = 68 kΩ and C4 = 10 µF to establish the nominal timing period. The monostable timer uses the unknown capacitance and the nominal timing resistance R6 = 2.7 kΩ to generate a variable-width pulse.

$$
T_a = 0.693(R_4 + 2R_5)C_4 \approx 1.27\,\mathrm{s}
$$

$$
T_m = 1.1R_6C_x
$$

At the 200 µF design limit, the calculated monostable pulse width is 0.594 s. It is shorter than the calculated astable period. The R7/C8 filter (47 kΩ and 100 µF) has a nominal time constant of 4.7 s and smooths the pulse train into a DC voltage.

$$
V_{\mathrm{avg}} \approx V_H\frac{T_m}{T_a} \approx 2.34\,\mathrm{V}\quad (V_H=5\,\mathrm{V},\ C_x=200\,\mu\mathrm{F})
$$

This is an idealized steady-state relationship. Actual pulse shape, ripple, settling time and linearity require circuit validation.

| Periodic reference | Capacitance-dependent pulse |
|:---:|:---:|
| <img src="assets/images/astable-timer.png" alt="Astable NE555 schematic" width="290"> | <img src="assets/images/monostable-timer.png" alt="Monostable NE555 schematic" width="390"> |

<p align="center"><img src="assets/images/rc-filter.png" alt="RC low-pass filter schematic" width="340"></p>
<p align="center"><em>RC averaging stage</em></p>

### Readout and audible warning

The MAX1498ECJ+ receives the conditioned analog signal through its differential input and provides the conversion and display-driving functions. The four common-cathode HDSP-A153 digits are multiplexed through the display interface. The intended capacitance scaling and decimal-point position must be verified during calibration.

The TLV3701 compares the measurement voltage with a reference set by the 5 kΩ trimmer RV1. The nominal overrange threshold is approximately 2.34 V. When the threshold is exceeded, the circuit is intended to switch the electromagnetic buzzer through BC847; D3 provides flyback protection.

| ADC and display interface | Overrange detection |
|:---:|:---:|
| <img src="assets/images/max1498-adc.png" alt="MAX1498 ADC schematic" width="350"> | <img src="assets/images/overrange-alarm.png" alt="Comparator and buzzer circuit" width="350"> |

<details>
<summary>View the complete LED display schematic</summary>

<p align="center"><img src="assets/images/led-display-schematic.png" alt="Four-digit LED schematic" width="650"></p>

</details>

## Power electronics

A battery feeds the MT3608 step-up converter. The nominal output setpoint is determined by a 43 kΩ / 5.6 kΩ feedback divider:

$$
V_{\mathrm{out}} = 0.6\left(1+\frac{R_1}{R_2}\right) \approx 5.2\,\mathrm{V}
$$

The circuit includes reverse-polarity protection using an IRLML6402 P-channel MOSFET, transient protection, a Schottky rectifier and input/output filtering. The measurement input also includes a series resistor and clamping diodes. These circuits are proposed protection measures, not a verified safety rating. Battery limits and supply performance require validation.

<p align="center"><img src="assets/images/power-supply.png" alt="Battery protection and MT3608 converter schematic" width="620"></p>

## PCB implementation

The design is split into a measurement board and a front-panel display board. This arrangement accommodates differences in component height and allows the LED digits to sit close to the enclosure opening.

**Main board.** A two-layer layout carries the timing circuits, ADC, comparator, buzzer driver and power supply. The design uses top-side SMD placement, bottom-side routing and a GND copper pour. Power tracks are nominally 50 mil, narrowed locally to 20 or 10 mil according to the available routing space. Four mounting holes support mechanical installation.

| Main PCB routing | Rear 3D view |
|:---:|:---:|
| <img src="assets/images/main-pcb-layout.png" alt="Main PCB routing" width="350"> | <img src="assets/images/main-pcb-back.png" alt="Main PCB rear rendering" width="350"> |

**Display board.** Four HDSP-A153 digits and the FFC connector are located on a separate PCB. The 14-pin interconnection carries the display interface between the two boards.

| Display PCB routing | Display assembly rendering |
|:---:|:---:|
| <img src="assets/images/display-pcb-layout.png" alt="LED board routing" width="350"> | <img src="assets/images/display-pcb-front.png" alt="Display board with four LED digits" width="350"> |

[Main board layout](kicad/projekat3.kicad_pcb) · [Display board layout](kicad/lcd/lcd.kicad_pcb)

## Enclosure and assembly concept

The mechanical design integrates the battery holder, main board, front-panel LED display, measurement terminals and power switch. The separate display PCB provides flexibility in positioning the readout.

<p align="center"><img src="assets/images/enclosure-open.png" alt="Illustrative open enclosure design" width="450"></p>
<p align="center"><em>Illustrative open enclosure concept, digitally edited to show four LED digits; not a verified assembly model.</em></p>

<details>
<summary>Mechanical drawings — front, side and lid</summary>

<p align="center"><img src="assets/images/enclosure-front-drawing.png" alt="Front panel dimension drawing" width="440"></p>
<p align="center"><img src="assets/images/enclosure-side-drawing.png" alt="Side panel dimension drawing" width="440"></p>
<p align="center"><img src="assets/images/enclosure-lid-drawing.png" alt="Enclosure lid dimension drawing" width="440"></p>

</details>

## Engineering files and documentation

| Resource | Description |
|---|---|
| [Main KiCad project](kicad/projekat3.kicad_pro) | Editable measurement board design |
| [Main schematic](kicad/projekat3.kicad_sch) | Hierarchical circuit schematic |
| [Display KiCad project](kicad/lcd/lcd.kicad_pro) | Editable separate LED board |
| [English technical report](docs/project-documentation-en.docx) | Circuit theory, calculations, schematics, layout and BOM |
| [Original Serbian report](docs/project-documentation-sr.docx) | Original joint academic documentation |
| [Component list](kicad/projekat3.csv) | Original KiCad BOM export |
| [Reference exports](reference-exports/) | Earlier revision Gerbers, layer PDFs and PCB views |

The academic report contains 35 BOM entries and an original estimated total of €65.87. This is a historical estimate rather than a verified manufacturing cost.

```text
kicad/              Main measurement board and schematic sheets
  lcd/              Separate LED display board project
assets/images/      Schematics, PCB views and enclosure illustrations
docs/               English and Serbian reports
reference-exports/  Earlier PCB revision exports
README.md
```

### Opening the design

Install KiCad 9.0, download or clone the repository, and open `kicad/projekat3.kicad_pro` or `kicad/lcd/lcd.kicad_pro`. Use the schematic and PCB editors to inspect each board. Some supplier libraries and 3D models are not redistributed with this package; their references may need to be restored before editing or regenerating exports. The original `lcd` filenames are retained even though the design uses LEDs.

## Design review and validation status

This repository presents a joint academic circuit and PCB design. Physical fabrication, calibrated accuracy, electrical safety compliance and completed ERC/DRC checks are not established by the supplied files.

- Resolve the R6 discrepancy: the nominal calculations and KiCad schematic use 2.7 kΩ, whereas the report BOM lists 3.6 kΩ.
- Verify timing waveforms, ADC input limits, display scaling, power supply operating conditions and the comparator threshold before fabrication.
- Run electrical and PCB design-rule checks on both projects and regenerate manufacturing outputs for the reviewed revision.
- Use only safely discharged capacitors for testing. The input protection must not be treated as a validated high-voltage rating.
- The reference Gerbers describe an earlier integrated-board revision and are not manufacturing files for the final two-board design.

## Authors and academic context

**Rade Jevtović** and **[Aleksandar Nikolić](https://github.com/coaa-n)** — joint project authors.

Design of Industrial Devices and Measurement Systems 1  
Faculty of Technical Sciences, University of Novi Sad  
Mentor: Marjan Urekar  
September 2026

The project demonstrates schematic capture, analog measurement circuits, ADC integration, power conversion, PCB routing, component selection, mechanical integration and technical documentation. The original design and report are shared work by both authors.
