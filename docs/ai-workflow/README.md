# AI-assisted bench workflow (Power Board Rev3 + Claude)

This page records how I used Claude (Anthropic's AI assistant) to bench-characterize the AeroDesign Power Board Rev3 in November 2026: what it did, where it was wrong, and how each of its outputs was checked. Claude's role on this board was bench testing only: instrument control, test scripts, data analysis and the write-up. I designed the PCB without AI. The board was built and flown in 2025, before Claude was involved. Every file named below is in this repo, so you can check each claim against the raw data.

**Status of the board:** built, and flown at SAE Aero Design 2025. Bench-measured in Nov 2026 from 0 to 1.9 A, the limit of my DC load. Not tested: 2 to 15 A (the design rating), the 17.81 A current limit, a 15 A thermal soak, a real LiPo plug-in.

## Summary

| | |
|---|---|
| What I did | The hardware (designed and flown before this work). Which tests to run, the safety limits, and stopping at 1.9 A. Every probe placement and bodge wire, powering the board by hand for start-up and hot-plug, every DMM reading, and checking each result before it went into the README |
| What Claude did | Drafted the DVT/EOL test plan and cut it down to what my bench could do. Generated the probe map from the PCB pad data. Wrote and ran `bench_lib.py` and the test scripts (PSU, scope and e-load control, safety monitor, one run folder per test). Made the plots, labelled all 35 scope captures, and drafted the README and BENCH.md |
| What the team did | None of the 2026 bench work. The 2025 build and flights were team work |
| How it saw the bench | Only through files and the numbers its scripts read back: the schematic PDF, PCB pad data, supply and e-load readbacks, scope waveforms and screenshots, and DMM readings I typed in |
| What it could not do | See or touch the board, place a probe, power the board by hand, read a meter, or test above 1.9 A. Every physical step waited for me to press READY |
| Bench time | **3 h 37 min, 50 runs**: 23:02 on 21 Nov to 02:39 on 22 Nov 2026 (measured: run-folder timestamps in [`bench_test/results/`](../../bench_test/results)) |
| Plan to labelled report | About 3 days: test plan 20 Nov, bench night 21 to 22 Nov, report committed 22 Nov, labelled captures committed later on 22 Nov (measured: workbook and commit timestamps) |
| Same work by hand | est. 1–2 weeks (my estimate, not measured) |

## Decisions I made

- Hard limits in the bench code, not in a checklist: supply ≤ 22 V (25.7 V only for the over-voltage test) and ≤ 2 A. Any CC-mode, over-current or stale reading aborts: e-load off, then supply off.
- Apply power by touching the + lead on, as a battery plug-in does, so start-up and hot-plug show the real overshoot. This found F1: 30.5 V on 30 V-rated parts.
- Stop at 1.9 A, the limit of my own load, and label everything above it "not tested" instead of extrapolating to the 15 A design rating.
- Use my own DC load as the load, driven through its GUI's command port, so one test bench serves both boards.

## The loop

Blue is AI-generated, green is people, grey is a tool or the bench.

```mermaid
flowchart TD
    classDef ai fill:#DCEBFA,stroke:#1F77B4,color:#0B2545
    classDef human fill:#DFF3E1,stroke:#2CA02C,color:#12351A
    classDef tool fill:#EEEEEE,stroke:#888888,color:#222222

    R["Which tests, which limits<br/>me"]:::human
    P["DVT/EOL test plan v1.0<br/>Claude"]:::ai
    L["Bench log, cut down to a 1.9 A bench<br/>plus Outstanding list<br/>Claude"]:::ai
    M["Probe and bodge-wire map<br/>Claude, from PCB pad data"]:::ai
    W["Probes, bodge wires, READY<br/>me"]:::human
    S["bench_lib.py and test scripts<br/>Claude"]:::ai
    B["KA3005P supply, DHO804 scope,<br/>my DC load, BM235 DMM"]:::tool
    A["Safety monitor, 4 Hz<br/>abort: e-load off, then PSU off"]:::tool
    F["Run folder: data.csv, meta.json,<br/>notes.txt, captures"]:::tool
    G["Plots, labelled captures, write-up<br/>Claude"]:::ai
    C["Check against DMM readings<br/>and raw captures<br/>me"]:::human

    R --> P --> L --> M --> W --> S --> B --> F --> G --> C
    B --> A
    A -. abort .-> W
    C -. corrections .-> G
```

## The rules I kept

1. **Limits live in code, not in a checklist.** Supply ≤ 22 V (25.7 V only when the over-voltage test asks for it) and ≤ 2 A, set as constants in [`bench_lib.py`](../../bench_test/tools/bench_lib.py). The monitor aborts on CC mode, over-current, over-voltage or stale readings: e-load off, then supply off.
2. **A person does every physical step.** The script shows a prompt in the e-load GUI and waits for READY. A typed DMM reading outside its expected range is queried: re-measure, or type it again to confirm.
3. **Keep every run as recorded.** 10 of the 50 runs aborted. Each one stays in `results/` with its reason in `notes.txt`.
4. **Raw captures stay untouched.** Labels and call-outs go on a copy in `scope_annotated/`.
5. **Stop at the load's limit.** Everything above 1.9 A is listed as "not tested", not extrapolated.

## 1. Test plan: from a full DVT plan to what my bench could do

Claude drafted a full design-verification and end-of-line plan ([`AeroDesign_PowerBoard_DVT_EOL_Test_Plan.xlsx`](../../bench_test/AeroDesign_PowerBoard_DVT_EOL_Test_Plan.xlsx), v1.0, 20 Nov). It was written for lab equipment I don't have, so it was cut down to a bench log for a 30 V / 5 A supply, a 70 MHz scope and a 1.9 A load ([`PowerBoard_Rev3_BenchTest_Log.xlsx`](../../bench_test/PowerBoard_Rev3_BenchTest_Log.xlsx)). The original test IDs are kept in its "Plan ref" column.

| Planned (DVT/EOL plan) | What happened on this bench |
|---|---|
| Line and load regulation, efficiency, ripple, switch node | Run from 0 to 1.9 A at 7.4 / 12 / 16.8 / 22 V |
| Input protection: UVLO, over-voltage, reverse polarity | Run in full |
| Start-up, hot-plug, load step | Run (load step 0.1 to 1.8 A, the e-load's limit) |
| Servo eFuse: short circuit | Run at 22 V |
| Servo eFuse current limit, 15 A thermal soak, load step to 5.5 A, LiPo tests | Not run. Listed as O1 to O12 on the log's Outstanding sheet, each with what is needed to run it |
| Load-bank build, EOL quick test | Left out on purpose: no load bank, and the EOL test is for production, not one board |

## 2. Probe map against the real bench

Claude generated the probe and bodge-wire map from the PCB pad data. I soldered the wires and placed the probes.

| Generated probe map | The bench |
|---|---|
| ![Probe and bodge-wire map generated from the PCB pad data](../../bench_test/probe_point_map.png) | ![The bench: supply, scope, DC load and the board with probes attached](../../images/bench_setup.jpg) |

## 3. Bench automation and the run

[`bench_lib.py`](../../bench_test/tools/bench_lib.py) drives the KA3005P supply, the DHO804 scope, and my [DC electronic load](https://github.com/WeymenKoo/DC-Electronic-Load) through its GUI's localhost command port. Every run writes a folder with `data.csv`, `meta.json` (settings, probe map, results), `notes.txt` and the scope captures.

| Phase | Runs | What |
|---|---|---|
| 1. First power, no load | 4 | 7.4 / 12 / 16.8 / 22 V |
| 2. Input protection | 10 | UVLO, over-voltage, reverse polarity |
| 3. Performance | 27 | Start-up, hot-plug, switch node, ripple, sweep, load step |
| 4. Current sense and short circuit | 6 | INA240 sensitivity, servo short at 22 V |
| Health checks and post-test | 3 | Board unchanged after the hot-plug and the accidental short |

The 10 aborts, all from `notes.txt`:

| Run | Abort reason |
|---|---|
| `p2_uvlo_rise` | e-load USB link dropped ("Access is denied") |
| `p2_loadcheck` | supply current 0.370 A above a 0.080 A trip |
| `health_after_hotplug16V8` | supply at 12.00 V, step limit 7.4 V |
| `p3_sw` (00:17) | scope timeout |
| `p3_sw` (00:25) | scope did not arm |
| `p3_sw` (00:26) | supply at 22.00 V, step limit 12.0 V |
| `p2_reverse` | e-load GUI connection refused |
| `p4_short` | e-load link stale for 622 s |
| `p4_short_r2` (02:32) | board not running normally before the short |
| `p8_post` | e-load GUI connection closed |

## 4. Design against measured

There is no simulation for this board. The "design" column is the value from the schematic notes and datasheets. The "measured" column comes from the sweep and the scope captures (full table in the [README](../../README.md#measured-nov-2026-019-a-load)).

| Parameter | Design | Measured |
|---|---|---|
| Input UVLO on / off | 5.97 / 5.48 V | 5.97-5.995 / 5.53-5.55 V |
| Over-voltage off / back on | 24.86 / 22.79 V | 24.92-24.95 / 23.03-23.05 V |
| Switching frequency | 300 kHz | 308.8 kHz |
| Soft-start | 4 ms | 2.95 ms (10-90 %) |
| Output ripple, 1.9 A | 8 mV | 14-15 mVpp |
| Current-sense sensitivity | 0.10 V/A | 0.251 V/A (finding F3) |

| Automatic line/load sweep (Claude's plot) | Efficiency at 1.9 A |
|---|---|
| ![Line/load sweep: efficiency, rails, regulation, INA240 error, input current](../../bench_test/scope/B3.15_sweep_plots.png) | ![Efficiency against load at four input voltages](../../images/efficiency.png) |

The sweep's rail voltages come from scope means, anchored to my DMM readings at 0 A.

## 5. Raw capture against labelled capture

All 35 captures were labelled by script: a title, the test conditions, the run folder, a channel legend (signal, probe point, scale, coupling) and call-outs. The raw files are unchanged in [`bench_test/scope/`](../../bench_test/scope).

| Raw capture (DHO804 screenshot) | Labelled copy |
|---|---|
| ![B3.6 hot-plug at 16.8 V, raw scope capture](../../bench_test/scope/B3.6_hotplug_16.8V.png) | ![B3.6 hot-plug at 16.8 V, labelled scope capture](../../bench_test/scope_annotated/B3.6_hotplug_16.8V.png) |

This capture is finding F1: a 16.8 V hot-plug puts 30.5 V on 30 V-rated parts. It shows up only because the supply lead was touched on by hand, as a battery plug-in would apply it.

## 6. Write-up

Claude drafted the [README](../../README.md) and [BENCH.md](../../BENCH.md) from the run folders. I checked them before each commit. The findings, F1 to F4, and the corrective actions are in BENCH.md.

## Mistakes the AI made

| What | Effect | What caught it |
|---|---|---|
| Servo short-circuit test (B4.6): the first plot came from run 1, with the buck-output channel at 2 V/div, so it clipped at 8.74 V | The first write-up said "≈ 11 V on every retry". Run 2 at 5 V/div shows 9.6 to 11.3 V, with 4 of 5 retries above the 10 V rating of C17-C21 | A review of the captures the next day (commit `c0f9707`) |
| Run-2 analysis plot made from a waveform download that held only 20 ms before the trigger | A plot that could not show the event | Same review. The plot was removed |
| Trip current set to 0.080 A on a step that drew 0.370 A | Run aborted, repeated | The safety monitor |
| Two steps started with the supply still at the previous step's voltage (12 V against a 7.4 V limit, and 22 V against a 12 V limit) | Runs aborted before the step ran | The safety monitor |
| Issue Log entry I-05 in the bench log was not updated after the B4.6 correction | It still says "~11 V at each of 5 retries" | Research for this page, 19 Dec 2026. Still open |

The pattern: the hard limits caught the script errors on the bench, and every one of them failed safe. The analysis errors were not caught by any tool. They were caught by checking a plot against the raw capture.

## What I would do the same way next time

1. Put the limits in code and make every abort turn the load off before the supply.
2. Keep every run, aborted or not, with its reason in `notes.txt`.
3. Label copies of the captures, and never edit the raw files.
4. Check every plotted peak against the scope's vertical scale before quoting it.
5. Write "not tested" above the load's limit, and list what is needed to test it.

## Reproducing the pictures

- Every picture on this page is an existing file in this repo, shown unmodified.
- Raw captures are DHO804 screenshots from `bench_test/scope/`. Labelled captures are copies of them in `bench_test/scope_annotated/`.
- Plots in `images/` and `bench_test/scope/B3.15_sweep_plots.png` are generated with matplotlib from the run folders.
