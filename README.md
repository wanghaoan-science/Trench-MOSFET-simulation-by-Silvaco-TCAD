# TCAD Process Simulation of Trench Power MOSFETs

This repository contains the simulation code and supporting layout file used for the final-year project:

**Simulating the Fabrication Process of Trench Power MOSFETs**

The project focuses on TCAD-based process simulation of a simplified trench power MOSFET. The simulations are used to reconstruct the fabrication sequence, compare different trench etching and implantation modelling approaches, and analyse how selected process parameters influence the final device structure.

## Project Overview

The main objective of this project is to simulate the structural evolution of a trench power MOSFET fabrication process rather than its electrical characteristics. The simulated process flow includes:

- starting wafer and epitaxial layer definition
- P-body implantation and drive-in
- trench patterning and etching
- gate oxidation
- polysilicon deposition and etchback
- N+ source implantation
- contact opening and metallisation
- 2D and 3D structural reconstruction

The simulations were mainly carried out using Silvaco TCAD tools, including ATHENA, Victory Process, Victory Mesh, and MaskViews.

## File Description

| File name | Description |
|---|---|
| `trench mosfet2d.inp` | Baseline 2D ATHENA process simulation file for the simplified trench power MOSFET. |
| `trench mosfet3d.inp` | Layout-driven 3D Victory Process simulation file for reconstructing the trench MOSFET structure. |
| `trench_mosfet3d.lay` | Mask layout file used for the 3D process simulation, including the main mask layers for body, trench, source, and contact definition. |
| `DRIE.inp` | Simulation file for the DRIE-based trench etching model. |
| `worketch.inp` | Simulation file used for trench etching/profile-related process investigation. |
| `analaticl.inp` | Simulation file using the analytical implantation model. |
| `montekaro.inp` | Simulation file using the Monte Carlo implantation model. |

## Main Simulation Studies

This repository supports the following studies presented in the final report:

1. **Baseline 2D process simulation**  
   A complete 2D process flow is constructed to verify the formation of the simplified trench MOSFET structure.

2. **Layout-driven 3D reconstruction**  
   A 3D structure is reconstructed using the layout file and Victory Process flow.

3. **Comparison of trench etching schemes**  
   Ideal geometric trench etching and DRIE-based trench etching are compared to examine their effects on trench profile, oxidation, and polysilicon refill.

4. **Comparison of implantation models**  
   Analytical and Monte Carlo implantation models are compared to evaluate their influence on source junction depth, lateral dopant spread, source-body overlap, and trench-to-junction spacing.

5. **Process-parameter analysis**  
   Key process parameters such as trench depth, oxidation condition, and implantation tilt angle are investigated from a structural point of view.

## Software Requirements

The files in this repository are intended to be used with Silvaco TCAD software, mainly including:

- Silvaco ATHENA
- Silvaco Victory Process
- Silvaco Victory Mesh
- Silvaco TonyPlot
- Silvaco MaskViews

The `.inp` files are simulation input decks, and the `.lay` file is the layout file used for mask-defined 3D process simulation.

## Notes

The purpose of this repository is to provide the simulation code and supporting files for reference and reproducibility. Some simulation outputs, intermediate structure files, and visualisation results may not be included because they can be regenerated from the provided input files.

## Associated Report

This code repository is associated with the final-year project report:

**Simulating the Fabrication Process of Trench Power MOSFETs**

Author: Wang Haoan  
Project type: Final Year Project  
Academic year: 2025–2026