# Lattice Thermal Transport in AB₂X₄ Spinels

This repository contains the core calculation files for the study **Site-dependent responses of lattice thermal transport to compositional variations in AB₂X₄ spinels**.

First-principles calculations were performed using the Vienna Ab initio Simulation Package (VASP). Lattice thermal conductivity was calculated by iteratively solving the phonon Boltzmann transport equation using ShengBTE.

## Materials

The seven compounds form three compositional pathways, with ZnAl₂S₄ as the common reference. Along each pathway, the compounds are listed in order of increasing atomic mass at the substituted site.

| Pathway | Compounds |
| --- | --- |
| A site | MgAl₂S₄ → ZnAl₂S₄ → CdAl₂S₄ |
| B site | ZnAl₂S₄ → ZnGa₂S₄ → ZnIn₂S₄ |
| X site | ZnAl₂O₄ → ZnAl₂S₄ → ZnAl₂Se₄ |

## Repository structure

Each ZIP archive contains the calculation files for one compound. The files for ZnAl₂S₄ are shared across all three pathways and are provided only once.

```text
AB2X4_Thermal_Transport/
├── MgAl2S4.zip
├── ZnAl2S4.zip
├── CdAl2S4.zip
├── ZnGa2S4.zip
├── ZnIn2S4.zip
├── ZnAl2O4.zip
├── ZnAl2Se4.zip
└── README.md
```

## Contents of each archive

Each archive contains three directories.

- **`Optimization/`** contains the VASP input files (`INCAR`, `KPOINTS`, and `POSCAR`) and the optimized primitive-cell structure (`CONTCAR`).
- **`IFC_Calculations/`** contains the `INCAR` and `KPOINTS` files used for the displaced-supercell calculations to obtain the second- and third-order interatomic force constants (IFCs).
- **`ShengBTE/`** contains the input file `CONTROL`, the second- and third-order IFCs (`FORCE_CONSTANTS_2ND` and `FORCE_CONSTANTS_3RD`), and the ShengBTE output files. The `T300K/` subdirectory contains the temperature-dependent results at 300 K.

## Calculation settings

For all seven compounds, the third-order IFCs include interactions up to the eighth nearest neighbor. The ShengBTE calculations used a 17 × 17 × 17 q-point mesh. Only the temperature-dependent results at 300 K are included in this repository.
