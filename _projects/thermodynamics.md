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

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------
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

*Both saturation temperatures are held constant to isolate the thermodynamic effects of changing the refrigerant while maintaining the same cooling capacity.*

## Part A: Determining the R-1234yf operating pressures
Using supplied R-1234yf saturated-temperature property 
table [1]:

| Temperature | Value (°C) | Saturation Pressure (bar abs) |
|:---:|---:|---:|
| T₁ = T₄ | 5 | 3.73075 |
| T₃ | 50 | 13.023 |

*No additional interpolation is necessary because both temperatures are explicitly listed in the supplied property table.*

### A.1 Evaporator Pressure

Given the evaporator saturation temperature and negligible pressure losses:

$$
T_e = T_1 = T_4 = 5^\circ\mathrm{C}
$$

The governing saturation-pressure relation is:

$$
P_1 = P_4 = P_{\mathrm{sat,R1234yf}}(T_e)
$$

Substituting the specified temperature and reading the supplied temperature table [1], row 13:

$$
P_1 = P_4 = P_{\mathrm{sat,R1234yf}}(5^\circ\mathrm{C})
$$

$$
\boxed{P_1 = P_4 = 3.73075\ \mathrm{bar\ (abs)}}
$$

### A.2 Condenser Pressure

Given the condenser saturation temperature and negligible pressure losses:

$$
T_c = T_3 = 50^\circ\mathrm{C}
$$

The governing saturation-pressure relation is:

$$
P_{2s} = P_2 = P_3 = P_{\mathrm{sat,R1234yf}}(T_c)
$$

Substituting the specified temperature and reading the supplied temperature table [1], row 22:

$$
P_{2s} = P_2 = P_3 = P_{\mathrm{sat,R1234yf}}(50^\circ\mathrm{C})
$$

$$
\boxed{P_{2s} = P_2 = P_3 = 13.023\ \mathrm{bar\ (abs)}}
$$

### A.3 Compressor Pressure Ratio

The compressor pressure ratio is defined using absolute discharge and suction pressures:

$$
r_p = \frac{P_{\mathrm{discharge}}}{P_{\mathrm{suction}}}
$$

For this cycle:

$$
r_p = \frac{P_2}{P_1}
= \frac{P_{\mathrm{sat}}(T_c)}{P_{\mathrm{sat}}(T_e)}
$$

For R-1234yf:

$$
r_{p,\mathrm{1234yf}} = \frac{13.023\ \mathrm{bar\ (abs)}}{3.73075\ \mathrm{bar\ (abs)}}
$$

$$
r_{p,\mathrm{1234yf}} = 3.490719\ldots
$$

$$
\boxed{r_{p,\mathrm{1234yf}} \approx 3.49}
$$

For comparison, the supplied R-134a baseline gives:

$$
P_{1,\mathrm{134a}} = 3.626\ \mathrm{bar\ (abs)}
$$

$$
P_{2,\mathrm{134a}} = 13.189\ \mathrm{bar\ (abs)}
$$

$$
r_{p,\mathrm{134a}} = \frac{P_{2,\mathrm{134a}}}{P_{1,\mathrm{134a}}}
$$

$$
r_{p,\mathrm{134a}} = \frac{13.189\ \mathrm{bar\ (abs)}}{3.626\ \mathrm{bar\ (abs)}} \approx 3.64
$$

The pressure ratios are dimensionless because the pressure units cancel.

The absolute change in pressure ratio, using the reported baseline ratio of 3.64, is:

$$
\Delta r_p = r_{p,\mathrm{1234yf}}-r_{p,\mathrm{134a}}
$$

$$
\Delta r_p = 3.490719\ldots-3.64 = -0.149281\ldots
$$

The percentage change relative to the reported R-134a baseline is:

$$
\%\Delta r_p = \frac{\Delta r_p}{r_{p,\mathrm{134a}}}\times 100\%
$$

$$
\%\Delta r_p = \frac{r_{p,\mathrm{1234yf}}-r_{p,\mathrm{134a}}}{r_{p,\mathrm{134a}}}\times 100\%
$$

$$
\%\Delta r_p = \frac{3.490719\ldots-3.64}{3.64}\times 100\%
$$

$$
\%\Delta r_p = -4.101125\ldots\%
$$

$$
\boxed{\%\Delta r_p = -4.10\%}
$$

| Refrigerant | Compressor Pressure Ratio |
|---|---:|
| R-134a | 3.64 |
| R-1234yf | 3.49 |
| Percentage Change | −4.10% |

The conversion to R-1234yf results in a 4.10% reduction in the compressor pressure ratio relative to the supplied R-134a baseline.

## References

[1] MAE 2210. *R-1234yf Property Tables — Textbook Format.*
Course-supplied spreadsheet, Temperature Table, rows 13 
and 22. Saturation properties based on the 2025 ASHRAE 
Handbook—Fundamentals (SI Edition).
