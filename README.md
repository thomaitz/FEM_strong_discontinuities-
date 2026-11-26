# Finite Element Modeling of Strong Discontinuities (E-FEM / DSDA)

Python implementation of an **Embedded Finite Element Method (E-FEM)** using the **Discrete Strong Discontinuity Approach (DSDA)** to simulate strain localization, crack kinematics, and mesh-objective softening in solid mechanics.

## Overview
Standard continuum finite element models with strain softening suffer from pathological mesh sensitivity upon localization. This repository implements a custom finite element solver in Python (`E_FEM_DSDA_final.ipynb`) that embeds a strong displacement discontinuity directly within the element kinematics, decoupling the structural response from the finite element discretization.

Developed as part of the **STRAINS** Erasmus Mundus Master's program in Advanced Solid Mechanics.

## Repository Structure
- `E_FEM_DSDA_final.ipynb`: Main Jupyter Notebook containing the mesh parser, E-FEM / DSDA kinematic enrichment, static condensation, nonlinear incremental-iterative solver, and post-processing routines.
- `beam_only.msh`: Gmsh finite element mesh file defining the benchmark beam geometry.
- `force_disp_lc_0.200.csv` – `force_disp_lc_1.000.csv`: Force–displacement curves across five characteristic element sizes ($l_c = 0.200, 0.300, 0.500, 0.800, 1.000$), demonstrating mesh objectivity of the strong discontinuity formulation.

## Key Numerical Features
- **Strong Discontinuity Kinematics (E-FEM / DSDA):** Enhances standard finite elements with an internal displacement jump across a localized discontinuity band.
- **Element-Level Static Condensation:** Eliminates internal discontinuity degrees of freedom locally before global stiffness assembly.
- **Mesh-Sensitivity Verification:** Evaluates global load–displacement responses across multiple mesh refinements ($l_c \in [0.200, 1.000]$) to verify regularization and energy dissipation consistency.
