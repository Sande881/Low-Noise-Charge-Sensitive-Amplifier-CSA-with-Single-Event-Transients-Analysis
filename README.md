# Project Title & Details
## 1. Project Overview
### 1.1 Project Name
> Low-Noise-Charge-Sensitive-Amplifier-with-Single-Event-Transients-Analysis

### 1.2 Description
>  A pre-amplifier is a type a circuit that ramps up weak signals into a strong signal that can be further used for different purposes. It is generally used in detectors and sensors, and kept as close to the detector side as possible to reduce Signal-To-Noise ratio, where the noise is caused from a variety of reasons, such as stray electromagnetic fields, interferences and various parasitic capacitance. In certain semiconductor detectors, the detector capacitance may vary as a result proportionally to charge released by the incident radiation. In such a case, a normal voltage or current-sensitive pre-amplifier cannot be used and one should go in for the charge sensitive type pre-amplifier. This project hopes to create a Low-Noise Charge-Sensitive design demonstrating Radiation-Hardness against Single-Event Transients.

### 1.3 Goals & Objectives

-Design a telescopic Charge-Sensitive Amplifier with a Krummenacher feedback network and a band-pass filter.

-Model a silicon detector as a pulsed current source with detector capacitance (C<sub>d</sub>), extract the Equivalent Noise Charge (ENC) vs. peaking time, and inject a current pulse into sensitive nodes to simulate Single-Event Transients (SETs).

-Layout critical input transistors using Enclosed-Layout Transistors (ELTs) and guard rings to demonstrate Radiation-Hardened by Design (RHBD) awareness.

## 2. Requirements

### 2.1 Software & Tools
- Xschem: Schematics & Symbols
- Ngspice: SPICE scripting & simulations
- KLayout/Magic: Layout, DRC, LVS and PEX

## 3. Development Log

### 3.1 Research Links & Resources

|Number| Date       | Link | Notes |
|-------|------------|------|-------|
|1| 31/12/26 |https://www.tifr.res.in/~icfa2023/assets/doc/Charge_Sensitive_Preamplifier.pdf| Reference for CSA design|
|2| 31/12/26 |https://sbmicro.org.br/sforum-eventos/sforum2014/39.pdf | Reference for Telescopic Op-Amp design|
|3| 31/12/26 |https://www.einfochips.com/blog/demystifying-the-gm-id-methodology-in-modern-analog-design/ | Reference for g<sub>m</sub>/I<sub>d</sub>) methodology|
|4| 31/12/26 |https://ngspice.sourceforge.io/docs/ngspice-manual.pdf | Reference for SPICE Scripting |
|5| 31/12/26 | | |


### 3.2 Key Decisions & Changes

- We will be using the pfet3_01v8_lvt.sym instead of a normal pfet_01v8. This PMOS has a lower threshold voltage, so that we may have a greater overdrive voltage and more headroom, given a already short voltage headroom for each of the pairs of transistors in the Telescopic Op-Amp.

### 3.3 Issues & Solutions
- **Issue:** 
  - **Solution:**
- **Issue:** 
  - **Solution:** 

## 4. Development Process
### 4.1 Initial Steps

- We start with our desired specifications of the Operational Amplifier which we will use in our Charge-Sensitive Preamplifier. We have chosen a Telescopic configuration to go with our required specifications, which we may list below:

|Number| Parameter | Value |
|-------|------------|------|
|1 |Gain A<sub>v</sub>(in dB)| 70-80|
|2 |Unity Gain Frequency f<sub>u</sub>| 100 Mhz |
|3 |Load Capacitance C<sub>L</sub> | 10 pF|
|4 | Supply Voltage | 1.8 V|
|5 | Phase Margin | >60°|

- First, we must scale each of the transistors in the opamp configuration. Instead of hand-calculating using Square-law equations, we use the g<sub>m</sub>/I<sub>d</sub>) methodology for a robust method of scaling. We start with two transistors, one PMOS and one NMOS. Both have a reference width of 10 um, length of 1 um and a finger number of 4.

Test setup:

<img width="882" height="702" alt="image" src="https://github.com/user-attachments/assets/e4e367d3-5f50-4a9c-814e-bf841e5f17e4" />


- 





