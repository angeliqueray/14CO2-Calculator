# ¹⁴CO₂ Assimilation Assay Calculator

---

## Overview

A browser-based calculator supporting the design and analysis of ¹⁴CO₂ assimilation assays in environmental and cultured microbial communities. Developed as Supplementary File S1 for:

> Ray AE, Tribbia DZ, Benaud N, Laird T, Ferrari BC. 2026. *An improved and expanded protocol for ¹⁴CO₂ assimilation assays in environmental and cultured microbial communities.* Applied and Environmental Microbiology e01410-26. https://doi.org/10.1128/aem.01410-26

## Features

**Experiment Designer**
- Calculates gasification bag preparation parameters following the full physical chemistry derivation (vessel ppmv, vessel volume, evolved CO₂ volume, µmol required, stock volume to pipette, zero-air to add, HCl volume)
- Computes total radioactivity (MBq) and checks against your institutional activity limit
- Calculates µCi and theoretical DPM per sample vial
- Flags whether sufficient ¹⁴CO₂ is available for the planned number of vials
- Generates a plain-language protocol summary

**Waste Calculator**
- Estimates the activity and concentration of liquid and solid radioactive waste streams
- Calculates the dilution factor required for liquid waste disposal
- Estimates Drechsel trap capacity using conservative assumptions

**Results Calculator**
- Converts raw LSC DPM readings to CO₂ fixation rates (nmol CO₂ g⁻¹ day⁻¹ for soils; pmol CO₂ mL⁻¹ day⁻¹ for cultures)
- Blank correction, % recovery, and mean ± SD calculated automatically
- Results can be copied to clipboard for import into Excel or R

## Usage

**Use the calculator online:** https://angeliqueray.github.io/14CO2-Calculator/

The tool runs entirely in your browser — no installation, no internet connection required after the page loads, and no data is transmitted or stored.

To use it offline, download the repository (green Code button → Download ZIP) and open index.html in any modern browser (Chrome, Firefox, Safari, Edge).

## Radiation safety

This calculator was developed under approval from the UNSW Radiation Safety Committee. Users must confirm their own institutional activity limits and update the calculator accordingly before use. The default limit (8.8 MBq per experiment) reflects the UNSW approval and must not be assumed to apply elsewhere.

## Contact

Angelique Ray — angelique.e.ray@nasa.gov
