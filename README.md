# University Projects

Reports and code from the projects I worked on during my BSc in Aerospace Engineering at Politecnico di Milano.

**The reports are public** and stored directly in this repository as PDFs.
**The code is private.** Each project's `Code base` folder is a Git submodule that points to a separate private repository. You can open one only if you have been given access to it.

---

## Repository structure

```
Bachelor/
├── Analysis and simulations of aerospace systems/
│   ├── Report1_Cart_Pendulum_Control.pdf
│   ├── Report2_Proximity_Operations.pdf
│   └── Code base/
│       ├── ASSA1/            → submodule (private)
│       └── ASSA2/            → submodule (private)
├── Rocket propulsion Lab/
│   ├── Hybrid_propReport.pdf
│   └── Code base/            → submodule (private)
└── Senile statistics project/
    ├── SENILE_Report.pdf
    └── Code base/            → submodule (private)
```

---

## How to access the content

### Reading the reports

You need no access to read the reports. Open the PDFs on GitHub, or clone the repository:

```bash
git clone https://github.com/Wollezz/University-projects.git
```

A plain clone downloads the reports only. The `Code base` folders stay empty.

### Getting the code

1. **Ask me for access** and tell me which project you are interested in. Access is granted one project at a time.
2. **Accept the GitHub invitation** you receive for each project.
3. **Clone with submodules:**

   ```bash
   git clone --recurse-submodules https://github.com/Wollezz/University-projects.git
   ```

   If you already cloned the repository without submodules:

   ```bash
   git submodule update --init --recursive
   ```

   To fetch a single project only:

   ```bash
   git submodule update --init "Bachelor/Senile statistics project/Code base"
   ```

Git reports an authentication error for every project you have no access to. This is expected: the projects you can access download normally.

---

## Projects

Each summary keeps the assignment to a single line. The rest covers the work we did beyond what was required.

### 1. Cart-Pendulum Control

📄 [Report](Bachelor/Analysis%20and%20simulations%20of%20aerospace%20systems/Report1_Cart_Pendulum_Control.pdf) · 🛠 MATLAB / Simulink · Analysis and Simulation of Aerospace Systems, Lab 01 · A.Y. 2025/2026

**The assignment:** model an inverted pendulum on a cart, simulate it, linearise it, and stabilise it with PD/PID control and then with state feedback and an observer.

**Beyond the assignment:**

- **Added Design requirements with a physical rationale.** 
- **PID tuning as an optimisation problem.** We compared three tuning approaches. The winning one extends the ITAE criterion with a penalty on control current, because the classical ITAE assumes an open-loop stable plant and this one is unstable. The gains are then minimised with the gradient-free Nelder–Mead simplex method.
- **Robust stability for every controller.** Each controller (PID, pole placement, full compensator, compensator with motor dynamics) gets a Nyquist analysis with gain and phase margins, which the assignment did not ask for.
- **The bonus task done in full.** The motor's electrical dynamics are added to the plant, including an analysis of the resulting stiffness and a redesign of the compensator.
- **Solver benchmarking.** ODE solvers and tolerances are compared on accuracy and on execution time, in MATLAB and in Simulink.
- **A single, modular Simulink model.** Variant subsystems swap plant, controller and observer from MATLAB, and typed Bus objects carry the signals. The model contains no MATLAB Function blocks and runs in Accelerator mode, which made the large parametric campaigns affordable.
- **Full analytical derivations.** The report includes Lagrangian modelling, the linearisation and a symbolic computation of the transfer matrix.

*Team: Luca Borgonovo, Alessandro Cartocci, Simone Carrassi, Reda El Ghandour.*

### 2. Orbital Proximity Operations

📄 [Report](Bachelor/Analysis%20and%20simulations%20of%20aerospace%20systems/Report2_Proximity_Operations.pdf) · 🛠 MATLAB / Simulink / Stateflow · Analysis and Simulation of Aerospace Systems, Lab 02 · A.Y. 2025/2026

**The assignment:** simulate the relative motion of a Chaser around a Target in a 500 km circular orbit. Then compare the non-linear and linearised (Clohessy–Wiltshire) models, design a two-impulse closing manoeuvre and control the final approach.

**Beyond the assignment:**

- **Spectral and modal analysis.** The eigenstructure of the linearised system shows why it is Lyapunov-unstable: it has a defective zero eigenvalue. The analytical solution is then decomposed into its natural motions, namely the 2:1 relative ellipse, the out-of-plane oscillation and the along-track secular drift.
- **Optimal guidance instead of a textbook controller.** We discarded per-axis PID and pole placement with a justification. In their place, a ZEM/ZEV feedback guidance law is derived analytically from Pontryagin's Minimum Principle. It is closed-form, has a fixed time-to-go and minimises control energy. It is compared against a DrDv controller and validated on the full non-linear dynamics.
- **End-to-end mission simulation.** A modular Simulink model, with Stateflow handling the mission phases, flies the whole mission. Signal data types are chosen to keep memory usage low.

*Team: Luca Borgonovo, Alessandro Cartocci, Simone Carrassi, Reda El Ghandour.*

### 3. Hybrid Rocket Engine Design

📄 [Report](Bachelor/Rocket%20propulsion%20Lab/Hybrid_propReport.pdf) · 🛠 MATLAB + NASA CEA · Aerospace Propulsion Lab

**The assignment:** size an choose the design for an HTPB based hybrid upper stage (50 kN, 300 s burn, 20 bar maximum, expansion ratio 200), discuss the limits of that design, then pick an objective and improve the engine.

**Beyond the assignment:**

- **Arbitrary grain geometries.** The burnback is computed with a signed Minimum Distance Function on a raster grid, so any port shape can be simulated, star families included, not just a cylinder.
- **Thermochemistry for eight oxidisers.** NASA CEA is wrapped in MATLAB to build lookup tables for HTPB with GOX, LOX, H₂O₂ (two grades), N₂O, N₂O₄, IRFNA and FLOX.
- **Reformulating the problem before brute-forcing it.** We proved four structural properties of the governing equations. For example, burn time follows from an integral of the geometry alone, not from an ODE. These properties make the problem separable and leave a single degree of freedom, which decouples port-shape selection from engine sizing.
- **A two-phase optimiser.** Phase A ranks shapes on a normalised geometry. Phase B sizes the engine with the exact ODE model.
- **Proof that the circular port is optimal.** The proof is analytical, not just numerical. The circle minimises both the O/F drift and the unburnt sliver, so its optimality does not come from a trade-off and does not depend on the thermochemistry. The optimiser confirms it: the best star degenerates into a polygon that tends to the circle.
- **A multi-objective Pareto campaign.** It maps the trade-offs between loaded mass, thrust ripple and specific impulse.
- **Negative results documented.** Multi-port and rod-and-tube grains and aluminium doping were explored and set aside, each for a stated reason.

**Result:** cylindrical HTPB grain with 90% H₂O₂, mean thrust **50.10 kN**, mean specific impulse **345.74 s**, maximum thrust deviation 5.1%.

*Team: Alessandro Barbieri, Alessandro Cartocci, Ginevra Ceolato, Tommaso D'Angelo, Francesco Drago.*

### 4. SENILE: Statistical Evaluation of Noise Increase and Long-term Effects

📄 [Report](Bachelor/Senile%20statistics%20project/SENILE_Report.pdf) · 🛠 R + MATLAB · Statistics course, A.Y. 2025/2026

**The assignment:** a statistical analysis of a dataset of our choice, using descriptive statistics, inference and regression.

**Beyond the assignment:**

- **Real data with a real client.** The project was commissioned by Skyward Experimental Rocketry. It analyses actual logs from the MEMS inertial sensors (LSM6DSRX and VN100) of their sounding rockets, taken from static tests and three flight campaigns.
- **Distribution identification.** Normal, Student's t and Laplace fits are ranked with information criteria (AIC/BIC) and checked with seven normality tests. Sensor quantisation makes the classical tests reject Gaussianity, so skewness and kurtosis are added as a quantisation-robust check.
- **Sensor degradation measured.** Fisher and Fligner–Killeen tests show the noise variance rising sharply after a single flight.
- **Remaining useful life estimate.** A regression on about one year of logs tracks the noise growth. Against a threshold of σ = 0.05 m/s², an LSM6DSRX lasts about **2 years** before it needs recalibration or replacement.
- **Actionable conclusions for the client.** The analysis shows that low-cost sensors cannot support reliable cross-calibration, while the VN100 proved highly consistent (R² = 0.94). Recommendations for future campaigns follow from these results.

*Team: Alessandro Cartocci, Francesco Drago.*
