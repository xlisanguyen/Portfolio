---
layout: project
title: Lightweight Pedestrian Truss Bridge
featured: true
image: /assets/images/ithacaBridge.webp
imagealt: Ithaca bridge
permalink: /projects/pedestrian-truss-bridge/
---

## ★ Design Requirements

| Parameter | Requirement |
|---|---|
| Bridge span | 12 m |
| Truss height | 2.0–3.0 m |
| Bridge width | 2.0 m |
| Total pedestrian load | 30 kN, uniformly distributed |
| Minimum factor of safety | 2.0 |
| Maximum vertical deflection | 25 mm |
| Supports | Pin and roller |
| Structural configuration | Planar, pin-jointed truss |

The two longitudinal trusses must share the pedestrian loading symmetrically. Include member self-weight in the final verification. Members must be straight, the configuration rigid, and the bridge symmetric about its centerline.

## ★ Concept Design & Truss Configuration

With all engineering design problems, we must first decide where we can even begin. With our established design criteria outline aboved, we have creative freedom on what our truss configuration will look like.

Immediately, I knew I wanted to do a flat truss design since they’re typically lighter and work well for short connections. Before getting into the calculations, I thought about the bridges I’ve personally walked on, just to get a few ideas. The Fall Creek Suspension Bridge here in Ithaca is a 270-foot-long (BridgeHunter.com) pedestrian wire suspension bridge spanning Fall Creek Gorge near Cornell. It appears to incorporate a Warren truss configuration with vertical members. I will say, if you’ve ever walked across this bridge, it feels quite wobbly and, frankly, a little scary. Though this is likely due in part to its length and cable suspension system. While drawing initial inspiration from the Warren truss used in this bridge, there were still other configurations to consider. For simplicity and convention, I decided to explore the Pratt, Warren, and Howe trusses for our lightweight pedestrian bridge. 

Considering that our bridge is only 12 meters long, I didn’t see much reason to immediately jump into more complicated configurations such as the K or Baltimore truss. While these designs have their own structural advantages, the additional members and connections could introduce unnecessary weight and complexity. 

Now, Pratt and Howe trusses are relatively similar in appearance, with the main difference being the orientation of their diagonal members. Under typical vertical loading, the interior diagonals of a Pratt truss primarily experience tension, whereas those of a Howe truss generally experience compression. Since compression introduces the additional concern of buckling, I decided to move on with just analyzing the Pratt design as opposed to the Howe to cut out some extra calculations.

With this in mind, I compared the Pratt and Warren configurations under the same loading conditions and with comparable geometries to determine which has greater potential for weight minimization while still meeting our established design criteria.

## ★ Quantitative Comparison: Pratt vs. Warren

<div class="bridge-section-divider" role="separator" style="height: 0; border-top: 1px solid #d9a1b7; margin: 28px 0 20px;"></div>

### [1] Schematics

<div style="display: flex; flex-wrap: wrap; gap: 16px; align-items: flex-start;">
  <div style="flex: 1 1 260px; min-width: 0;">
    <img src="{{ '/assets/images/IMG_0311.PNG' | relative_url }}" alt="Pratt truss sketch" style="width: 100%; height: auto;">
    <div style="overflow-x: auto; margin-top: 12px;">
      <table>
        <thead><tr><th>Member Type</th><th>Quantity</th><th>Individual Length (m)</th><th>Total Length (m)</th></tr></thead>
        <tbody>
          <tr><td>Bottom Chord</td><td>6</td><td>2.000</td><td>12.000</td></tr>
          <tr><td>Top Chord</td><td>4</td><td>2.000</td><td>8.000</td></tr>
          <tr><td>Vertical</td><td>5</td><td>2.500</td><td>12.500</td></tr>
          <tr><td>Diagonal</td><td>6</td><td>3.202</td><td>19.209</td></tr>
          <tr><td><strong>Total</strong></td><td><strong>21</strong></td><td></td><td><strong>51.709</strong></td></tr>
        </tbody>
      </table>
    </div>
  </div>
  <div style="flex: 1 1 260px; min-width: 0;">
    <img src="{{ '/assets/images/IMG_0312.PNG' | relative_url }}" alt="Warren truss sketch" style="width: 100%; height: auto;">
    <div style="overflow-x: auto; margin-top: 12px;">
      <table>
        <thead><tr><th>Member Type</th><th>Quantity</th><th>Individual Length (m)</th><th>Total Length (m)</th></tr></thead>
        <tbody>
          <tr><td>Bottom Chord</td><td>6</td><td>2.000</td><td>12.000</td></tr>
          <tr><td>Top Chord</td><td>5</td><td>2.000</td><td>10.000</td></tr>
          <tr><td>Diagonal</td><td>12</td><td>2.693</td><td>32.311</td></tr>
          <tr><td><strong>Total</strong></td><td><strong>23</strong></td><td></td><td><strong>54.311</strong></td></tr>
        </tbody>
      </table>
    </div>
  </div>
</div>

| Parameter | Pratt Truss | Warren Truss |
|---|---:|---:|
| Span (m) | 12 | 12 |
| Height (m) | 2.5 | 2.5 |
| Panels | 6 | 6 |
| Joints | 12 | 13 |
| Members | 21 | 23 |
| Total Member Length (m) | 51.709 | 54.311 |

Note: If both designs used the same material and cross-sectional area, the Pratt would already be lighter just based on this info.

#### Statics Conditions

<img src="{{ '/assets/images/Static%20conditions' | relative_url }}" alt="Static conditions" style="display: block; width: 100%; max-width: 850px; height: auto; margin: 12px auto;">

#### Additional Calculations
<img src="{{ '/assets/images/Loads1' | relative_url }}" alt="Load calculations" style="display: block; width: 100%; max-width: 850px; height: auto; margin: 12px auto;">

<div class="bridge-section-divider" role="separator" style="height: 0; border-top: 1px solid #d9a1b7; margin: 28px 0 20px;"></div>

### [2] Free-Body Diagrams

<img src="{{ '/assets/images/Rxn1' | relative_url }}" alt="Reaction calculations and free-body diagram" style="display: block; width: 100%; max-width: 850px; height: auto; margin: 12px auto;">

<div class="bridge-section-divider" role="separator" style="height: 0; border-top: 1px solid #d9a1b7; margin: 28px 0 20px;"></div>

### [3] Complete Member-Force Analysis

#### Pratt Truss:

<div class="pratt-force-layout">
  <div class="pratt-force-image">
    <img src="{{ '/assets/images/PrattNew%20.png' | relative_url }}" alt="Pratt truss internal member force calculations" style="display: block; width: 100%; height: auto;">
  </div>
  <div class="pratt-force-table">
    <div style="overflow-x: auto;">
      <table>
        <thead><tr><th>Member</th><th>Length (m)</th><th>Axial force (kN)</th><th>Tension / compression</th></tr></thead>
        <tbody>
          <tr><td>AB</td><td>2.000</td><td>5.000</td><td>Tension</td></tr>
          <tr><td>BC</td><td>2.000</td><td>5.000</td><td>Tension</td></tr>
          <tr><td>CD</td><td>2.000</td><td>8.000</td><td>Tension</td></tr>
          <tr><td>DE</td><td>2.000</td><td>8.000</td><td>Tension</td></tr>
          <tr><td>EF</td><td>2.000</td><td>5.000</td><td>Tension</td></tr>
          <tr><td>FG</td><td>2.000</td><td>5.000</td><td>Tension</td></tr>
          <tr><td>HI</td><td>2.000</td><td>8.000</td><td>Compression</td></tr>
          <tr><td>IJ</td><td>2.000</td><td>9.000</td><td>Compression</td></tr>
          <tr><td>JK</td><td>2.000</td><td>9.000</td><td>Compression</td></tr>
          <tr><td>KL</td><td>2.000</td><td>8.000</td><td>Compression</td></tr>
          <tr><td>BH</td><td>2.500</td><td>2.500</td><td>Tension</td></tr>
          <tr><td>CI</td><td>2.500</td><td>1.250</td><td>Compression</td></tr>
          <tr><td>DJ</td><td>2.500</td><td>0.000</td><td>Zero-force</td></tr>
          <tr><td>EK</td><td>2.500</td><td>1.250</td><td>Compression</td></tr>
          <tr><td>FL</td><td>2.500</td><td>2.500</td><td>Tension</td></tr>
          <tr><td>AH</td><td>3.202</td><td>8.004</td><td>Compression</td></tr>
          <tr><td>HC</td><td>3.202</td><td>4.802</td><td>Tension</td></tr>
          <tr><td>ID</td><td>3.202</td><td>1.601</td><td>Tension</td></tr>
          <tr><td>DK</td><td>3.202</td><td>1.601</td><td>Tension</td></tr>
          <tr><td>EL</td><td>3.202</td><td>4.802</td><td>Tension</td></tr>
          <tr><td>LG</td><td>3.202</td><td>8.004</td><td>Compression</td></tr>
        </tbody>
      </table>
    </div>
  </div>
</div>

<div class="truss-force-divider" role="separator" style="display: block; width: 100%; height: 0; border-top: 3px dashed #b77b95; margin: 40px 0 32px;"></div>

#### Warren Truss:

<div class="pratt-force-layout">
  <div class="pratt-force-image">
    <img src="{{ '/assets/images/WarrenNew.png' | relative_url }}" alt="Warren truss member force calculations" style="display: block; width: 100%; height: auto;">
  </div>
  <div class="pratt-force-table">
    <div style="overflow-x: auto;">
      <table>
        <thead><tr><th>Member</th><th>Length (m)</th><th>Axial force (kN)</th><th>Tension / compression</th></tr></thead>
        <tbody>
          <tr><td>AB</td><td>2.000</td><td>2.500</td><td>Tension</td></tr>
          <tr><td>BC</td><td>2.000</td><td>6.500</td><td>Tension</td></tr>
          <tr><td>CD</td><td>2.000</td><td>8.500</td><td>Tension</td></tr>
          <tr><td>DE</td><td>2.000</td><td>8.500</td><td>Tension</td></tr>
          <tr><td>EF</td><td>2.000</td><td>6.500</td><td>Tension</td></tr>
          <tr><td>FG</td><td>2.000</td><td>2.500</td><td>Tension</td></tr>
          <tr><td>HI</td><td>2.000</td><td>5.000</td><td>Compression</td></tr>
          <tr><td>IJ</td><td>2.000</td><td>8.000</td><td>Compression</td></tr>
          <tr><td>JK</td><td>2.000</td><td>9.000</td><td>Compression</td></tr>
          <tr><td>KL</td><td>2.000</td><td>8.000</td><td>Compression</td></tr>
          <tr><td>LM</td><td>2.000</td><td>5.000</td><td>Compression</td></tr>
          <tr><td>AH</td><td>2.693</td><td>6.731</td><td>Compression</td></tr>
          <tr><td>HB</td><td>2.693</td><td>6.731</td><td>Tension</td></tr>
          <tr><td>BI</td><td>2.693</td><td>4.039</td><td>Compression</td></tr>
          <tr><td>IC</td><td>2.693</td><td>4.039</td><td>Tension</td></tr>
          <tr><td>CJ</td><td>2.693</td><td>1.346</td><td>Compression</td></tr>
          <tr><td>JD</td><td>2.693</td><td>1.346</td><td>Tension</td></tr>
          <tr><td>DK</td><td>2.693</td><td>1.346</td><td>Tension</td></tr>
          <tr><td>KE</td><td>2.693</td><td>1.346</td><td>Compression</td></tr>
          <tr><td>EL</td><td>2.693</td><td>4.039</td><td>Tension</td></tr>
          <tr><td>LF</td><td>2.693</td><td>4.039</td><td>Compression</td></tr>
          <tr><td>FM</td><td>2.693</td><td>6.731</td><td>Tension</td></tr>
          <tr><td>MG</td><td>2.693</td><td>6.731</td><td>Compression</td></tr>
        </tbody>
      </table>
    </div>
  </div>
</div>

<div class="bridge-section-divider" role="separator" style="height: 0; border-top: 1px solid #d9a1b7; margin: 28px 0 20px;"></div>

### [4] Material and Cross-Section Selection Justification with Stress Analysis

#### A. Material Selection Reasoning

The first two metals I thought about using were aluminum and steel. Looking through Appendix C of *Statics and Mechanics of Materials* by Ferdinand P. Beer et al., I narrowed my options down to ASTM-A709 Grade 50 steel and Aluminum 6061-T6.  Steel A709 Grade 50 for its  higher yield strength than A36 steel (50 ksi compared to 36 ksi). And 6061-T6 for its reasonable yield strength at a considerably lower specific weight.

#### A.1 Properties

*From Appendix C of Statics and Mechanics of Materials*

| Property | ASTM-A709 Grade 345 | Aluminum 6061-T6 |
|---|---:|---:|
| Density, ρ (kg/m³) | 7,860 | 2,710 |
| Yield strength, σᵧ (MPa) | 345 | 240 |
| Modulus of elasticity, E (GPa) | 200 | 70 |

#### A.2 Comparison

| Parameter | ASTM-A709 Grade 345 | Aluminum 6061-T6 |
|---|---:|---:|
| Specific strength, **σᵧ/ρ** (kN·m/kg) | 43.89 | **88.56** |
| Specific stiffness, **E/ρ** (MN·m/kg) | 25.45 | **25.83** |

#### A.3 Material Selection

Steel is stronger and stiffer, but aluminum has nearly twice the specific strength (88.56 > 43.89 kN·m/kg) and a slightly higher specific stiffness (25.83 > 25.45 MN·m/kg). To minimize weight, I'll be continuing calculations using Aluminum 6061-T6 for both designs.

#### B. Member Dimensions

<img src="{{ '/assets/images/CrossB.png' | relative_url }}" alt="Handwritten cross-section and member dimension calculations" style="display: block; width: 100%; max-width: 850px; height: auto; margin: 12px auto;">

#### C. Stress Analysis and Factor of Safety

<p><a href="{{ '/assets/images/Section%20C%20-%20Stress%20Analysis%20and%20Factor%20of%20Safety.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer" style="color: #1565c0 !important; text-decoration: underline;">Click here to see full calculations for this section</a></p>

<p style="font-size: 0.8rem; font-style: italic;">Sorry, the detailed calculations are provided in a separate PDF rather than displayed directly on the site. My iPad died :( From this section on, calculations will be shown either in PDF or LaTeX formatting.</p>

*Preliminary design iteration: uniform 9 mm × 9 mm solid square members. Buckling is excluded.*

##### C.1 Self-Weight

Half of each member's weight is applied at each connecting joint.

**Member weight summary**

| Member type | Length (m) | Weight (N) |
|---|---:|---:|
| Bottom and top chords | 2.000 | 4.307 |
| Pratt vertical | 2.500 | 5.383 |
| Pratt diagonal | 3.202 | 6.894 |
| Warren diagonal | 2.693 | 5.798 |

##### C.2 Updated Joint Loads and Member Forces

The member self-weight is distributed equally between its connecting joints. All loads below act downward.

<img src="{{ '/assets/images/AB.png' | relative_url }}" alt="Drawing of updated member loading" style="display: block; width: 100%; max-width: 850px; height: auto; margin: 12px auto;">

| Joint | Pratt total load (N) | Warren total load (N) |
|---|---:|---:|
| A | 1255.601 | 1255.052 |
| B | 2506.999 | 2510.105 |
| C | 2510.446 | 2510.105 |
| D | 2513.893 | 2510.105 |
| E | 2510.446 | 2510.105 |
| F | 2506.999 | 2510.105 |
| G | 1255.601 | 1255.052 |
| H | 11.739 | 7.952 |
| I | 10.446 | 10.105 |
| J | 6.999 | 10.105 |
| K | 10.446 | 10.105 |
| L | 11.739 | 10.105 |
| M | — | 7.952 |

**Updated support reactions**

| Reaction | Pratt (N) | Warren (N) |
|---|---:|---:|
| A<sub>x</sub> | 0 | 0 |
| A<sub>y</sub> | 7555.675 | 7558.476 |
| G<sub>y</sub> | 7555.675 | 7558.476 |

Member forces were recalculated using joint equilibrium and symmetry with the updated loads.

##### C.3 Normal Stress and Factor of Safety

Same material and cross-sectional area for all members. The largest axial force magnitude corresponds to the lowest factor of safety.

| Parameter | Pratt | Warren |
|---|---:|---:|
| Governing members | IJ, JK | JK |
| Maximum stress magnitude (MPa) | 112.02 | 112.00 |
| Minimum factor of safety | 2.143 | 2.143 |
| Required factor of safety | 2.000 | 2.000 |
| Yielding requirement | Pass | Pass |

Both designs meet the minimum factor of safety for yielding. Deflection still needs to be checked.

##### C.4 Results Summary

**Pratt Truss**

| Member | Axial force (kN) | Stress (MPa) | FS | Status |
|---|---:|---:|---:|---|
| AB | 5.040 | 62.22 | 3.86 | Pass |
| BC | 5.040 | 62.22 | 3.86 | Pass |
| CD | 8.065 | 99.57 | 2.41 | Pass |
| DE | 8.065 | 99.57 | 2.41 | Pass |
| EF | 5.040 | 62.22 | 3.86 | Pass |
| FG | 5.040 | 62.22 | 3.86 | Pass |
| HI | -8.065 | -99.57 | 2.41 | Pass |
| IJ | -9.073 | -112.02 | 2.14 | Pass |
| JK | -9.073 | -112.02 | 2.14 | Pass |
| KL | -8.065 | -99.57 | 2.41 | Pass |
| BH | 2.507 | 30.95 | 7.75 | Pass |
| CI | -1.271 | -15.69 | 15.30 | Pass |
| DJ | -0.007 | -0.09 | 2777.73 | Pass |
| EK | -1.271 | -15.69 | 15.30 | Pass |
| FL | 2.507 | 30.95 | 7.75 | Pass |
| AH | -8.068 | -99.61 | 2.41 | Pass |
| HC | 4.842 | 59.78 | 4.01 | Pass |
| ID | 1.614 | 19.93 | 12.04 | Pass |
| DK | 1.614 | 19.93 | 12.04 | Pass |
| EL | 4.842 | 59.78 | 4.01 | Pass |
| LG | -8.068 | -99.61 | 2.41 | Pass |

$$FS_{\min}=2.14$$

**Warren Truss**

| Member | Axial force (kN) | Stress (MPa) | FS | Status |
|---|---:|---:|---:|---|
| AB | 2.521 | 31.13 | 7.71 | Pass |
| BC | 6.554 | 80.91 | 2.97 | Pass |
| CD | 8.570 | 105.80 | 2.27 | Pass |
| DE | 8.570 | 105.80 | 2.27 | Pass |
| EF | 6.554 | 80.91 | 2.97 | Pass |
| FG | 2.521 | 31.13 | 7.71 | Pass |
| HI | -5.040 | -62.22 | 3.86 | Pass |
| IJ | -8.064 | -99.55 | 2.41 | Pass |
| JK | -9.072 | -112.00 | 2.14 | Pass |
| KL | -8.064 | -99.55 | 2.41 | Pass |
| LM | -5.040 | -62.22 | 3.86 | Pass |
| AH | -6.789 | -83.81 | 2.86 | Pass |
| HB | 6.780 | 83.71 | 2.87 | Pass |
| BI | -4.077 | -50.33 | 4.77 | Pass |
| IC | 4.066 | 50.20 | 4.78 | Pass |
| CJ | -1.363 | -16.82 | 14.27 | Pass |
| JD | 1.352 | 16.69 | 14.38 | Pass |
| DK | 1.352 | 16.69 | 14.38 | Pass |
| KE | -1.363 | -16.82 | 14.27 | Pass |
| EL | 4.066 | 50.20 | 4.78 | Pass |
| LF | -4.077 | -50.33 | 4.77 | Pass |
| FM | 6.780 | 83.71 | 2.87 | Pass |
| MG | -6.789 | -83.81 | 2.86 | Pass |

$$FS_{\min}=2.14$$

Both preliminary designs satisfy the yielding requirement with member self-weight included. The 25 mm deflection limit still needs to be checked; dimensions may change in later iterations.

<div class="bridge-section-divider" role="separator" style="height: 0; border-top: 1px solid #d9a1b7; margin: 28px 0 20px;"></div>

### [5] Vertical Deflection Calculation

<p><a href="{{ '/assets/Vertical%20Deflection%20Calculations.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer" style="color: #1565c0 !important; text-decoration: underline;">Click here to see full calculations for this section</a></p>

#### A. Virtual Work Method

A downward unit load is applied at joint D to determine the midspan deflection. Actual member forces from Section C include member self-weight.

**Given:** A = 81 mm², E = 70,000 MPa, allowable deflection = 25 mm.

$$\delta_D=\frac{1}{AE}\sum FnL$$

F = actual axial member force; n = virtual member force per unit load; L = member length.

#### B. Virtual Loading Diagrams

<img src="{{ '/assets/images/Virtual%20Loading%20Diagrams.png' | relative_url }}" alt="Virtual loading diagrams for the Pratt and Warren trusses" style="display: block; width: 100%; max-width: 1000px; margin: 16px auto;">

**Virtual support reactions (both trusses):** Aₓ = 0, Aᵧ = Gᵧ = 0.5 N.

#### C. Vertical Deflection Calculations

Virtual member forces determined using the method of joints and symmetry. Positive = tension; negative = compression. Symmetric members grouped together.

##### C.1 Pratt Truss

| Member(s) | F (N) | n | L (mm) | Combined FnL (N·mm) |
|---|---:|---:|---:|---:|
| AB, FG | 5040.06 | 0.4000 | 2000 | 8,064,096 |
| BC, EF | 5040.06 | 0.4000 | 2000 | 8,064,096 |
| CD, DE | 8065.13 | 0.8000 | 2000 | 25,808,414 |
| HI, KL | −8065.13 | −0.8000 | 2000 | 25,808,414 |
| IJ, JK | −9073.49 | −1.2000 | 2000 | 43,552,732 |
| BH, FL | 2507.00 | 0 | 2500 | 0 |
| CI, EK | −1270.89 | −0.5000 | 2500 | 3,177,228 |
| DJ | −7.00 | 0 | 2500 | 0 |
| AH, LG | −8068.03 | −0.6403 | 3201.56 | 33,078,933 |
| HC, EL | 4842.47 | 0.6403 | 3201.56 | 19,854,143 |
| ID, DK | 1614.16 | 0.6403 | 3201.56 | 6,618,048 |
| **Total** | | | | **174,026,104** |

$$\delta_D=\frac{174,026,104}{81(70,000)}=\boxed{30.69\text{ mm downward}}$$

##### C.2 Warren Truss

| Member(s) | F (N) | n | L (mm) | Combined FnL (N·mm) |
|---|---:|---:|---:|---:|
| AB, FG | 2521.37 | 0.2000 | 2000 | 2,017,096 |
| BC, EF | 6553.71 | 0.6000 | 2000 | 15,728,893 |
| CD, DE | 8569.87 | 1.0000 | 2000 | 34,279,494 |
| HI, LM | −5039.56 | −0.4000 | 2000 | 8,063,294 |
| IJ, KL | −8063.81 | −0.8000 | 2000 | 25,804,194 |
| JK | −9071.89 | −1.2000 | 2000 | 21,772,547 |
| AH, MG | −6789.00 | −0.5385 | 2692.58 | 19,688,087 |
| HB, FM | 6780.43 | 0.5385 | 2692.58 | 19,663,251 |
| BI, LF | −4076.97 | −0.5385 | 2692.58 | 11,823,200 |
| IC, EL | 4066.08 | 0.5385 | 2692.58 | 11,791,638 |
| CJ, KE | −1362.62 | −0.5385 | 2692.58 | 3,951,587 |
| JD, DK | 1351.73 | 0.5385 | 2692.58 | 3,920,025 |
| **Total** | | | | **178,503,304** |

$$\delta_D=\frac{178,503,304}{81(70,000)}=\boxed{31.48\text{ mm downward}}$$

#### D. Results and Comparison

Vertical deflection at each deck joint, calculated using a unit load at the corresponding joint:

| Joint(s) | Pratt (mm) | Warren (mm) |
|---|---:|---:|
| A, G | 0 | 0 |
| B, F | 16.90 | 16.54 |
| C, E | 26.40 | 27.60 |
| D | **30.69** | **31.48** |

| Design requirement | Pratt | Warren |
|---|---|---|
| Minimum factor of safety ≥ 2 | Pass | Pass |
| Maximum vertical deflection ≤ 25 mm | Fail | Fail |

Both trusses meet the yielding requirement but exceed the allowable vertical deflection. A larger cross-sectional area is needed for the next design iteration.

<div class="bridge-section-divider" role="separator" style="height: 0; border-top: 1px solid #d9a1b7; margin: 28px 0 20px;"></div>

### [6] Total Structural Mass Calculation

**Given:** ρ = 2710 kg/m³, A = 81 × 10⁻⁶ m²

$$m=2\rho AL$$

*Factor of 2 accounts for both longitudinal trusses.*

#### A. Pratt Truss

$$m=2(2710)(81\times10^{-6})(51.709)$$

**m = 22.70 kg**

#### B. Warren Truss

$$m=2(2710)(81\times10^{-6})(54.311)$$

**m = 23.84 kg**

#### C. Mass Comparison

| Parameter | Pratt | Warren |
|---|---:|---:|
| Member length per truss (m) | 51.709 | 54.311 |
| Mass per truss (kg) | 11.35 | 11.92 |
| Total truss mass (kg) | 22.70 | 23.84 |

$$\frac{23.84-22.70}{23.84}\times100\approx4.8\%$$

The Pratt truss configuration is **4.8% lighter** than the Warren configuration.

<div class="bridge-section-divider" role="separator" style="height: 0; border-top: 1px solid #d9a1b7; margin: 28px 0 20px;"></div>

### [7] Comparison of Design Iterations

<p><a href="{{ '/assets/images/Design%20Iteration%20Calculations.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer" style="color: #1565c0 !important; text-decoration: underline;">Click here to see full calculations for this section</a></p>

Both preliminary designs satisfied the yielding requirement but exceeded the allowable deck deflection. The second iteration used larger uniform square cross-sections with the original material and geometry unchanged.

#### A. Cross-Section Optimization

Pedestrian and self-weight contributions were determined from the member forces in [3] and [4] and the virtual forces in [5].

$$F_{SW,1}=F_1-F_P$$

$$\delta_{SW}=\frac{\sum (F_1-F_P)nL}{A_1E}$$

For a uniform change in area, the self-weight contribution remains constant and the pedestrian-load contribution is inversely proportional to area.

$$\delta_2=\delta_{P,1}\frac{A_1}{A_2}+\delta_{SW}$$

$$A_{\mathrm{required}}=\frac{A_1\delta_{P,1}}{25-\delta_{SW}}$$

| Parameter | Pratt | Warren |
|---|---:|---:|
| Initial area (mm²) | 81 | 81 |
| Pedestrian deflection at D (mm) | 30.4398 | 31.2304 |
| Self-weight deflection at D (mm) | 0.2526 | 0.2517 |
| Required area (mm²) | 99.632 | 102.215 |
| Required side length (mm) | 9.982 | 10.110 |
| Selected side length (mm) | 10 | 11 |
| Selected area (mm²) | 100 | 121 |

*Side lengths rounded up to the nearest whole millimeter.*

#### B. Updated Member Forces

$$w=\rho A_2g$$

$$F_2=F_P+(F_1-F_P)\frac{A_2}{A_1}$$

| Parameter | Pratt | Warren |
|---|---:|---:|
| Weight per unit length (N/m) | 2.659 | 3.217 |
| Self-weight per truss (N) | 137.470 | 174.707 |
| Aᵧ = Gᵧ (N) | 7568.735 | 7587.354 |
| Aₓ (N) | 0 | 0 |

##### B.1 Pratt Truss

| Members | Pedestrian force (N) | Iteration 1 force (N) | Iteration 2 force (N) |
|---|---:|---:|---:|
| AB, FG | 5000.00 | 5040.06 | 5049.46 |
| BC, EF | 5000.00 | 5040.06 | 5049.46 |
| CD, DE | 8000.00 | 8065.13 | 8080.41 |
| HI, KL | −8000.00 | −8065.13 | −8080.41 |
| IJ, JK | −9000.00 | −9073.49 | −9090.72 |
| BH, FL | 2500.00 | 2507.00 | 2508.64 |
| CI, EK | −1250.00 | −1270.89 | −1275.79 |
| DJ | 0 | −7.00 | −8.64 |
| AH, LG | −8003.91 | −8068.03 | −8083.07 |
| HC, EL | 4802.34 | 4842.47 | 4851.89 |
| ID, DK | 1600.78 | 1614.16 | 1617.30 |

##### B.2 Warren Truss

| Members | Pedestrian force (N) | Iteration 1 force (N) | Iteration 2 force (N) |
|---|---:|---:|---:|
| AB, FG | 2500.00 | 2521.37 | 2531.92 |
| BC, EF | 6500.00 | 6553.71 | 6580.23 |
| CD, DE | 8500.00 | 8569.87 | 8604.38 |
| HI, LM | −5000.00 | −5039.56 | −5059.09 |
| IJ, KL | −8000.00 | −8063.81 | −8095.32 |
| JK | −9000.00 | −9071.89 | −9107.40 |
| AH, MG | −6731.46 | −6789.00 | −6817.41 |
| HB, FM | 6731.46 | 6780.43 | 6804.62 |
| BI, LF | −4038.87 | −4076.97 | −4095.78 |
| IC, EL | 4038.87 | 4066.08 | 4079.52 |
| CJ, KE | −1346.29 | −1362.62 | −1370.68 |
| JD, DK | 1346.29 | 1351.73 | 1354.42 |

#### C. Updated Stress and Factor of Safety

$$\sigma=\frac{F_2}{A_2},\qquad FS=\frac{\sigma_y}{|\sigma|}$$

| Parameter | Pratt | Warren |
|---|---:|---:|
| Governing members | IJ, JK | JK |
| Maximum force magnitude (N) | 9090.72 | 9107.40 |
| Maximum stress magnitude (MPa) | 90.91 | 75.27 |
| Minimum factor of safety | 2.640 | 3.189 |
| Yielding requirement | Pass | Pass |

#### D. Updated Vertical Deflection

The virtual member forces remained unchanged. Deflections were calculated using the updated actual member forces and cross-sectional areas.

$$\delta_D=\frac{\sum F_2nL}{A_2E}$$

Pratt:

$$\delta_D=\frac{174,362,071.22}{100(70,000)}=24.91\text{ mm}$$

Warren:

$$\delta_D=\frac{179,207,948.30}{121(70,000)}=21.16\text{ mm}$$

| Joint(s) | Pratt (mm) | Warren (mm) |
|---|---:|---:|
| A, G | 0 | 0 |
| B, F | 13.71 | 11.12 |
| C, E | 21.43 | 18.55 |
| D | 24.91 | 21.16 |

Both satisfy the deck deflection requirement of 25 mm. The Pratt top joint J also remains within the limit (24.912 mm).

#### E. Updated Structural Mass

$$m=2\rho A_2L$$

Pratt:

$$m=2(2710)(100\times10^{-6})(51.709)=28.03\text{ kg}$$

Warren:

$$m=2(2710)(121\times10^{-6})(54.311)=35.62\text{ kg}$$

#### F. Final Comparison

| Parameter | Pratt (1) | Pratt (2) | Warren (1) | Warren (2) |
|---|---:|---:|---:|---:|
| Square side (mm) | 9 | 10 | 9 | 11 |
| Area (mm²) | 81 | 100 | 81 | 121 |
| Total longitudinal truss mass (kg) | 22.70 | 28.03 | 23.84 | 35.62 |
| Minimum factor of safety | 2.143 | 2.640 | 2.143 | 3.189 |
| Maximum deck deflection (mm) | 30.69 | 24.91 | 31.48 | 21.16 |
| Yielding requirement | Pass | Pass | Pass | Pass |
| Deck deflection requirement | Fail | Pass | Fail | Pass |

$$\frac{35.61823-28.02648}{35.61823}\times100=21.3\%$$

**Selected design:** Pratt truss, iteration 2, with 10 mm × 10 mm solid square members. The revised Pratt is approximately 21.3% lighter than the revised Warren and meets the modeled yielding and deflection requirements. Buckling is excluded from this analysis; the selected section has limited deflection margin and is not a construction-ready design.

<div class="bridge-section-divider" role="separator" style="height: 0; border-top: 1px solid #d9a1b7; margin: 28px 0 20px;"></div>

### [8] Final Design Drawing and Engineering Recommendations

#### A. Final Design Drawing

<img src="{{ '/assets/images/Final.png' | relative_url }}" alt="Final bridge design drawing" style="display: block; width: 100%; max-width: 1100px; margin: 16px auto;">

#### B. Final Design Specifications

| Parameter | Final design |
|---|---|
| Truss configuration | Pratt |
| Material | Aluminum 6061-T6 |
| Span | 12 m |
| Height | 2.5 m |
| Bridge width | 2 m |
| Number of panels | 6 |
| Members per truss | 21 |
| Solid square cross-section | 10 × 10 mm |
| Cross-sectional area | 100 mm² |
| Total longitudinal truss mass | 28.03 kg |

#### C. Design Requirement Verification

| Requirement | Final result | Status |
|---|---|---|
| Span: 12 m | 12 m | Pass |
| Height: 2–3 m | 2.5 m | Pass |
| Width: 2 m | 2 m | Pass |
| Pedestrian load: 30 kN | 15 kN per truss | Included |
| Member self-weight | 137.47 N per truss | Included |
| Minimum factor of safety against yielding: 2 | 2.640 | Pass |
| Maximum vertical deflection: 25 mm | 24.91 mm | Pass |
| Support conditions | Pin and roller | Pass |
| Rigidity and symmetry | Stable planar truss; symmetric geometry and loading | Pass in planar model |
| Structural mass | 28.03 kg (both longitudinal trusses) | Lightest acceptable iteration |

#### D. Engineering Recommendations

The Pratt configuration was selected due to its lower structural mass compared to the Warren configuration. Although both preliminary designs satisfied the yielding requirement, neither satisfied the vertical deflection requirement.

Increasing the Pratt member cross-section from 9 × 9 mm to 10 × 10 mm reduced the midspan deflection from 30.69 mm to 24.91 mm. The revised design satisfied the modeled yielding and deflection requirements while remaining approximately 21.3% lighter than the revised Warren configuration.

The remaining deflection margin is approximately 0.09 mm. A slightly larger cross-section could provide additional stiffness at the expense of increased mass. Further analysis of member buckling, connections, decking, and lateral stability would be necessary before practical implementation.

<div class="bridge-section-divider" role="separator" style="height: 0; border-top: 1px solid #d9a1b7; margin: 28px 0 20px;"></div>

## ★ References

[1] For adding tables into GitHub: https://www.tablesgenerator.com/markdown_tables
  
[2] Fall Creek Bridge Info: https://www.bridgehunter.com/bridges/83894
