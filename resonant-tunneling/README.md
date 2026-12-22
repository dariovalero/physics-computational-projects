# Resonant Tunneling Numerical Laboratory

Course project for the Advanced Quantum Physics Laboratory (UC3M, December 2026).

## What it does
Computes the transmission coefficient T(E) of an electron crossing a
double-barrier structure (five regions: lead / barrier / well / barrier / lead),
using the exact analytical expression obtained by matching the wave function
and its derivative at each interface. Complex square roots handle both E < V
(evanescent) and E > V (propagating) automatically.

## Cases studied
| Case | Structure | Resonance E_r | T at resonance |
|---|---|---|---|
| Symmetric barriers | 1 eV barriers, 0.4 nm / 0.6 nm / 0.4 nm, m* = m_e | 0.357 eV | 1.00 |
| Unequal barriers | 0.5 eV (4 nm) and 1.13 eV (3 nm), 3.6 nm well, m* = 0.067 m_e | ~0.19 eV | ~0.33 |
| Applied bias | Same structure under a uniform field; sloped barriers replaced by their mean height | ~0.28 eV | ~0.84 |

## Main findings
- In a symmetric structure, the reflected waves cancel exactly at resonance, so
  T = 1 even though E is well below the barrier height.
- Breaking the symmetry (different heights or widths) makes the two interfering
  amplitudes unequal, so cancellation is incomplete and T < 1.
- The bias lowers the well and brings the two effective barriers closer in
  height, which raises the peak transmission.
- Thicker barriers and heavier particles give narrower peaks; thin barriers and
  light particles broaden the resonance until it is hard to distinguish.

## Figures
![Symmetric double barrier](res_simetrica.png)
![Unequal barriers](res_desigual.png)
![Applied bias](res_bias.png)

## How to run
```bash
pip install numpy matplotlib jupyter
jupyter notebook RESONANT_TUNNELING_LAB_CODE.ipynb
```

## Notes and limitations
- The biased case uses the mean height of each sloped barrier (a
  piecewise-constant approximation), not a full solution with a linear potential.
- The full report is included as a PDF in this folder.
