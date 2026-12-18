# Fabrication and Characterization of a Chemiresistive Gas Sensor

[![Institution - IIT Jodhpur](https://img.shields.io/badge/Institution-IIT_Jodhpur-003366?style=flat&logo=academia)](https://www.iitj.ac.in)
[![Department - Electrical Engineering](https://img.shields.io/badge/Department-Electrical_Engineering-darkblue?style=flat)](https://ee.iitj.ac.in)
![Device - In2O3 Chemiresistive Sensor](https://img.shields.io/badge/Device-In2O3%20Gas%20Sensor-orange?style=flat)
![Deposition - RF Sputtering & Thermal PVD](https://img.shields.io/badge/Deposition-RF%20Sputtering%20%26%20Thermal%20PVD-teal?style=flat)
![Instrumentation - Keithley SMU & Analog Discovery 2](https://img.shields.io/badge/Instrumentation-Keithley%20SMU%20%26%20AD2-purple?style=flat)
![Status - Completed](https://img.shields.io/badge/Status-Completed-success?style=flat)

> **Author:** Shrey Painuli (M25EET007)  
> **Course:** Microsystems Fabrication Technology  
> **Course Instructor:** Prof. Mahesh Kumar  
> **Department:** Department of Electrical Engineering, Indian Institute of Technology (IIT) Jodhpur  

---

## ⚡ Project Overview

This repository documents the end-to-end cleanroom microfabrication, physical thin-film deposition, and multi-modal electrical characterization (both **DC** and **AC complex impedance spectroscopy**) of an **Indium Oxide (In<sub>2</sub>O<sub>3</sub>) chemiresistive gas sensor**.

The device uses a planar **interdigitated electrode (IDE)** geometry built on a thermally oxidized Silicon wafer (**Si / SiO<sub>2</sub>, ~300 nm**):
- **Substrate & Isolation:** High-resistivity Silicon passivated with **~300 nm thermally grown SiO<sub>2</sub>**
- **Active Sensing Layer:** RF magnetron-sputtered **n-type In<sub>2</sub>O<sub>3</sub> (~100 nm)** wide-bandgap semiconductor (E<sub>g</sub> ≈ 3.6 eV) whose conductivity is governed by native oxygen vacancies (V<sub>O</sub><sup>••</sup> + 2e<sup>−</sup>)
- **Interdigitated Electrodes:** Thermally evaporated, shadow-masked **Cr/Au (20/80 nm)** comb contacts with ~150 µm finger gaps

Electrical measurements on a **Keithley SMU** verify quasi-ohmic contact behavior (R<sub>baseline</sub> ≈ 2.0 MΩ @ 4.0 V), repeatable room-temperature sensing to **50 ppm reducing gas (H<sub>2</sub>S / H<sub>2</sub>)** across 4 cycles (response rising from **1.74%** to **3.24%**), and stable multi-frequency **AC complex impedance cycling** across **20+ consecutive gas on/off cycles** using a **Digilent Analog Discovery 2** and automated 3-channel Mass Flow Controller (MFC) gas manifold.

<p align="center">
  <img src="assets/gas_sensor_workflow.png" alt="In2O3 Chemiresistive Gas Sensor Fabrication & Characterization Workflow" width="100%"/>
</p>

---

## 🧪 1. Substrate Cleaning & Surface Conditioning (Si/SiO<sub>2</sub>)

Substrate surface purity directly governs oxide nucleation density, interfacial trap states, and thin-film adhesion. High-resistivity Si wafers with ~300 nm thermal SiO<sub>2</sub> were handled strictly by wafer edges with cleanroom tweezers and cleaned via a sequential **4-stage ultrasonic degreasing protocol**:

| Stage | Chemical Solvent | Bath Condition | Duration | Governing Physical & Chemical Rationale |
| :---: | :--- | :---: | :---: | :--- |
| **1** | **Acetone** (CH<sub>3</sub>COCH<sub>3</sub>) | Ultrasonic (25°C) | 10 min | Dissolution and acoustic cavitation stripping of non-polar greases and waxes |
| **2** | **Cascade DI Water** | Immersion rinse | Cascade | Complete displacement of contaminated acetone, preventing chemical re-deposition |
| **3** | **Isopropanol (IPA)** | Ultrasonic (25°C) | 10 min | Stripping of residual acetone stains; displaces fine polar residues |
| **4** | **Filtered N<sub>2</sub> Gas** | High-pressure jet | Blow dry | Complete inert moisture displacement and particle-free dehydration |

| (a) Cleanroom Ultrasonic Bath | (b) Substrates in Solvent Beaker |
| :---: | :---: |
| <img src="assets/fig1a_ultrasonic_bath.jpg" width="180"/> | <img src="assets/fig1b_beaker_submersion.png" width="480"/> |
| *Rivotek ultrasonic bath processor with reagent wash bottles* | *Si/SiO<sub>2</sub> substrate pieces immersed in solvent beaker* |

---

## 🟣 2. Oxide Deposition & Shadow-Masked IDE Metallization

### RF Magnetron Sputtering of In<sub>2</sub>O<sub>3</sub> (~100 nm)
Radio-frequency (`13.56 MHz`) magnetron sputtering with an auto-matching network was used to deposit the ~100 nm In<sub>2</sub>O<sub>3</sub> sensing film at room temperature from a sintered ceramic target without dielectric target charging.

<p align="center">
  <img src="assets/fig2_sputtering_plasma.jpg" alt="Multi-port high-vacuum RF sputtering chamber glowing Argon plasma" width="560"/><br/>
  <em>Multi-port high-vacuum RF sputtering chamber viewport displaying pink-violet Ar<sup>+</sup> plasma discharge during In<sub>2</sub>O<sub>3</sub> deposition</em>
</p>

| Process Parameter | Recorded Laboratory Value | Equipment Specification & Physical Role |
| :--- | :--- | :--- |
| **Deposition Technique** | RF Magnetron Sputtering (`13.56 MHz`) | Capacitive matching network; prevents dielectric target charging |
| **Sputtering Target** | High-Purity Sintered In<sub>2</sub>O<sub>3</sub> Ceramic | Direct stoichiometric source of indium and oxygen atomic species |
| **Process Gas & Flow** | Ultra-Pure Argon (Ar) @ `30 sccm` | Inert sputtering projectile gas metered via Mass Flow Controller (MFC) |
| **Applied RF Power** | `80 W` (Constant power mode) | Controls plasma sheath potential, ion bombardment energy, and yield |
| **Working / Base Vacuum** | Work `2.0 × 10⁻³ mbar` (`~1.5 mTorr`) \| Base `~1.0 × 10⁻⁵ mbar` | Turbomolecular pumping; maintains mean free path and film purity |
| **Deposition Duration** | `60 minutes` | Yields nominal thickness of **~100 nm** (growth rate ≈ 1.67 nm/min) |
| **Substrate Temperature** | Ambient / Unheated (`~25°C`) | Preserves disordered nanocrystalline defect matrix favorable for sensing |

### Interdigitated Electrode (IDE) Formation via Thermal Evaporation
A **Cr/Au (20/80 nm)** bilayer was thermally evaporated in high vacuum (`< 1 × 10⁻⁵ mbar`) through a clamped laser-cut stainless-steel hard stencil shadow mask (`~150 µm` finger gaps). The 20 nm Cr seed layer forms strong covalent bonds with surface oxygen (ΔH<sub>f</sub>°(Cr<sub>2</sub>O<sub>3</sub>) = −1139.7 kJ/mol) to anchor the 80 nm Au layer, while direct dry shadow masking avoids wet photolithography, developers, and etchants that would contaminate the active In<sub>2</sub>O<sub>3</sub> surface.

| (a) Fabricated In<sub>2</sub>O<sub>3</sub> Sensor Chip with IDE | (b) Precision Stainless-Steel Shadow Mask |
| :---: | :---: |
| <img src="assets/fig3a_sensor_chip.jpg" width="340"/> | <img src="assets/fig3b_shadow_mask.jpg" width="454"/> |
| *Completed In<sub>2</sub>O<sub>3</sub> chip with Cr/Au (20/80 nm) interdigitated electrodes* | *Laser-cut stainless-steel stencil mask used for dry IDE patterning* |

---

## 🎯 3. DC Electrical Characterization & Room-Temperature Gas Sensing

DC characterization was performed inside an analytical environmental probe chamber with tungsten micro-probes landed on the Cr/Au IDE pads connected to a **Keithley Source Measure Unit (SMU)**.

<p align="center">
  <img src="assets/fig4a_probe_chamber.jpg" alt="Sensor chip contacted in environmental probe chamber" width="560"/><br/>
  <em>Environmental probe chamber with tungsten needle micro-probes contacting the sensor IDE contact pads</em>
</p>

| (a) Measured Room-Temperature I–V Curve | (b) Dynamic I–t Response to 50 ppm Gas Pulses |
| :---: | :---: |
| <img src="assets/fig4b_iv_curve.jpg" width="400"/> | <img src="assets/fig4c_transient_it_response.jpg" width="400"/> |
| *Linear origin-crossing sweep (`-4 V` to `+4 V`, ~2.0 MΩ baseline)* | *Real-time transient current response over 4 cycles (30 min)* |

### DC Observations & Wolkenstein Chemisorption Kinetics
* **Quasi-Ohmic Contacts:** The `-4.0 V` to `+4.0 V` I–V sweep passes strictly through `(0 V, 0 A)` with negligible Schottky bending (`~2.0 µA` at `+4.0 V`, R<sub>baseline</sub> ≈ `2.0 MΩ`).
* **Baseline Air Current:** Stable in ambient air at I<sub>air</sub> ≈ **1.205 µA** (R<sub>air</sub> ≈ **3.32 MΩ** at V<sub>bias</sub> = `4.0 V`).
* **50 ppm Reducing Gas Pulses (H<sub>2</sub>S / H<sub>2</sub>, 4 Cycles / 30 min):** Current surged cleanly upon gas injection—peaking at **1.226 µA** in Cycle 1 (`ΔI ≈ 21 nA`, **Response ≈ 1.74%**) and reaching **1.244 µA** by Cycle 4 (`ΔI ≈ 39 nA`, **Response ≈ 3.24%**) before returning to baseline under zero-air purging.
* **Transduction Mechanism:** In ambient air (`T < 150°C`), physisorbed O<sub>2</sub> extracts conduction electrons (`O₂ + e⁻ → O₂⁻`), creating a depletion layer W<sub>dep</sub> and inter-grain barrier qV<sub>s</sub>. Reducing gases react catalytically with adsorbed oxygen ions (`2 H₂ + O₂⁻ → 2 H₂O + e⁻`; `H₂S + 3 O⁻ → H₂O + SO₂ + 3 e⁻`), injecting electrons back into the n-type In<sub>2</sub>O<sub>3</sub> conduction band and raising conductance.

---

## 🌐 4. Dynamic MFC Gas Delivery & AC Impedance Spectroscopy

### Automated Dynamic Gas Manifold & Sealed Test Cell
Three calibrated **Mass Flow Controllers (MFCs)** independently meter carrier gas (zero air) and target analyte lines into an in-line mixing tube feeding a sealed transparent test cell. Two yellow signal leads interface the IDE pads to a **Digilent Analog Discovery 2 (AD2)** impedance analyzer, while white heater leads connect to an external DC–DC buck-boost thermal controller.

| (a) Sensor Test Box with Analog Discovery 2 | (b) Multi-Channel MFC Gas Delivery Manifold |
| :---: | :---: |
| <img src="assets/fig5a_sensor_box_ad2.jpg" width="400"/> | <img src="assets/fig5b_mfc_gas_delivery.jpg" width="400"/> |
| *Sealed environmental cell wired to Digilent AD2 & buck-boost heater supply* | *Automated gas distribution manifold with three calibrated MFCs* |

### Complex AC Impedance Interrogation & Multi-Cycle Endurance
To overcome DC limitations (baseline drift, humidity sensitivity, and poor selectivity), complex AC impedance `Z(ω) = Z' + jZ''` was swept from `10 Hz` to `1 MHz` (`V_ac = 100 mV`), modeling the polycrystalline film as bulk grain resistance **R<sub>g</sub>** in series with a parallel grain-boundary network **(R<sub>gb</sub> ‖ C<sub>gb</sub>)**. Analyte chemisorption selectively modulates R<sub>gb</sub> and C<sub>gb</sub>, shifting relaxation frequency ω<sub>max</sub> = 1 / (R<sub>gb</sub>C<sub>gb</sub>) and providing multi-frequency feature vectors for gas mixture discrimination.

<p align="center">
  <img src="assets/fig6_impedance_cycling_plot.jpg" alt="Recorded multi-cycle complex impedance magnitude dataset" width="680"/><br/>
  <em>Live recorded multi-cycle impedance magnitude (|Z|) plot across 20+ consecutive gas injection and zero-air purge cycles showing crisp reversibility and baseline stability</em>
</p>

---

## 📋 5. Comprehensive Performance Summary

| Sensor / Operational Parameter | Measured Laboratory Value | Equipment Specification & Physical Role |
| :--- | :--- | :--- |
| **Substrate & Passivation Layer** | `Si / SiO2 (~300 nm thermal oxide)` | High electrical isolation preventing substrate leakage |
| **Active Sensing Film** | `In2O3 (~100 nm, RF Sputtered @ 80 W)` | Nanocrystalline wide-bandgap (3.6 eV) n-type oxide matrix |
| **Electrode Material / Geometry** | `Cr/Au (20/80 nm)` Interdigitated (IDE) | Shadow-masked dry definition (`~150 µm` gaps); high W/L collection |
| **Baseline DC Film Resistance** | R<sub>baseline</sub> ≈ `2.0 MΩ` (`@ 4.0 V, 25°C`) | Linear origin-crossing quasi-ohmic Cr/Au contact behavior |
| **Operating DC Bias Voltage** | V<sub>bias</sub> = `4.0 V` (Keithley SMU) | Low-power operating voltage for field sensor deployment |
| **Baseline Air Current (I<sub>air</sub>)** | I<sub>air</sub> ≈ `1.205 µA` (R<sub>air</sub> ≈ `3.32 MΩ`) | Stable ambient air baseline current in probe chamber |
| **Gas Injection Peak Current (I<sub>gas</sub>)** | `1.226 µA` (Cycle 1) ──► `1.244 µA` (Cycle 4) | Carrier injection surging conductance via oxygen desorption |
| **Sensor Response (ΔI / I<sub>air</sub>)** | **≈ 1.74%** (Cycle 1) to **3.24%** (Cycle 4) | Repeatable room-temp response to 50 ppm reducing gas |
| **AC Impedance Interrogation** | `|Z|(ω)`, `θ(ω)` from `10 Hz` to `1 MHz` | Analog Discovery 2; decouples grain from grain boundary |
| **Endurance & Cycling Stability** | `> 20+` continuous gas on/off cycles | Consistent `|Z|` pulse reproduction without baseline drift |

---

## 📚 References

1. N. Yamazoe, *"Toward innovations of gas sensor technology,"* Sensors and Actuators B: Chemical, vol. 108, pp. 2–14, 2005.
2. C. Wang, L. Yin, L. Zhang, D. Xiang, and R. Gao, *"Metal Oxide Gas Sensors: Sensitivity and Factors,"* Sensors, vol. 10, pp. 2088–2106.
3. G. F. Fine et al., *"Metal Oxide Semi-Conductor Gas Sensors in Environmental Monitoring,"* Sensors, vol. 10, pp. 5469–5502, 2010.
4. J. Janata, *"Principles of Chemical Sensors,"* 2nd ed., Springer, New York, NY, 2009.
