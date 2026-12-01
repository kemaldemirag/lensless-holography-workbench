# U02-LED-DRV-R0 Rev B Simulation Plan

Status: **NOT_RUN_TOOL_UNAVAILABLE**  
Date: 2026-11-17  
Scope: LT3474EFE#PBF, 350 mA Cree XP-E2 Green driver, schematic-only Rev B

## Baseline and limits

- KiCad 10.0.5 can parse the schematic and run ERC, but its CLI does not run SPICE.
- LTspice is not installed in the current environment. No waveform, operating-point, transient, thermal, EMI, or optical result is claimed.
- `10.8–13.2 V` is a **simulation screening band around the 12 V nominal bench assumption**. It is not a released product input range.
- The Cree LED forward-voltage corners used for screening are 2.70 V typical and 3.25 V maximum from the cited manufacturer datasheet. Temperature-dependent sweeps remain pending.
- Rev B retains 500 kHz (`R3 = 80.6 kOhm`) and compares the installed 10 uH inductor with a 12 uH candidate.

## Required project inputs before simulation acceptance

| Input | Current state | Decision needed |
|---|---|---|
| VIN minimum / maximum | OPEN | Define continuous source envelope. |
| Source impedance | OPEN | Cable resistance and inductance. |
| Hot-plug / surge waveform | OPEN | Amplitude, duration, repetition and source impedance. |
| Ambient temperature range | OPEN | Define TA_MIN and TA_MAX. |
| LED cable | OPEN | Length, conductor gauge and connector. |
| Current accuracy / ripple | OPEN | Quantitative electrical acceptance limits. |
| BIAS assembly option | PROVISIONAL | Rev B default is BIAS=OUT; BIAS=VIN is DNP until the 25 V pin limit is guaranteed. |

## Planned LTspice matrix

| ID | Scenario | Principal measurements | Status |
|---|---|---|---|
| LED-RB-SIM-01 | 12 V nominal, Vf 2.70 V, L 10 uH, 500 kHz, BIAS=OUT | LED current average, min/max, ripple; switch peak | NOT_RUN |
| LED-RB-SIM-02 | Vf 3.25 V, L tolerance and frequency tolerance | CCM/DCM boundary, inductor peak/valley | NOT_RUN |
| LED-RB-SIM-03 | BIAS=OUT versus BIAS=VIN | Startup, BOOST-SW headroom, regulation | NOT_RUN |
| LED-RB-SIM-04 | Open LED | OUT/LED clamp and 15 V pin stress | NOT_RUN |
| LED-RB-SIM-05 | Short LED | Foldback, switch current and electrical stress | NOT_RUN |
| LED-RB-SIM-06 | VIN screening sweep 10.8/12.0/13.2 V | Regulation, duty cycle, input and switch current | NOT_RUN |
| LED-RB-SIM-07 | REF/VADJ/resistor tolerances | Min/max regulated LED current | NOT_RUN |
| LED-RB-SIM-08 | Startup and SHDN operation | Current overshoot, startup time, deterministic OFF | NOT_RUN |
| LED-RB-SIM-09 | 10 uH versus 12 uH | Ripple, CCM margin and peak current | NOT_RUN |
| LED-RB-SIM-10 | Defined input line step | VC response and LED-current excursion | NOT_RUN |
| LED-RB-SIM-11 | Remote cable and D5 option | LED reverse transient and cable ringing | NOT_RUN |
| LED-RB-SIM-12 | Safe-off shunt closure | Time to zero LED current | NOT_RUN |

## Acceptance evidence to capture

For every executed case, archive the exact `.asc`/model revision, parameter table, LTspice version, raw result file, measurement log and plot export. Capture at least LED current average/min/max/peak-to-peak, switch and inductor peak current, OUT/LED/SW/BOOST voltages, startup time, overshoot, input current and VC response.

SPICE cannot close thermal, EMI or optical acceptance. Those remain physical validation items.

## Sources

- Analog Devices, LT3474 product page: https://www.analog.com/en/products/lt3474.html
- Analog Devices, LT3474 datasheet: https://www.analog.com/media/en/technical-documentation/data-sheets/3474fd.pdf
- Analog Devices, DC842A evaluation board: https://www.analog.com/en/resources/evaluation-hardware-and-software/evaluation-boards-kits/dc842a.html
- Analog Devices, official LTspice demo circuit: https://www.analog.com/media/en/simulation-models/LTspice-demo-circuits/LT3474.asc
- Cree LED, XLamp XP-E2 datasheet Rev 25B: https://downloads.cree-led.com/files/ds/x/XLamp-XPE2.pdf
