# Cubic Equations of State (EOS) Calculator

A Python-based interactive tool for thermodynamic modeling of pure substances. This project calculates **Compressibility Factors (Z)** and **Molar Volumes (V)** using standard industrial cubic equations of state.

## Features
* **Interactive GUI:** User-friendly interface with dropdowns and input fields (built with `ipywidgets`).
* **Multi-Model Support:** Includes three major EOS models:
  1.  **Peng-Robinson (PR):** Best for hydrocarbons and general VLE.
  2.  **Soave-Redlich-Kwong (SRK):** Standard for gas processing.
  3.  **Van der Waals (VDW):** Educational/Classical model.
* **Phase Detection:** Automatically detects if the system is in:
  * Two-Phase Equilibrium (Liquid + Vapor)
  * Single Phase (Supercritical / Compressed Liquid / Superheated Vapor)

## Requirements
To run the interactive widgets, you need the following libraries:
```bash
pip install -r requirements.txt
