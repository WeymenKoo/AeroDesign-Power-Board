# AeroDesign Power Board · Rev3

Power board for UBC AeroDesign's 2025 aircraft. 2S–4S LiPo in (7–22 V), protected 5 V servo rail rated 15 A (design), power-good flags, servo current sense. 6 layers, Altium. Flown at SAE Aero Design 2025.

**Status:** flown 2025; bench-measured from 0 to 1.9 A in Nov 2026. Tests above 1.9 A wait for a bigger load. Rev B fixes are listed in [`BENCH.md`](BENCH.md).

**Measured / not tested:** measured from 0 to 1.9 A (Nov 2026, limited by the load). Not tested: 2 to 15 A, the 17.81 A current limit, a 15 A thermal soak, a real LiPo plug-in.

**Code:** bench scripts (Python) written and run by Claude (Anthropic). Hardware, test plan and limits by me. No firmware in this repo.

<table>
  <tr>
    <td width="33%" align="center"><img src="images/gallery/board.jpg" alt="The assembled power board next to a roll of solder"><br><sub>Assembled, March 2025</sub></td>
    <td width="33%" align="center"><img src="images/gallery/stack-render.jpg" alt="Render of the power board with the flight controller plugged in"><br><sub>With Flight Controller v2 (not my design)</sub></td>
    <td width="33%" align="center"><img src="images/gallery/layers.jpg" alt="Exploded view of the six copper layers"><br><sub>Six copper layers</sub></td>
  </tr>
  <tr>
    <td width="33%" align="center"><img src="images/gallery/installed.jpg" alt="The board stack installed in the aircraft fuselage"><br><sub>In the fuselage, May 2025</sub></td>
    <td width="33%" align="center"><img src="images/gallery/flight.jpg" alt="The aircraft in flight beside a flag"><br><sub>SAE Aero Design 2025</sub></td>
    <td width="33%" align="center"><img src="images/gallery/bench.jpg" alt="The board on the bench with a scope, a supply and the DC load"><br><sub>Bench, November 2026</sub></td>
  </tr>
  <tr>
    <td width="33%" align="center"><img src="images/gallery/chalkboard.jpg" alt="The avionics system drawn on a chalkboard"><br><sub>First plan, October 2024</sub></td>
    <td width="33%" align="center"><img src="images/gallery/rework.jpg" alt="The reworked flight controller seated on the power board"><br><sub>Rework: the header rows did not match</sub></td>
    <td width="33%" align="center"><img src="images/gallery/layout.jpg" alt="Layout with ten numbered call-outs"><br><sub>Layout, called out</sub></td>
  </tr>
</table>

<p align="center"><sub>Render made in Blender from the Altium STEP models and Gerbers. Not AI-generated.</sub></p>

## Measured (Nov 2026, 0–1.9 A load)

| Parameter | Design | Measured |
|---|---|---|
| Input UVLO on / off | 5.97 / 5.48 V | **5.97-5.995 / 5.53-5.55 V** |
| Input over-voltage off / back on | 24.86 / 22.79 V | **24.92-24.95 / 23.03-23.05 V** (auto-recovers) |
| Reverse polarity, -22 V | blocked | **< 10 µA** |
| Output, no load | 4.994 V | **5.055-5.063 V**, line regulation **5 mV** over 7.4-22 V |
| No-load input current | – | **16-19 mA** (0.19-0.40 W) |
| Load regulation, 0 → 1.9 A | – | buck node **3-6 mV**, servo headers **≈ 50 mV** (23.5 mΩ path) |
| Efficiency at 1.9 A | – | **94.4 / 93.8 / 92.4 / 91.0 %** at 7.4 / 12 / 16.8 / 22 V |
| Switching frequency | 300 kHz | **308.8 kHz**, fixed at every load (DCM ≤ 1 A, CCM at 1.9 A) |
| Soft-start | 4 ms | **2.95 ms** (10-90 %), ≈ 3.7 ms 0 → 5 V, 9 mV overshoot |
| Output ripple, 5V_PROT at 1.9 A | 8 mV | **14-15 mVpp** fundamental, 15-16 mVpp total |
| Load step, 1.55 A | – | **67-172 mV** dip, 160-430 µs to ±10 mV, well damped |
| Switch-node peak, 22 V / 1.9 A | < 27 V | **23.4 V** (a minimum: 70 MHz scope) |
| Current-sense sensitivity | 0.10 V/A | **0.251 V/A** |
| Servo short circuit | limit, 4 retries at 94 ms, latch | trips in **< 0.1 ms**, **5 retries** (first after ≈ 40 ms, then ≈ 85 ms apart), latches, power-cycle recovers |

Not tested above 1.9 A (load limit).

## Open issues

| ID | Issue |
|---|---|
| F1 | 4S hot-plug puts 30.5 V on 30 V-rated parts |
| F2 | Servo eFuse trip dumps ≈ 11.3 V onto 10 V caps (C17–C21) |
| F3 | Current sense 0.25 V/A, not 0.1 V/A; FC ADC clips at ≈ 3.2 A |
| F4 | 23.5 mΩ servo path: ≈ 0.35 V droop at 15 A |

## How AI was used

I set the requirements, architecture, parts and limits, and signed off every result. Claude (Anthropic) worked on the Nov 2026 bench tests only: it drafted the test plan, wrote and ran the instrument scripts, and made the plots and the write-up, and I reviewed them. The board was designed and flown in 2025, before Claude was involved. 50 runs in 3 h 37 min (measured: run-folder timestamps), with hard limits in code and a person at every physical step. What it did, what it got wrong and what caught it: [AI-assisted bench workflow](docs/ai-workflow/README.md).

![B3.6 hot-plug at 16.8 V, labelled scope capture](bench_test/scope_annotated/B3.6_hotplug_16.8V.png)

## Files

| File | What |
|---|---|
| [`docs/PowerBoard_Rev3_schematic.pdf`](docs/PowerBoard_Rev3_schematic.pdf) | Schematic |
| [`BENCH.md`](BENCH.md) | Full test cases, findings, Rev B plan |
| [`bench_test/PowerBoard_Rev3_BenchTest_Log.xlsx`](bench_test/PowerBoard_Rev3_BenchTest_Log.xlsx) | Test log |
| [`bench_test/scope_annotated/`](bench_test/scope_annotated) | Scope captures (35) |
| [`bench_test/results/`](bench_test/results) | Raw data |
| [`bench_test/tools/`](bench_test/tools) | Bench scripts (Python, written by Claude) |
