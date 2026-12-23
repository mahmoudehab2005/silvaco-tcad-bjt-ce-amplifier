# Silvaco TCAD: Vertical NPN BJT & Common-Emitter Amplifier

2D semiconductor device simulation and mixed-mode circuit characterization in **Silvaco Victory Device** and **Victory Visual**. This project builds a vertical silicon NPN bipolar junction transistor from physical doping profiles, extracts its DC and small-signal parameters directly from TCAD physics, verifies base-width modulation (the Early effect), simulates a mixed-mode common-emitter (CE) amplifier across DC and transient regimes, and benchmarks it against a long-channel NMOS common-source (CS) amplifier at identical bias current and load resistance.

**Tools:** Silvaco Victory Device (2D TCAD & MixedMode), Silvaco Victory Visual

---

## 1. Vertical NPN BJT Structure & Equilibrium Bands

A 4.0 μm × 3.0 μm vertical silicon NPN BJT is simulated with top emitter/base electrodes, a bottom collector substrate contact, refined meshing at both p–n junctions, and four uniform doping layers:

| Region | Depth *y* (μm) | Doping Type & Concentration |
| :--- | :---: | :---: |
| Emitter | 0.00 – 0.20 | n<sup>+</sup>, 1.0 × 10<sup>19</sup> cm<sup>−3</sup> |
| Base (*W*<sub>B</sub> = 0.30 μm) | 0.20 – 0.50 | p-type, 1.0 × 10<sup>17</sup> cm<sup>−3</sup> |
| Collector | 0.50 – 2.30 | n-type, 1.0 × 10<sup>16</sup> cm<sup>−3</sup> |
| Buried Sub-collector | 2.50 – 3.00 | n<sup>+</sup>, ~5.0 × 10<sup>18</sup> cm<sup>−3</sup> |

* **Equilibrium (*V*<sub>BE</sub> = *V*<sub>CE</sub> = 0 V):** The Fermi level (*E*<sub>F</sub>) stays flat across the vertical cutline (*x* = 0.5 μm), confirming zero net current.
* **Buried n<sup>+</sup> Sub-collector:** Steps the conduction band (*E*<sub>C</sub>) closer to *E*<sub>F</sub> at the bottom contact, reducing collector series resistance and forming a low-resistance ohmic contact. Removing it leaves *E*<sub>C</sub> flat to the collector boundary.

---

## 2. DC Characterization & Small-Signal Parameters

* **Gummel Sweep (*V*<sub>CE</sub> = 2.0 V):** Straight, parallel *I*<sub>C</sub> and *I*<sub>B</sub> curves across the mid-bias active region, with low-bias space-charge recombination and high-bias series-resistance/high-level-injection roll-off.
* **Selected Bias Point:** *V*<sub>BE</sub> = **0.650 V**, sitting on the flat peak of current gain (**β ≈ 54.0**) with *I*<sub>C0</sub>' = **5.86727 × 10<sup>−7</sup> A/μm**.
* **Transconductance (*g*<sub>m</sub>, fine sweep 0.6475–0.6525 V):**
  * Measured: *g*<sub>m</sub>'(meas) = **2.211 × 10<sup>−5</sup> S/μm**
  * Ideal (*V*<sub>T</sub> = 25.9 mV): *g*<sub>m</sub>'(ideal) = *I*<sub>C0</sub>' / *V*<sub>T</sub> = **2.265 × 10<sup>−5</sup> S/μm** (**97.6%** agreement)
* **Output Characteristics & Early Effect (*V*<sub>CE</sub> = 0–5 V at fixed *I*<sub>B</sub>):**
  * Active-region slope (`out4`, 1.0–5.0 V): *m* = **1.169 × 10<sup>−6</sup> A/(V·μm)**
  * Early voltage: ***V*<sub>A</sub> = 14.43 V**
  * Output resistance: *r*<sub>o</sub>' = **24.60 MΩ·μm** at Q-point; scaled ***r*<sub>o</sub> = 14.43 kΩ** at *I*<sub>C</sub> = 1.0 mA.

---

## 3. Base-Width Modulation (Early Effect)

Vertical cutlines (*x* = 0.5 μm) at fixed base current (*I*<sub>B</sub> = 4.0 × 10<sup>−7</sup> A/μm) compare neutral base width (measured at half-plateau *p* = 5.0 × 10<sup>16</sup> cm<sup>−3</sup>) and energy bands at *V*<sub>CE</sub> = 1 V and 5 V:

| Condition | Left Edge *y*<sub>start</sub> (μm) | Right Edge *y*<sub>end</sub> (μm) | Neutral Base Width *W*<sub>B</sub> (μm) |
| :--- | :---: | :---: | :---: |
| *V*<sub>CE</sub> = 1 V | 0.231 | 0.471 | **0.240** |
| *V*<sub>CE</sub> = 5 V | 0.231 | 0.425 | **0.194** |

* **Mechanism:** The emitter–base edge remains fixed while higher *V*<sub>CE</sub> increases base–collector reverse bias, expanding its depletion region inward into the base and dropping the collector bands by **4.0 eV**.
* **Verification:** Since *I*<sub>C</sub> ∝ 1/*W*<sub>B</sub>, the width ratio *W*<sub>B</sub>(1 V) / *W*<sub>B</sub>(5 V) = **1.24** closely matches the measured current ratio *I*<sub>C</sub>(5 V) / *I*<sub>C</sub>(1 V) = **1.26** (~1.7% difference).

---

## 4. Mixed-Mode Common-Emitter Amplifier

The 2D TCAD transistor is embedded directly into a mixed-mode SPICE circuit biased for *V*<sub>CC</sub> = 5.0 V, *I*<sub>C</sub> = 1.0 mA, and mid-rail *V*<sub>out</sub> ≈ 2.5 V:

* **Design Parameters:** *V*<sub>BIAS</sub> = **0.65 V**, width *W* = **1704.4 μm**, collector load *R*<sub>C</sub> = **2.5 kΩ**.

| Metric | Formula / Condition | Value |
| :--- | :--- | :---: |
| *g*<sub>m</sub> (ideal) / *g*<sub>m,meas</sub> | *I*<sub>C</sub> / *V*<sub>T</sub> vs. *g*<sub>m</sub>' × *W* | 38.61 mS / 37.69 mS |
| *r*<sub>π</sub> / *r*<sub>o</sub> | *β* / *g*<sub>m</sub> and *V*<sub>A</sub> / *I*<sub>C</sub> | 1.40 kΩ / 14.43 kΩ |
| Effective load *R*<sub>L,eff</sub> | *R*<sub>C</sub> ∥ *r*<sub>o</sub> | 2.131 kΩ |
| *A*<sub>v1</sub> (ideal) | −*g*<sub>m</sub> *R*<sub>C</sub> | −96.5 V/V |
| *A*<sub>v2</sub> (with *r*<sub>o</sub>) | −*g*<sub>m</sub> (*R*<sub>C</sub> ∥ *r*<sub>o</sub>) | −82.3 V/V |
| *A*<sub>v3</sub> (measured *g*<sub>m</sub> & *r*<sub>o</sub>) | −*g*<sub>m,meas</sub> (*R*<sub>C</sub> ∥ *r*<sub>o</sub>) | −80.3 V/V |
| **Measured DC Gain (*A*<sub>v,DC</sub>)** | Slope around 0.650 V (*V*<sub>out,Q</sub> = 2.438 V, *I*<sub>C,Q</sub> = 1.025 mA) | **−84.71 V/V** |
| **Measured AC Gain (\|*A*<sub>v,AC</sub>\|)** | 2 mV peak, 10 MHz sine (*V*<sub>out,pp</sub> = 325.2 mV, 180° inverted) | **81.30 V/V** |

* **Large-Signal Clipping (50 mV peak, 10 MHz):** Output swings from **0.0264 V** to **4.553 V** (*V*<sub>out,pp</sub> = 4.527 V)—flattening on the bottom in hard saturation (*V*<sub>CE,sat</sub> ≈ 26.4 mV) during positive input swings, and smoothly compressing near 4.55 V in the exponential cut-off knee during negative swings.

---

## 5. NMOS Common-Source Benchmark (BJT vs. MOSFET)

A long-channel n-MOSFET (*L* = 1.0 μm, *t*<sub>ox</sub> = 20 nm, *N*<sub>A</sub> = 1.0 × 10<sup>17</sup> cm<sup>−3</sup>, n<sup>+</sup> S/D 1.0 × 10<sup>20</sup> cm<sup>−3</sup>, CVT + SRH models) is simulated and scaled to the same quiescent current (~1.0 mA) and load resistor (2.5 kΩ):

* **Extraction & Scaling:** *V*<sub>t</sub> = **0.850 V** (from linear extrapolation at *V*<sub>DS</sub> = 0.1 V), scaled width ***W* = 70.67 μm** (*V*<sub>OV</sub> ≈ 0.65 V), *R*<sub>D</sub> = **2.5 kΩ**.
* **Common-Source Q-Point & Gain:** *V*<sub>out</sub> = 2.518 V (*I*<sub>D,Q</sub> = 0.993 mA) at *V*<sub>in</sub> = 2.050 V, giving ***A*<sub>v,DC</sub> = −6.46 V/V** (*g*<sub>m,eff</sub> ≈ 2.58 mS).

| Parameter | BJT Common-Emitter | MOSFET Common-Source |
| :--- | :---: | :---: |
| Quiescent Current (*I*<sub>Q</sub>) | 1.025 mA (*V*<sub>BE</sub> = 0.650 V) | 0.993 mA (*V*<sub>GS</sub> = 2.050 V, *V*<sub>OV</sub> ≈ 0.65 V) |
| Load Resistor (*R*<sub>L</sub>) | 2.5 kΩ | 2.5 kΩ |
| Ideal *g*<sub>m</sub> | *I*<sub>C</sub> / *V*<sub>T</sub> = 38.61 mS | 2*I*<sub>D</sub> / *V*<sub>OV</sub> = 3.08 mS |
| Ideal Gain (−*g*<sub>m</sub> *R*<sub>L</sub>) | −96.5 V/V | −7.69 V/V |
| **Measured DC Gain (*A*<sub>v,DC</sub>)** | **−84.71 V/V** | **−6.46 V/V** |

At the same bias current and load resistance, the BJT achieves **13.1× higher voltage gain** than the MOSFET. From their current equations, *g*<sub>m,BJT</sub> / *g*<sub>m,MOS</sub> = *V*<sub>OV</sub> / (2*V*<sub>T</sub>) = 0.65 / (2 × 0.0259) = **12.5×**, because BJT transconductance scales with the small thermal voltage *V*<sub>T</sub> (25.9 mV) rather than a much larger gate overdrive *V*<sub>OV</sub> (~650 mV).

---

## Execution Order

All simulation decks are located in `decks/`:

1. **BJT Workflow:** Run the NPN structure deck first to generate `npn_eq.str`, then run the Gummel/gm, output-characteristics, base-width modulation, and common-emitter amplifier decks. In the CE amplifier deck, uncomment one run block (DC, 2 mV transient, or 50 mV transient) at a time.
2. **MOSFET Workflow:** Run the NMOS structure deck to generate `nmos_eq.str`, then run the common-source amplifier deck.
3. **Viewing Mixed-Mode Outputs:** Open `ce_dc.log`, `ce_tran_2mv.log`, `ce_tran_50mv.log`, and `cs_dc.log` in Victory Visual after simulation finishes.
