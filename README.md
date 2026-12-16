# R-L-C Circuit Analyzer

A Python tool for analyzing complex parallel-series R-L-C AC circuits, computing branch impedances, resonance parameters, and overall equivalent admittance/impedance.

## Features
- **Interactive Circuit Input:** Supports adding multiple parallel branches, each containing series-connected resistor ($R$), inductor ($L$), and capacitor ($C$) components.
- **Complex Impedance Calculation:** Computes inductive ($X_L = \omega L$) and capacitive ($X_C = \frac{1}{\omega C}$) reactances and represents each branch impedance in complex form ($Z = R + j(X_L - X_C)$).
- **Frequency & Resonance Analysis:** Determines each branch's resonant frequency ($f_0$), quality factor ($Q$), and operating behavior (inductive, capacitive, or resistive).
- **Parallel Equivalent Calculation:** Sums branch admittances ($Y = \frac{1}{Z}$) to output either total admittance ($Y$) or total equivalent impedance ($Z$), magnitude ($|Z|$), and phase angle ($\varphi$).

## Technologies Used
- **Python 3** (`math` standard library, complex number arithmetic)
- **Jupyter Notebook** (`.ipynb`)

## How to Run
1. Clone or download this repository.
2. Open `rlc_circuit_analyzer.ipynb` in Jupyter Notebook, JupyterLab, or VS Code (with the Jupyter extension).
3. Run the cells sequentially and enter the circuit frequency (Hz) followed by the $R$, $L$, and $C$ values for each branch.
