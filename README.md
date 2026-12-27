# Computational Modeling of Physiological Systems — Biophysical Modeling of Focal Seizures

A Python and **NEURON** biophysical simulation reproducing and analyzing the paper *"Focal seizures are organized by feedback between neural activity and ion concentration changes"*. The project models how non-synaptic feedback between neural spiking and extracellular/intracellular ion concentration dynamics drives the initiation, evolution, and spontaneous termination of Seizure-Like Events (SLEs).

## Network Architecture & Biophysical Model
* **5-Cell Cortical Microcircuit:**
  * **4 Pyramidal Cells (Excitatory):** Two-compartment Hodgkin–Huxley neurons (soma + dendrite) with $I_{Na}$, $I_{Nap}$, $I_{Kdr}$, $I_{CaL}$, $I_{KAHP}$, $I_{KC}$, $I_{KM}$, $I_{leak}$, $\text{Na}^+/\text{K}^+$ pump, and $\text{Ca}^{2+}$ pump.
  * **1 Fast-Spiking Interneuron (Inhibitory):** Single-compartment neuron with $I_{Na}$, $I_{Kdr}$, $I_{leak}$, and $\text{Na}^+/\text{K}^+$ pump.
  * **Connectivity:** Recurrent excitatory AMPA synapses among pyramidal cells and onto the interneuron, with inhibitory $\text{GABA}_A$ feedback onto pyramidal somata.
* **Dynamic Ion Homeostasis (NMODL):**
  * Continuously tracks $[K^+]_o$, $[Na^+]_i$, and $[Cl^-]_i$ across somatic and dendritic compartments, incorporating transmembrane currents, longitudinal/radial diffusion, bath exchange, glial (astrocyte) buffering, KCC2 cotransporter flux, electrogenic $\text{Na}^+/\text{K}^+$ pump activity, and osmotic volume changes.

## Simulation Experiments & Key Findings

### 1. Full Seizure-Like Event (SLE) Simulation (180 s)
* Simulated spontaneous SLE progression recording **LFP**, pyramidal membrane voltage ($V_{PY}$), interneuron voltage ($V_{IN}$), and somatic/dendritic $[K^+]_o$, $[Na^+]_i$, and $[Cl^-]_i$.
* Successfully reproduced all clinical seizure phases: **Low-Voltage Fast (LVF) onset** driven by high-frequency interneuron firing ($\sim 150\text{ Hz}$), **tonic firing**, **clonic bursting**, and **post-ictal depression**.

### 2. Validation Against Experimental Data (`Guinea_Pig_SLE.mat`)
* Processed and plotted *in vitro* electrophysiological recordings from guinea pig brain tissue (LFP, $V_{PY}$, $V_{IN}$, and $[K^+]_o$).
* Confirmed biological fidelity: rapid interneuron discharge triggers a steep $[K^+]_o$ surge ($\sim 4\text{ mM} \to \sim 10\text{ mM}$), depolarizing pyramidal cells out of transient silencing into full ictal activity.

### 3. Fast–Slow Analysis with Imposed Ion Trajectories
* Disabled endogenous ion accumulation and applied piecewise-linear external trajectories for somatic/dendritic $[K^+]_o$ and $[Na^+]_i$.
* Demonstrated that elevated somatic $[K^+]_o$ initiates tonic firing, gradual dendritic $[K^+]_o$ elevation is critical for transitioning into the bursting phase, and sustained $[Na^+]_i$ plateauing drives electrogenic $\text{Na}^+/\text{K}^+$ pump hyperpolarization to terminate the seizure.

### 4. Role of Intracellular Chloride ($[Cl^-]_i$) Accumulation
* Compared network dynamics **without** vs. **with** $[Cl^-]_i$ accumulation (via $\text{GABA}_A$ receptors and KCC2).
* Without $[Cl^-]_i$ accumulation, KCC2 buffers extracellular $K^+$ and prevents full bursting; with $[Cl^-]_i$ accumulation, depolarizing shifts in $E_{Cl}$ and $E_{GABA}$ cause a collapse of inhibition, acting synergistically with $[K^+]_o$ to sustain full SLEs.

### 5. Post-Ictal Excitability Analysis
* Replaced background noise with periodic test pulses (every 5 s) to probe pyramidal cell excitability before and after seizure termination.
* Showed that post-ictal unresponsiveness is directly caused by prolonged hyperpolarizing $\text{Na}^+/\text{K}^+$ pump currents ($I_{\text{pump}}$) clearing accumulated intracellular sodium.

## Repository Structure
* `*.ipynb` — Main Python/NEURON notebook for compiling NMODL mechanisms (`nrnivmodl`), running simulations, loading experimental `.mat` data, and generating plots.
* `*.mod` — Compiled NMODL biophysical mechanism files (ion channels, `kcc2.mod`, `nakpump.mod`, `capump.mod`, `is_GABA.mod`, `saccum*.mod`, `daccum*.mod`, etc.).
* `init.hoc` — NEURON network initialization and topology script.
* `Guinea_Pig_SLE.mat` — Experimental *in vitro* seizure dataset for model validation.
* `report.pdf` — Complete technical report detailing mathematical formulations, simulation analyses, and implementation challenges.

## Tools & Libraries
* **Simulator & Language:** NEURON (`neuron`, NMODL/`nrnivmodl`, HOC), Python 3
* **Scientific Computing & Plotting:** `NumPy`, `SciPy`, `Matplotlib`
```[cite: 359, 360, 362, 363, 364, 365, 366, 367, 368, 369, 370, 371, 372, 373, 374, 375, 377, 378]

