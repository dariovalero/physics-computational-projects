# Numerical Solution of the 3D Laplace Equation

Course project for Electromagnetism and Optics (UC3M, May 2026).

## What it does
Solves Laplace's equation for the electrostatic potential of a **finite**
parallel-plate capacitor inside a grounded box, using a finite-difference
relaxation (Gauss-Seidel) method in 3D. The result is compared with the ideal
infinite-plate model.

## Setup
- Box: 10 × 15 × 30 cm, grounded walls (V = 0)
- Grid: 0.1 cm spacing, 101 × 151 × 301 points
- Plates: 5 × 10 cm, separated by 1 cm, at V₁ = 10 V and V₂ = −5 V
- Solver: Gauss-Seidel, accelerated with Numba
- Stopping criterion: the iteration stops only when **both** the residual
  (< 1e-2) and the change between successive sweeps (< 1e-3) are below
  tolerance

## Main findings
- Along the line through the plate centre, the potential follows the infinite
  capacitor model between the plates and decays to 0 V outside, instead of
  staying constant, because of fringing and the grounded box.
- Along the y-axis, the finite capacitor differs from the ideal one by more than
  10 % beyond about **[±X.X cm]**, and by about **[XX %]** at the plate edge.
- The electric field is strongest between the plates, and is stronger on the
  side of the 10 V plate than on the side of the −5 V plate.
- The V = 0 contour bends toward the −5 V plate because the potentials are
  asymmetric.

## Figures
![Potential along three lines](FIG_1.png)
![Contour plot and field lines](FIG_6.png)

## How to run
```bash
pip install numpy matplotlib numba jupyter
jupyter notebook Numerical_Solution_of_3D_Laplace_Equation_Code.ipynb
```
The relaxation takes a few minutes. The solution is saved as a `.npy` file
(not included in the repository because of its size).
