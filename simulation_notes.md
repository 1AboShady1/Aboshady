# IR2110 + 4× IRF640 Gate Driver – Simulation Notes

## Circuit Overview

| Parameter | Value |
|---|---|
| PWM source (SG3525 model) | 50 kHz, 0 – 12 V, ~50 % duty |
| IR2110 VCC | 12 V |
| Gate resistor (Rg) | 10 Ω per MOSFET |
| Gate pull-down (Rgs) | 10 kΩ per MOSFET |
| Gate protection zener | 15 V (in `.cir` file) |
| Load bus (VBUS) | 48 V |
| Load resistance (RLOAD) | 10 Ω |
| Switching frequency | 50 kHz |
| Transient duration | 200 µs (4 complete cycles) |

### Files

| File | Description |
|---|---|
| `IR2110_4xIRF640_50kHz.asc` | LTspice schematic – open and run directly |
| `IR2110_simulation.cir` | Standalone SPICE netlist – import into any SPICE tool |
| `simulation_notes.md` | This file |

---

## Circuit Description

```
SG3525 Model          IR2110 Behavioral Model           4× IRF640 (parallel)
─────────────         ──────────────────────────        ──────────────────────
VPWM (PULSE)          Rdel (50 Ω) + Cdel (3 nF)        Each MOSFET has:
0 – 12 V              → propagation delay ≈ 100 ns       • Rg = 10 Ω  (gate damp)
50 kHz  50 %    ───►  B1 (behavioral, 0/VCC output) ──► • Rgs = 10 kΩ (pull-down)
                      Rout (5 Ω output impedance)  ──► • Dz = 15 V zener (opt.)
                      LO bus                             Source → GND
                                                         Drain  → RLOAD → VBUS
```

**Decoupling on VCC:**
Three capacitors in parallel at the IR2110 supply pin:
- C1 = 100 nF ceramic (high-frequency bypass)
- C2 = 1 µF ceramic/film (mid-frequency bypass)
- C3 = 10 µF electrolytic (bulk charge reservoir)

---

## How to Run in LTspice

### Using the Schematic (`.asc`)

1. Open **LTspice XVII** (or LTspice IV).
2. **File → Open** → select `IR2110_4xIRF640_50kHz.asc`.
3. Verify the schematic loads without errors (pink wires indicate disconnected nets; fix if any appear).
4. Press **Run** (green play button) or **Simulate → Run**.
5. LTspice executes `.tran 10n 200u 0 10n UIC` automatically.

### Using the Netlist (`.cir`)

1. Open **LTspice**.
2. **File → Open** → set file type to *SPICE netlist (\*.cir)* → select `IR2110_simulation.cir`.
3. Press **Run**.

> **Note:** Both files use the same IRF640 model parameters and IR2110 behavioral subcircuit, so results are identical.

---

## Recommended Probe Signals

After the simulation finishes, add waveform traces:

### Gate Voltages (should all reach ≈ 12 V when ON)
```
V(G1)   V(G2)   V(G3)   V(G4)
```

### IR2110 Output and PWM Input
```
V(LO)    V(PWM)
```

### MOSFET Drain Currents (via sense resistors in `.cir`)
```
I(RS1)   I(RS2)   I(RS3)   I(RS4)
```
*In the `.asc` schematic, use `Id(M1)` `Id(M2)` `Id(M3)` `Id(M4)` instead.*

### Load Voltage and Current
```
V(DRAIN)    I(RLOAD)
```

---

## Expected Simulation Results

### Gate Waveform
- **Rise time** (10 %→90 % of 12 V): approximately 150 – 300 ns
  (dominated by Rg+Rgs with MOSFET input capacitance Ciss ≈ 1 nF)
- **Fall time**: similar to rise time
- **On voltage**: 11.8 – 12 V (small drop across Rout)
- **Off voltage**: 0 V (Rgs holds gate low)

### Propagation Delay
- IR2110 model adds ≈ 100 – 150 ns delay (Rdel × Cdel = 150 ns, threshold at 50 %)

### Current Sharing
- All four MOSFETs should carry equal current (≈ 1.2 A each at 48 V / 10 Ω / 4 FETs = 1.2 A per FET when on)
- Total load current ≈ 4.8 A when all MOSFETs are on (VBUS / RLOAD = 48 V / 10 Ω = 4.8 A)

### Gate Ringing Check
- With Rg = 10 Ω, ringing should be well damped
- If oscillation appears, increase Rg to 22 Ω or add a small ferrite bead in series

---

## Measurement Checklist

- [ ] Gate voltages (G1–G4) swing 0 → 12 V in phase
- [ ] All four gate waveforms are nearly identical (< 20 ns skew)
- [ ] No sustained ringing after switching transitions
- [ ] Drain current rises when gate reaches ~4 V (IRF640 Vth ≈ 4 V)
- [ ] Load current ≈ 4.8 A when ON, 0 A when OFF
- [ ] IR2110 VCC stays at 12 V (decoupling capacitors hold rail stable)

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| Simulation does not converge | Stiff behavioral source | Add `.options RELTOL=0.01` or increase `ABSTOL` |
| Gates don't reach 12 V | B1 expression not resolving VCC net | Check FLAG `VCC` is present at VVCC + pin |
| All waveforms flat | `.tran` directive missing | In `.cir` files run `.tran 10n 200u 0 10n UIC`; in LTspice schematics enter `!.tran 10n 200u 0 10n UIC` (the `!` prefix is LTspice's schematic notation for a SPICE directive) |
| Unequal gate drive | Pin assignment mismatch | Confirm each Rg connects from LO to individual gate node |
| Pink/red wires in schematic | Disconnected net | Reconnect highlighted wire to nearest component pin |

---

## Design Notes

### Why Individual Gate Resistors?
Parallel MOSFETs can oscillate at their combined gate loop inductance / capacitance resonant frequency if gates are tied directly. Individual 10 Ω resistors damp this effectively and allow minor Vth mismatch without shoot-through risk.

### IR2110 vs Direct SG3525 Drive
The SG3525 can source/sink approximately 500 mA peak. Each IRF640 has Qg ≈ 72 nC, so 4 in parallel need 288 nC total. At 50 kHz and Vgs = 12 V this requires:

> I_avg = Qg_total × f = 288 nC × 50 kHz = **14.4 mA average gate current**
> I_peak (during switching) = Qg_total / t_rise ≈ 288 nC / 100 ns = **2.88 A peak**

The SG3525's 500 mA output stage is more than sufficient for the 14.4 mA average, but the instantaneous peak current during each switching transition exceeds 2 A — well beyond the SG3525's capability. The IR2110 provides this ~2 A peak drive, reducing rise/fall time from several microseconds (with direct SG3525 drive) to a few hundred nanoseconds.

### Zener Gate Protection
The 15 V zeners (DZ1–DZ4) clamp the gate-source voltage below the IRF640 gate oxide limit (±20 V). They are included in `IR2110_simulation.cir` but omitted from the schematic for clarity. Add `SYMBOL zener` components connected cathode-to-gate and anode-to-source if needed.

### Extending the Simulation
- **Inductive load**: replace RLOAD with a series RL and add a freewheeling diode from DRAIN to VBUS
- **Higher bus voltage**: increase VBUS (IRF640 rated for 200 V; keep VBUS < 150 V with margin)
- **Temperature sweep**: add `.STEP PARAM temp LIST 25 50 100` and `.TEMP {temp}`
- **Efficiency estimate**: add `B_Ploss` behavioral source computing `V(DRAIN)*I(RLOAD)`

---

## Component Reference

| Ref | Value | Function |
|---|---|---|
| VVCC | 12 V DC | IR2110 driver supply |
| VBUS | 48 V DC | Load bus supply |
| VPWM | PULSE(0 12 0 10n 10n 9.99u 20u) | SG3525 PWM model |
| C1 | 100 nF | VCC ceramic bypass |
| C2 | 1 µF | VCC film/ceramic bypass |
| C3 | 10 µF | VCC electrolytic bulk cap |
| Rdel | 50 Ω | IR2110 input delay model |
| Cdel | 3 nF | IR2110 input delay model |
| B1 | Behavioral | IR2110 low-side output stage |
| Rout | 5 Ω | IR2110 output resistance model |
| Rg1–Rg4 | 10 Ω | Gate damping resistors |
| Rgs1–Rgs4 | 10 kΩ | Gate pull-down resistors |
| DZ1–DZ4 | 15 V zener | Gate overvoltage protection |
| M1–M4 | IRF640 | 200 V / 18 A N-ch power MOSFET |
| RLOAD | 10 Ω | Resistive demonstration load |
