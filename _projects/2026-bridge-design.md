---
layout: project
title: Lightweight Pedestrian Truss Bridge
featured: true
image: /assets/images/truss-bridge/placeholder.svg
imagealt: Project cover placeholder
permalink: /projects/pedestrian-truss-bridge/
---

## ★ Project Overview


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

Immediately, I knew I wanted to do a flat truss design since they’re typically lighter and work well for short connections. Before getting into the calculations, I thought about the bridges I’ve personally walked on just to get a few ideas. The Fall Creek Suspension Bridge here in Ithaca is a 270-foot-long pedestrian wire suspension bridge spanning Fall Creek Gorge near Cornell University. It appears to incorporate a Warren truss configuration with vertical members. I will say, if you’ve ever walked across this bridge, it feels quite wobbly and, frankly, a little scary. Though this is likely due in part to its length and flexible cable suspension system, stiffness was something I really wanted to consider when developing my own design. While I drew some initial inspiration from the Warren truss used in this bridge, I still wanted to consider other configurations before settling on a design. For simplicity and convention, I decided to explore the Pratt, Warren, and Howe trusses for our lightweight pedestrian bridge. 

Considering that our bridge is only 12 meters long, I didn’t see much reason to immediately jump into more complicated configurations such as the K or Baltimore truss. While these designs have their own structural advantages, the additional members and connections could introduce unnecessary weight and complexity. 

Now, Pratt and Howe trusses are relatively similar in appearance, with the main difference being the orientation of their diagonal members. Under typical vertical loading, the interior diagonals of a Pratt truss primarily experience tension, whereas those of a Howe truss generally experience compression. Since compression introduces the additional concern of buckling, I decided to move on with just analyzing the Pratt design as opposed to the Howe to cut out some extra calculations.

With this in mind, I compared the Pratt and Warren configurations under the same loading conditions and with comparable geometries to determine which has greater potential for weight minimization while still meeting our established design criteria.

## ★ Quantitative Comparison: Pratt vs. Warren

### [1] Truss Design and Sketches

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

### Additional Calculations: 
### [2]


<img src="{{ '/assets/images/Static%20conditions' | relative_url }}" alt="Static conditions" style="display: block; width: 100%; max-width: 850px; height: auto; margin: 12px auto;">

### [3] Loads and Free-Body Diagrams

<img src="{{ '/assets/images/Loads1' | relative_url }}" alt="Load calculations" style="display: block; width: 100%; max-width: 850px; height: auto; margin: 12px auto;">

<img src="{{ '/assets/images/Rxn1' | relative_url }}" alt="Reaction calculations and free-body diagram" style="display: block; width: 100%; max-width: 850px; height: auto; margin: 12px auto;">


### [4] Member Forces


| Member | Length (m) | Axial force (kN) | Tension / compression |
|---|---:|---:|---|
| [Member ID] | — | — | — |

### [5] Material and Member Dimensions


| Member / group | Material | Section dimensions | Area | Second moment of area |
|---|---|---|---|---|
| [ID] | — | — | — | — |

### [7] Factor of Safety

| Member / group | Governing failure mode | Factor of safety |
|---|---|---:|
| [ID] | — | — |

### [8] Deflection

### [9] Weight Optimization

| Iteration | Total truss mass (kg) | Minimum factor of safety | Maximum deflection (mm) |
|---|---:|---:|---:|
| [ID] | — | — | — |

## ★ Final Design and Conclusion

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

[1] For adding tables into GitHub: https://www.tablesgenerator.com/markdown_tables?utm_source=chatgpt.com
  
[2] Fall Creek Bridge Info: https://www.bridgehunter.com/bridges/83894
