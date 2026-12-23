
# Exploring 21-cm Cosmology with 21cmFAST

## Project Overview

This is a self-initiated computational astrophysics project
aimed at understanding the evolution of the 21-cm signal
during Cosmic Dawn and the Epoch of Reionization (EoR).

## Objectives

- Understand the physical origin of the 21-cm signal.
- Study the relationship between redshift and observed frequency.
- Investigate the evolution of spin temperature.
- Simulate the 21-cm brightness temperature using 21cmFAST.
- Study the evolution of the neutral hydrogen fraction.
- Reproduce and interpret established results from the literature.

## Tools and Libraries

- Python
- NumPy
- Matplotlib
- Jupyter Notebook
- 21cmFAST

## Project Structure

- notebooks/ — Computational analysis
- figures/ — Generated plots
- scripts/ — Python scripts
- data/ — Simulation data
- notes/ — Theoretical notes
- references/ — Literature and references


## Progress

- [x] Installation of 21cmFAST
- [x] Redshift-frequency relationship
- [x] Observed wavelength evolution
- [x] Numerical consistency check
- [x] Visualization of frequency and wavelength
- [x] CMB temperature evolution
- [x] Gas kinetic temperature evolution
- [x] Thermal decoupling
- [x] Spin temperature modelling
- [x] Collisional and Lyman-alpha coupling
- [x] Absorption and emission regimes
- [ ] Differential brightness temperature
- [ ] Initial 21cmFAST simulation
- [ ] Global 21-cm signal
- [ ] Reionization history


## Results

### 1. Redshift Dependence of the 21-cm Line

![Redshift dependence of the 21-cm line](figures/redshift_frequency_wavelength.png)

The observed frequency decreases inversely with
(1+z), while the observed wavelength increases
linearly with redshift.

These relationships are analytically derived from
cosmological redshift.

[View computational notebook](notebooks/01_redshift_frequency.ipynb)


### 2. Thermal History of Neutral Hydrogen

![Thermal History](figures/thermal_history.png)

An analytical investigation of the thermal evolution
of the CMB and neutral hydrogen, including the effect
of varying the thermal decoupling redshift.

Following thermal decoupling, the gas cools more
rapidly than the CMB due to adiabatic expansion.

### 3. Spin Temperature and 21-cm Contrast

![Spin Temperature](figures/spin_temperature.png)

The influence of Lyman-alpha coupling on spin
temperature and the 21-cm contrast factor is
investigated at a fixed redshift of z = 20.

The calculations demonstrate the transition between
weak and strong coupling for different gas temperatures.

[View computational notebook](notebooks/02_spin_temperature.ipynb)


## Author

**Richungdi Thonger** <br>
M.Sc. Astronomy <br>
Indian Institute of Technology Indore


## Project Status

Ongoing
