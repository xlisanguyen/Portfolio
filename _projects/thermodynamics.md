---
layout: project
title: Automobile Air-Conditioning System
featured: true
permalink: /projects/thermodynamics/
---
## ★ System Description and Assumptions
The system follows a conventional vapor-compression refrigeration cycle composed of four main components: a compressor, a condenser, an expansion valve, and an evaporator.

<u>The refrigerant follows the sequence:</u>

<p style="margin-bottom: 4px;"><strong>1 → 2 → 3 → 4 → 1</strong></p>

<ul style="margin-left: 30px; margin-top: 0;">
  <li>1 → 2: Compression (ηc = 0.75)</li>
  <li>2 → 3: Condensation and heat rejection (T₃ = 50°C)</li>
  <li>3 → 4: Isenthalpic expansion (h₄ = h₃)</li>
  <li>4 → 1: Evaporation and heat absorption (Tₑ = 5°C)</li>
</ul>

<div style="margin-top: 32px;"></div>

##

<u>We assume the following apply to both the R-134a and R-1234yf refrigeration systems:</u>

<ul style="margin-left: 30px; margin-top: 8px;">
  <li>Steady-state operation.</li>
  <li>Negligible pressure losses in the evaporator, condenser, and connecting lines.</li>
  <li>Saturated vapor enters the compressor (zero superheat).</li>
  <li>Saturated liquid leaves the condenser (zero subcooling).</li>
  <li>Isenthalpic expansion (h₄ = h₃).</li>
  <li>Compressor isentropic efficiency of 75%.</li>
  <li>Negligible changes in kinetic and potential energy.</li>
</ul>
</li></li>
</strong>

## ★ Fixed Design Requirements
The following design requirements remain constant for both 
the original R-134a system and the redesigned R-1234yf system.

| Parameter | Specified Value |
|---|:---:|
| Evaporator cooling capacity (Q̇ₑ) | 6.50 kW |
| Evaporator saturation temperature (Tₑ) | 5°C |
| Condenser saturation temperature (T꜀) | 50°C |
| Compressor inlet superheat | 0 K |
| Condenser outlet subcooling | 0 K |
| Compressor isentropic efficiency (η꜀) | 0.75 |
| Expansion valve process | Isenthalpic |

*Both saturation temperatures are held constant to isolate*

## Part A: Determining the R-1234yf operating pressures
Using supplied R-1234yf saturated-temperature property 
table [1]:

| Temperature (°C) | Saturation Pressure (bar abs) |
|---:|---:|
| 5 | 3.73075 |
| 50 | 13.023 |

### A.1 Evaporator Pressure
P₁ = P₄ = 3.73075 bar (absolute)

### A.2 Condenser Pressure
P₂ = P₃ = 13.023 bar (absolute)

### A.3 Compressor Pressure Ratio
<!--insert handwritten calculations later here--> 


## References

[1] MAE 2210. *R-1234yf Property Tables — Textbook Format.*
Course-supplied spreadsheet, Temperature Table, rows 13 
and 22. Saturation properties based on the 2025 ASHRAE 
Handbook—Fundamentals (SI Edition).


the thermodynamic effects of changing the refrigerant while 
maintaining the same cooling capacity.*

## Part A: Determining the R-1234yf operating pressures
