---
layout: project
title: Automobile Air-Conditioning System
featured: true
permalink: /projects/thermodynamics/
---
## ★ System Description and Assumptions
The system follows a conventional vapor-compression refrigeration cycle composed of four main components: a compressor, a condenser, an expansion valve, and an evaporator.

<u>The refrigerant follows the sequence:</u>

**1 → 2 → 3 → 4 → 1**

- 1 → 2: Compression (ηc = 0.75)
- 2 → 3: Condensation and heat rejection (T₃ = 50°C)
- 3 → 4: Isenthalpic expansion (h₄ = h₃)
- 4 → 1: Evaporation and heat absorption (Tₑ = 5°C)

### Assumptions

<u>We assume the following apply to both the R-134a and R-1234yf refrigeration systems:</u>

- Steady-state operation.
- Negligible pressure losses in the evaporator, condenser, and connecting lines.
- Saturated vapor enters the compressor (zero superheat).
- Saturated liquid leaves the condenser (zero subcooling).
- Isenthalpic expansion (h₄ = h₃).
- Compressor isentropic efficiency of 75%.
- Negligible changes in kinetic and potential energy.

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
Using R-1234yf saturated-temperature property
table [1]:

| Temperature | Value (°C) | Saturation Pressure (bar abs) |
|:---:|---:|---:|
| T₁ = T₄ | 5 | 3.73075 |
| T₃ | 50 | 13.023 |

### A.1 Evaporator Pressure

<u>Given:</u>

$$
T_e = T_1 = T_4 = 5^\circ\mathrm{C}
$$

$$
P_1 = P_4 = P_{\mathrm{sat,R1234yf}}(T_e)
$$

<u>From the temperature table [1], row 13:</u>

$$
P_1 = P_4 = P_{\mathrm{sat,R1234yf}}(5^\circ\mathrm{C})
$$

<div class="answer-highlight" markdown="0">
$$
P_1 = P_4 = 3.73075\ \mathrm{bar\ (abs)}
$$
</div>

### A.2 Condenser Pressure

<u>Given:</u>

$$
T_c = T_3 = 50^\circ\mathrm{C}
$$

$$
P_{2s} = P_2 = P_3 = P_{\mathrm{sat,R1234yf}}(T_c)
$$

<u>From the temperature table [1], row 22:</u>

$$
P_{2s} = P_2 = P_3 = P_{\mathrm{sat,R1234yf}}(50^\circ\mathrm{C})
$$

<div class="answer-highlight" markdown="0">
$$
P_{2s} = P_2 = P_3 = 13.023\ \mathrm{bar\ (abs)}
$$
</div>

### A.3 Compressor Pressure Ratio

<u>Given:</u> Absolute pressures

$$
r_p = \frac{P_{\mathrm{discharge}}}{P_{\mathrm{suction}}}
$$

$$
r_p = \frac{P_2}{P_1}
= \frac{P_{\mathrm{sat}}(T_c)}{P_{\mathrm{sat}}(T_e)}
$$

<u>R-1234yf:</u>

$$
r_{p,\mathrm{1234yf}} = \frac{13.023\ \mathrm{bar\ (abs)}}{3.73075\ \mathrm{bar\ (abs)}}
$$

$$
r_{p,\mathrm{1234yf}} = 3.490719\ldots
$$

<div class="answer-highlight" markdown="0">
$$
r_{p,\mathrm{1234yf}} \approx 3.49
$$
</div>

<u>R-134a (baseline):</u>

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

*note: units cancel out*

<u>Absolute change:</u>

$$
\Delta r_p = r_{p,\mathrm{1234yf}}-r_{p,\mathrm{134a}}
$$

$$
\Delta r_p = 3.490719\ldots-3.64 = -0.149281\ldots
$$

<u>Percentage change:</u>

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

<div class="answer-highlight" markdown="0">
$$
\%\Delta r_p = -4.10\%
$$
</div>

| Refrigerant / Comparison | Compressor Pressure Ratio |
| --- | ---: |
| R-134a | 3.64 |
| R-1234yf | 3.49 |
| Percentage Change | −4.10% |

The pressure ratio decreases by 4.10%.

<!--section 2--> 
## Part B: The four thermodynamic states

### B.1 State 1 — Compressor Inlet

<u>Given:</u>

$$
T_1 = 5^\circ\mathrm{C}
$$

$$
P_1 = 3.73075\ \mathrm{bar\ (abs)}
$$

Saturated vapor.

<u>From the saturated-temperature table [1]:</>

$$
h_1 = h_g(T_1)
$$

<div class="answer-highlight" markdown=0">
$$
h_1 = 366.52\ \mathrm{kJ/kg}
$$
</div>div>

$$
s_1 = s_g(T_1)
$$

<div class="answer-highlight" markdown="0">
$$
s_1 = 1.5987\ \mathrm{kJ/(kg\cdot K)}
$$
</div>div>

$$
v_1 = v_g(T_1)
$$

<div class="answer-highlight" markdown="0">
$$
v_1 = 0.048235\ \mathrm{m^3/kg}
$$
</div>div>


### B.2 State 3: Determining h₃

<u>Given:</u>

$$
T_3 = 50^\circ\mathrm{C}
$$

$$
P_3 = 13.023\ \mathrm{bar\ (abs)}
$$

Saturated liquid.

<u>From the saturated-temperature table [1]:</u>

$$
h_3 = h_f(T_3)
$$

<div class="answer-highlight" markdown="0">
$$
h_3 = 269.85\ \mathrm{kJ/kg}
$$
</div>div>


### B.3 State 4: Determining h₄ and x₄

<u>Given:</u>

$$
P_4 = P_1 = 3.73075\ \mathrm{bar\ (abs)}
$$

Isenthalpic expansion





## References
[1] MAE 2210. *R-1234yf Property Tables — Textbook Format.*

[2] help with LaTeX formatting: https://latexeditor.lagrida.com/

