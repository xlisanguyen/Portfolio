---
layout: project
title: Lightweight Pedestrian Truss Bridge
featured: true
image: /assets/images/truss-bridge/placeholder.svg
imagealt: Project cover placeholder
permalink: /projects/pedestrian-truss-bridge/
---

## ★ Abstract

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

<div style="max-width: 900px; margin: 16px auto 24px;">
  <iframe src="{{ '/assets/images/Section%20C%20-%20Stress%20Analysis%20and%20Factor%20of%20Safety.pdf' | relative_url }}#view=FitH" title="Section C calculation pages" style="display: block; width: 100%; height: 75vh; min-height: 480px; border: 1px solid #d9a1b7; border-radius: 4px;" loading="lazy"></iframe>
  <p style="font-size: 0.8rem; text-align: right; margin-top: 6px;"><a href="{{ '/assets/images/Section%20C%20-%20Stress%20Analysis%20and%20Factor%20of%20Safety.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer">Open full PDF</a></p>
</div>

<p style="font-size: 0.8rem; font-style: italic;">Note: Unlike the earlier digital notes displayed directly on the site, the calculations for this section are displayed in a scrollable PDF viewer.</p>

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

Same material and cross-sectional area for all members. The largest axial force magnitude therefore gives the lowest factor of safety. Starting with these members:

**Given:** A = 81 mm², σ<sub>y</sub> = 240 MPa, minimum FS = 2

**Equations:**

$$\sigma=\frac{F}{A},\qquad FS=\frac{\sigma_y}{\lvert\sigma\rvert}$$

*Pratt (members IJ and JK):*

$$\sigma_{IJ}=\sigma_{JK}=\frac{-9073.486}{81}=-112.02\ \text{MPa}$$

$$FS_{\min}=\frac{240}{112.02}\approx 2.143>2$$

*Warren (member JK):*

$$\sigma_{JK}=\frac{-9071.894}{81}=-112.00\ \text{MPa}$$

$$FS_{\min}=\frac{240}{112.00}\approx 2.143>2$$

Both designs meet the minimum factor of safety of 2 for yielding. Deflection still needs to be checked.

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

<div class="bridge-section-divider" role="separator" style="height: 0; border-top: 1px solid #d9a1b7; margin: 28px 0 20px;"></div>

### [6] Total Structural Mass Calculation

<div class="bridge-section-divider" role="separator" style="height: 0; border-top: 1px solid #d9a1b7; margin: 28px 0 20px;"></div>

### [7] Comparison of Design Iterations

| Iteration | Total truss mass (kg) | Minimum factor of safety | Maximum deflection (mm) |
|---|---:|---:|---:|
| [ID] | — | — | — |

<div class="bridge-section-divider" role="separator" style="height: 0; border-top: 1px solid #d9a1b7; margin: 28px 0 20px;"></div>

### [8] Final Design Drawing and Engineering Recommendations

[Insert final design drawing and discuss limitations.]

| Requirement | Final result | Status |
|---|---|---|
| Span | — | Pending |
| Height | — | Pending |
| Width | — | Pending |
| Load including member self-weight | — | Pending |
| Minimum factor of safety | — | Pending |
| Maximum vertical deflection | — | Pending |
| Rigidity and symmetry | — | Pending |
| Total truss weight | — | Report result |

## ★ References

[1] For adding tables into GitHub: https://www.tablesgenerator.com/markdown_tables
  
[2] Fall Creek Bridge Info: https://www.bridgehunter.com/bridges/83894
