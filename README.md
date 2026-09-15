# tutorials

Jupyter tutorials for orbital-free DFT calculations with
[DFTpy](https://gitlab.com/pavanello-research-group/dftpy), from a single density
optimization through to time-dependent response.

## Notebooks

| Notebook | What it covers |
|---|---|
| [`density_optimization.ipynb`](density_optimization.ipynb) | Basic density optimization in a periodic cubic cell with a single atom. Sets up the grid, initial density and the kinetic, Hartree and XC contributions to the total energy. Start here. |
| [`structure_optimization_md.ipynb`](structure_optimization_md.ipynb) | Geometry optimization of a cluster, using DFTpy as the electronic-structure engine behind an ASE `Atoms` object via `DFTpyCalculator`. |
| [`Linerar_response.ipynb`](Linerar_response.ipynb) | Ground-state calculation followed by real-time propagation, to obtain the linear response of the system. |
| [`NLCC_AE.ipynb`](NLCC_AE.ipynb) | Building a nonlinear core correction from all-electron data produced with PStudio, including analysis in reciprocal space. |

## Requirements

```bash
pip install dftpy ase numpy matplotlib
```

Some notebooks additionally need a Quantum ESPRESSO build reachable through
[QEpy](https://gitlab.com/shaoxc/qepy), and `NLCC_AE.ipynb` expects all-electron
output from [PStudio](https://github.com/dceresoli/PStudio).

## Before you run

Two notebooks depend on inputs that are **not included in this repository**:

- `structure_optimization_md.ipynb` reads a cluster geometry from `atoms.vasp`.
- `NLCC_AE.ipynb` reads a pseudopotential written by `NLCC_AE_strength.ipynb`, which
  lives in [ValeriaRV99/NLCC](https://github.com/ValeriaRV99/NLCC).

Supply those files, or edit the paths at the top of each notebook, before running.

## Related

- Local pseudopotentials: [Li](https://github.com/ValeriaRV99/Li) · [NLCC](https://github.com/ValeriaRV99/NLCC)
- Kinetic energy functionals: [wt](https://github.com/ValeriaRV99/wt) · [aiWT](https://github.com/ValeriaRV99/aiWT)
