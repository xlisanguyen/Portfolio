---
layout: project
title: Automobile Air-Conditioning System
featured: true
image: /assets/images/Screenshot 2026-12-07 203653.png
imagealt: Automobile air-conditioning system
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

- T₁ = T₄ = 5°C: Pₛₐₜ = 3.73075 bar (abs)
- T₃ = 50°C: Pₛₐₜ = 13.023 bar (abs)

### A.1 Evaporator Pressure

<u>Given:</u>

$$
T_e = T_1 = T_4 = 5^\circ\mathrm{C}
$$

$$
P_1 = P_4 = P_{\mathrm{sat,R1234yf}}(T_e)
$$

<u>From temperature table [1]:</u>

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

<u>From temperature table [1]:</u>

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

<u>R-134a (given baseline):</u>

$$
r_{p,\mathrm{134a}} = 3.64
$$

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

### Part A: Answer Summary

- **A.1 (States 1 and 4):** P₁ = P₄ = 3.73075 bar (abs)
- **A.2 (States 2, 2s and 3):** P₂ = P₃ = P₂ₛ = 13.023 bar (abs)
- **A.3:** Pressure ratio = 3.49 (R-134a baseline = 3.64), decrease of 4.10%

<!--section 2--> 
## Part B: The four thermodynamic states

### B.1 State 1 — Compressor Inlet

<u>Given:</u> Saturated vapor at 5°C.

$$
T_1 = 5^\circ\mathrm{C}
$$

$$
P_1 = 3.73075\ \mathrm{bar\ (abs)}
$$

<u>From saturated-temperature table [1]:</u>

$$
h_1 = h_g(T_1)
$$

<div class="answer-highlight" markdown="0">
$$
h_1 = 366.52\ \mathrm{kJ/kg}
$$
</div>

$$
s_1 = s_g(T_1)
$$

<div class="answer-highlight" markdown="0">
$$
s_1 = 1.5987\ \mathrm{kJ/(kg\cdot K)}
$$
</div>

$$
v_1 = v_g(T_1)
$$

<div class="answer-highlight" markdown="0">
$$
v_1 = 0.048235\ \mathrm{m^3/kg}
$$
</div>

### B.2 State 3: Determining h₃

<u>Given:</u> Saturated liquid at 50°C.

$$
T_3 = 50^\circ\mathrm{C}
$$

$$
P_3 = 13.023\ \mathrm{bar\ (abs)}
$$

<u>From saturated-temperature table [1]:</u>

$$
h_3 = h_f(T_3)
$$

<div class="answer-highlight" markdown="0">
$$
h_3 = 269.85\ \mathrm{kJ/kg}
$$
</div>

### B.3 State 4: Determining h₄ and x₄

<u>Given:</u>

$$
P_4 = P_1 = 3.73075\ \mathrm{bar\ (abs)}
$$

Isenthalpic expansion:

$$
h_4 = h_3
$$

<div class="answer-highlight" markdown="0">
$$
h_4 = 269.85\ \mathrm{kJ/kg}
$$
</div>

<u>From saturated-temperature table [1]:</u>

$$
h_f = 206.51\ \mathrm{kJ/kg}
$$

$$
h_g = 366.52\ \mathrm{kJ/kg}
$$

<u>Phase:</u>

$$
h_f < h_4 < h_g
$$

$$
206.51 < 269.85 < 366.52
$$

State 4: saturated liquid-vapor mixture.

$$
T_4 = T_{\mathrm{sat}}(P_4)
$$

$$
T_4 = 5^\circ\mathrm{C}
$$

<u>Quality:</u>

$$
h_4 = h_f+x_4(h_g-h_f)
$$

$$
h_4-h_f = x_4(h_g-h_f)
$$

$$
x_4 = \frac{h_4-h_f}{h_g-h_f}
$$

$$
x_4 =
\frac{(269.85-206.51)\ \mathrm{kJ/kg}}
{(366.52-206.51)\ \mathrm{kJ/kg}}
$$

$$
x_4 = \frac{63.34}{160.01}
$$

$$
x_4 = 0.395850
$$

<div class="answer-highlight" markdown="0">
$$
x_4 \approx 0.3959
$$
</div>

*note: units cancel out*

### B.4 State 2s: Determining h₂ₛ

<u>Given:</u>

$$
P_{2s} = P_2 = 13.023\ \mathrm{bar\ (abs)}
$$

$$
s_{2s} = s_1
$$

$$
s_{2s} = 1.5987\ \mathrm{kJ/(kg\cdot K)}
$$

<u>From saturated-temperature table [1] at 50°C:</u>

- s<sub>f</sub> = 1.2312 kJ/(kg·K), s<sub>g</sub> = 1.6092 kJ/(kg·K)
- h<sub>f</sub> = 269.85 kJ/kg, h<sub>g</sub> = 391.98 kJ/kg

<u>Phase:</u>

$$
s_f < s_{2s} < s_g
$$

$$
1.2312 < 1.5987 < 1.6092
$$

State 2s: saturated liquid-vapor mixture (inside saturation dome).

$$
T_{2s} = T_{\mathrm{sat}}(P_{2s})
$$

$$
T_{2s} = 50^\circ\mathrm{C}
$$

<u>Quality:</u>

$$
s_{2s} = s_f+x_{2s}(s_g-s_f)
$$

$$
s_{2s}-s_f = x_{2s}(s_g-s_f)
$$

$$
x_{2s} = \frac{s_{2s}-s_f}{s_g-s_f}
$$

$$
x_{2s} =
\frac{(1.5987-1.2312)\ \mathrm{kJ/(kg\cdot K)}}
{(1.6092-1.2312)\ \mathrm{kJ/(kg\cdot K)}}
$$

$$
x_{2s} = \frac{0.3675}{0.3780}
$$

$$
x_{2s} = 0.972222...
$$

<u>Enthalpy:</u>

$$
h_{2s} = h_f+x_{2s}(h_g-h_f)
$$

$$
h_{2s} = h_f+x_{2s}h_{fg}
$$

$$
h_{2s} =
\left[269.85+
\frac{0.3675}{0.3780}(391.98-269.85)\right]
\mathrm{kJ/kg}
$$

$$
h_{2s} = (269.85+118.7375)\ \mathrm{kJ/kg}
$$

<div class="answer-highlight" markdown="0">
$$
h_{2s} = 388.5875\ \mathrm{kJ/kg}
$$
</div>

### B.5 State 2: Determining h₂

<u>Given:</u>

$$
\eta_c = 0.75
$$

$$
h_1 = 366.52\ \mathrm{kJ/kg}
$$

$$
h_{2s} = 388.5875\ \mathrm{kJ/kg}
$$

<u>Enthalpy:</u>

$$
\eta_c = \frac{h_{2s}-h_1}{h_2-h_1}
$$

$$
\eta_c(h_2-h_1) = h_{2s}-h_1
$$

$$
h_2-h_1 = \frac{h_{2s}-h_1}{\eta_c}
$$

$$
h_2 = h_1+\frac{h_{2s}-h_1}{\eta_c}
$$

$$
h_2 =
\left[366.52+
\frac{388.5875-366.52}{0.75}\right]
\mathrm{kJ/kg}
$$

$$
h_2 =
\left[366.52+\frac{22.0675}{0.75}\right]
\mathrm{kJ/kg}
$$

$$
h_2 = (366.52+29.423333)\ \mathrm{kJ/kg}
$$

<div class="answer-highlight" markdown="0">
$$
h_2 \approx 395.9433\ \mathrm{kJ/kg}
$$
</div>

<u>Phase:</u>

$$
h_2 > h_g
$$

$$
395.9433 > 391.98
$$

State 2: superheated vapor.

<u>Temperature:</u>

$$
P_2 = 13.023\ \mathrm{bar\ (abs)}
$$

<u>From superheated-vapor table [1]:</u>

- P = 13 bar (abs), T = 55°C: h = 398.3 kJ/kg
- P = 14 bar (abs), T = 55°C: h = 395.8 kJ/kg

<u>Interpolation at 55°C:</u>

$$
\frac{h-h_a}{h_b-h_a}
=
\frac{P-P_a}{P_b-P_a}
$$

$$
h-h_a =
\frac{P-P_a}{P_b-P_a}(h_b-h_a)
$$

$$
h = h_a+\frac{P-P_a}{P_b-P_a}(h_b-h_a)
$$

$$
h = 398.3\ \mathrm{kJ/kg}+
\frac{(13.023-13)\ \mathrm{bar}}
{(14-13)\ \mathrm{bar}}
(395.8-398.3)\ \mathrm{kJ/kg}
$$

$$
h = [398.3+(0.023)(-2.5)]\ \mathrm{kJ/kg}
$$

$$
h = (398.3-0.0575)\ \mathrm{kJ/kg}
$$

$$
h = 398.2425\ \mathrm{kJ/kg}
$$

At P = 13.023 bar:

- T = 50°C: h = 391.98 kJ/kg
- T₂: h = 395.9433 kJ/kg
- T = 55°C: h = 398.2425 kJ/kg

*note: saturated vapor at 50°C is used as the lower interpolation point.*

<u>Interpolation for T₂:</u>

$$
\frac{T_2-T_a}{T_b-T_a}
=
\frac{h_2-h_a}{h_b-h_a}
$$

$$
T_2-T_a =
\frac{h_2-h_a}{h_b-h_a}(T_b-T_a)
$$

$$
T_2 = T_a+
\frac{h_2-h_a}{h_b-h_a}(T_b-T_a)
$$

$$
T_2 = 50^\circ\mathrm{C}+
\frac{(395.9433-391.98)\ \mathrm{kJ/kg}}
{(398.2425-391.98)\ \mathrm{kJ/kg}}
(55-50)^\circ\mathrm{C}
$$

$$
T_2 = 50+\frac{3.9633}{6.2625}(5)
$$

$$
T_2 = 50+3.1643
$$

<div class="answer-highlight" markdown="0">
$$
T_2 \approx 53.16^\circ\mathrm{C}
$$
</div>

### Part B: Answer Summary

- **B.1 (State 1 — saturated vapor):** h₁ = 366.52 kJ/kg, s₁ = 1.5987 kJ/(kg·K), v₁ = 0.048235 m³/kg
- **B.2 (State 3 — saturated liquid):** h₃ = 269.85 kJ/kg
- **B.3 (State 4 — saturated liquid-vapor mixture):** h₄ = 269.85 kJ/kg, x₄ = 0.3959
- **B.4 (State 2s — saturated liquid-vapor mixture):** h₂ₛ = 388.5875 kJ/kg, T₂ₛ = 50°C
- **B.5 (State 2 — superheated vapor):** h₂ = 395.9433 kJ/kg, T₂ = 53.16°C

### R-1234yf State Table

| State | Phase | P (bar abs) | T (°C) | h (kJ/kg) | s (kJ/kg·K) | v (m³/kg) | x |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | Saturated vapor | 3.73075 | 5 | 366.52 | 1.5987 | 0.048235 | 1 |
| 2s | Liquid-vapor mixture | 13.023 | 50 | 388.5875 | 1.5987 | — | 0.9722 |
| 2 | Superheated vapor | 13.023 | 53.16 | 395.9433 | — | — | — |
| 3 | Saturated liquid | 13.023 | 50 | 269.85 | — | — | 0 |
| 4 | Liquid-vapor mixture | 3.73075 | 5 | 269.85 | — | — | 0.3959 |

<!-----section 3--------------------------------------------------------------------->
## Part C: R-1234yf System Performance

### C.1 Refrigeration Effect

$$
q_e = h_1-h_4
$$

$$
q_e = (366.52-269.85)\ \mathrm{kJ/kg}
$$

<div class="answer-highlight" markdown="0">
$$
q_e = 96.67\ \mathrm{kJ/kg}
$$
</div>

### C.2 Refrigerant Mass Flow Rate

<u>Given:</u>

$$
\dot{Q}_e = 6.50\ \mathrm{kW}
$$

$$
\dot{Q}_e = \dot{m}q_e
$$

$$
\dot{m} = \frac{\dot{Q}_e}{q_e}
$$

$$
\dot{m} = \frac{6.50\ \mathrm{kJ/s}}
{96.67\ \mathrm{kJ/kg}}
$$

<div class="answer-highlight" markdown="0">
$$
\dot{m} \approx 0.06724\ \mathrm{kg/s}
$$
</div>

### C.3 Compressor Power

$$
\dot{W}_c = \dot{m}(h_2-h_1)
$$

$$
\dot{W}_c =
(0.06724\ \mathrm{kg/s})
(395.9433-366.52)\ \mathrm{kJ/kg}
$$

$$
\dot{W}_c = 1.9784\ \mathrm{kJ/s}
$$

<div class="answer-highlight" markdown="0">
$$
\dot{W}_c \approx 1.98\ \mathrm{kW}
$$
</div>

### C.4 Cooling COP

$$
COP_R = \frac{\dot{Q}_e}{\dot{W}_c}
$$

$$
COP_R = \frac{6.50\ \mathrm{kW}}
{1.9784\ \mathrm{kW}}
$$

<div class="answer-highlight" markdown="0">
$$
COP_R \approx 3.29
$$
</div>

*note: units cancel out*

### C.5 Condenser Heat Rejection

<u>Energy balance:</u>

$$
\dot{Q}_e+\dot{W}_c-\dot{Q}_c=0
$$

$$
\dot{Q}_c = \dot{Q}_e+\dot{W}_c
$$

$$
\dot{Q}_c = (6.50+1.9784)\ \mathrm{kW}
$$

<div class="answer-highlight" markdown="0">
$$
\dot{Q}_c \approx 8.48\ \mathrm{kW}
$$
</div>

### C.6 Compressor Inlet Volumetric Flow Rate

$$
\dot{V}_1 = \dot{m}v_1
$$

$$
\dot{V}_1 =
(0.06724\ \mathrm{kg/s})
(0.048235\ \mathrm{m^3/kg})
$$

<div class="answer-highlight" markdown="0">
$$
\dot{V}_1 \approx 0.003243\ \mathrm{m^3/s}
$$
</div>

<u>Conversion to m³/h:</u>

$$
\dot{V}_1 =
0.003243\ \mathrm{m^3/s}
\left(\frac{3600\ \mathrm{s}}{1\ \mathrm{h}}\right)
$$

<div class="answer-highlight" markdown="0">
$$
\dot{V}_1 \approx 11.68\ \mathrm{m^3/h}
$$
</div>

### Part C: Answer Summary

- **C.1 (Refrigeration effect):** 96.67 kJ/kg
- **C.2 (Refrigerant mass flow rate):** 0.06724 kg/s
- **C.3 (Compressor power):** 1.98 kW
- **C.4 (Cooling COP):** 3.29
- **C.5 (Condenser heat rejection):** 8.48 kW
- **C.6 (Compressor inlet volumetric flow rate):** 0.003243 m³/s or 11.68 m³/h


## References
[1] MAE 2210. *R-1234yf Property Tables — Textbook Format.*

[2] help with LaTeX formatting: https://latexeditor.lagrida.com/

