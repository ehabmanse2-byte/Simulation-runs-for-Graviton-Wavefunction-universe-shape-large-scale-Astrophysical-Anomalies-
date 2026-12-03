# Cosmic Circulation, Graviton Wavefunctions, 3D Inverse Spectral Tomography, and ARCADE 2 Thermal Verification of the Closed Quantum Superfluid Universe

[![License: MIT](https://shields.io)](https://opensource.org)
[![ORCID](https://shields.io)](https://orcid.org)
[![DOI](https://zenodo.org/badge/github/1482791427.svg)](https://doi.org/10.5281/zenodo.24803821)

**Author:** Ehab Mohamed Abdel Gwad Manse (Independent Researcher, Cairo, Egypt)  
**Email:** `ehabmanse2@gmail.com`
**ORCID:** https://orcid.org/0009-0009-4846-6188
---

## Overview
This repository archives the complete, reproducible Python simulation suite, ODE/BVP solvers, archival astronomical queries, and 50,000-step Bayesian Markov Chain Monte Carlo (MCMC) validation notebooks accompanying **Paper III** of the *Unified Quantum Superfluid Cosmological Framework*:

> *"Chiral Cosmic Circulation, Quantum Superfluid Graviton Wavefunctions, Orbital Precession Dynamics, 3D Inverse Spectral Tomography of the Closed Universe, and Resolution of Large-Scale Astrophysical Anomalies"*

All five simulations operate under a **strict zero-free-parameter protocol**, deriving every constant directly from Planck constants ($\hbar, c, G$), the Hubble rate ($H_0 = 70\,\mathrm{km/s/Mpc}$), and the empirically calibrated crystallization thresholds established in Papers I & II ($\chi_{\text{crit}} = 4.2 \times 10^4$, $\chi_{\text{DE, crit}} = 6.1 \times 10^4$, $E_{\text{crit}} = 35.2\,\mathrm{meV}$).

---

## Reproducible Simulation Suite (Simulations 1–5)

| Notebook | Physical Domain & Equations Solved | Key Quantitative Outputs |
| :--- | :--- | :--- |
| **`Simulation_1_Graviton_Wave_Newtonian_MCMC.ipynb`** | Scale-invariant graviton phase-wave ($\Psi_g$) across Hydrogen, Periodic Table ($Z^2/A$), and Solar System ($1/a$); Euler–Madelung Newtonian reduction; Bohr–Wheeler/chiral nuclear stability ($\mathcal{W}_{\text{nuc}} \le 1$); BH horizon collapse; Mercury perihelion & 28 lunar mansions + 50,000-step MCMC. | $m_{g,\text{H}} = 6.366 \times 10^{-33}\,\mathrm{eV}/c^2$<br>$m_{g,\oplus} = 9.964 \times 10^{-34}\,\mathrm{eV}/c^2$<br>$g_\oplus = 9.80336\,\mathrm{m/s^2}$<br>$\Delta\varpi_{\text{Merc}} = 42.982''/\mathrm{cy}$ |
| **`Simulation_2_3D_Universe_Spectral_Tomography.ipynb`** | Radial Helmholtz cavity BVP; boundary resonance $\nu_{Q,\text{now}}$ & shock clock $\Delta t_{\text{shock}}$; archival query across **2,950 ALMA Band-1** & **NASA WMAP Ka/Q** continuum sky nodes + 50,000-step MCMC. | $\nu_{Q,\text{now}} = 34.46\,\mathrm{GHz}$<br>$R_0 = 5174.6\,\mathrm{Mpc}$ ($16.88\,\mathrm{Gly}$)<br>$\Delta t_{\text{shock}} = 92.98\,\mathrm{Gyr}$ |
| **`Simulation_5_ARCADE2_Boundary_Thermal_Verification.ipynb`** | Thermodynamic Wien brightness signatures of initial boundary shock ($T_{\text{Barzakh}}$) and present wall ($T_{Q,\text{now}}$); sub-cutoff radio excess comparison against **NASA ARCADE 2**, **Planck LFI**, and **COBE/FIRAS**; collinear CMB peak verification. | $T_{\text{Barzakh}} = 144.78\,\mathrm{K}$ ($8.51\,\mathrm{THz}$)<br>$T_{Q,\text{now}} = 0.5862\,\mathrm{K}$ ($34.46\,\mathrm{GHz}$)<br>$\chi^2: 56.78 \to 0.12$ ($\Delta\chi^2 = -56.66$) |
| **`Simulation_3_Chiral_Circulation_S8_Birefringence.ipynb`** | Unadjusted rotating Madelung–Poisson growth ODE (`RK45`) for $S_8$ clustering tension; 64-point Gauss–Legendre Fermi–Dirac integral for baryon asymmetry ($\eta_B$); redshift-integrated CMB chiral birefringence ($\Delta\alpha_{\text{pol}}$) + 50,000-step MCMC. | $S_8 = 0.693\text{--}0.764$<br>$\Delta\alpha_{\text{pol}} = 0.546^\circ$<br>$\Omega_{\text{cosmic}}(0) = 3.538 \times 10^{-19}\,\mathrm{rad/s}$ |
| **`Simulation_4_Megastructures_DF2_UHECR_FRB.ipynb`** | Quantum Bohm cored halos & DM-deficient galaxies (**NGC 1052-DF2/DF4**); closed-cavity spherical Bessel standing waves (**Big Ring** & **Giant Arc**); **UHECR** acceleration above GZK cutoff via Onsager–Feynman vortex waveguides; repeating **FRB** Faraday RM reversals + 50,000-step MCMC. | $D_{\text{ring}} = 414.0\,\mathrm{Mpc}$<br>$L_{\text{arc}} = 1014.4\,\mathrm{Mpc}$<br>$E_{\text{UHECR}} = 2.67 \times 10^{20}\,\mathrm{eV}$<br>$\mathrm{RM}: -185 \leftrightarrow +185\,\mathrm{rad\,m^{-2}}$ |

---

## Requirements & Execution
All notebooks run natively in **Google Colab** or any standard Python 3.9+ environment with:
```bash
pip install numpy scipy matplotlib astropy astroquery
```

## License
Released under the **MIT License**.
