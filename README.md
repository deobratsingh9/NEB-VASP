# NEB-VASP
Here is a **concise and clean GitHub `README.md`** focused only on **description and method** for **NEB calculations** using VASP (Vienna Ab initio Simulation Package) and VTST Tools (no input file details):

---

# NEB Calculations using VASP + VTST Tools

This repository outlines the workflow for performing **Nudged Elastic Band (NEB) calculations** to determine the **minimum energy path (MEP)** and **activation energy barriers** using VASP (Vienna Ab initio Simulation Package) with VTST Tools.

NEB is widely used to study **diffusion, reaction pathways, and transition states** in materials and chemical systems.

---

# Method Overview

### 1. Initial and Final States

Define the **initial (reactant)** and **final (product)** configurations of the system.
These states represent the start and end points of the reaction or diffusion process.

---

### 2. Generate Intermediate Images

Use VTST Tools to create a series of **intermediate images** connecting the initial and final states.

* Images form a “chain” between the two states
* Provide an initial guess of the reaction pathway

---

### 3. NEB Optimization

Perform NEB calculations in VASP (Vienna Ab initio Simulation Package) to optimize all images simultaneously.

* Forces are projected along the path
* Spring forces maintain equal spacing between images
* The system converges to the **minimum energy path (MEP)**

---

### 4. Energy Profile Along the Path

After convergence, extract the **energy of each image** along the reaction coordinate.

This produces the **energy profile** of the system.

---

### 5. Transition State Identification

The highest energy point along the MEP corresponds to the **transition state (TS)**.

---

### 6. Activation Energy Barrier

[
E_a = E_{\text{TS}} - E_{\text{initial}}
]

This represents the **energy barrier** for the process.

---

# Key Concepts

* **Minimum Energy Path (MEP):** Lowest energy pathway between initial and final states
* **Transition State (TS):** Highest energy point along the path
* **Activation Energy (Ea):** Energy required to overcome the barrier

---

# Applications

* Surface diffusion
* Catalytic reaction mechanisms
* Atomic migration in solids
* Defect and interface dynamics

---

# Author

**Deobrat QMatX**
Computational Materials Science | DFT | Electronic Structure | Reaction Pathways
