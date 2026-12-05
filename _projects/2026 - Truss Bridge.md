---
title: ENGRD 2020 - Pedestrian Truss Bridge Design and Optimization
description: Structural analysis and material optimization of a 12-meter steel pedestrian truss bridge spanning a gorge in Ithaca, NY.
technologies:
  - Structural Analysis
  - Google Sheets
  - Engineering Design
  - Material Optimization
featured: true
image: /assets/images/Final Member Sizing Guide.png
imagealt: Optimized Warren truss bridge and member sizing guide
---

## Project Overview

This project was completed as part of ENGRD 2020: Statics and Mechanics of Solids. The purpose was to design a lightweight pedestrian bridge that satisfies prescribed structural strength, stability, and serviceability requirements while minimizing material usage.

<div style="display:flex; flex-wrap:wrap; gap:12px; margin:25px 0;">

  <div style="flex:1; min-width:140px; background:#f3f4f6; border-top:4px solid #B31B1B; padding:18px; color:#222;">
    <strong style="font-size:28px;">38.9%</strong><br>
    Mass Reduction
  </div>

  <div style="flex:1; min-width:140px; background:#f3f4f6; border-top:4px solid #B31B1B; padding:18px; color:#222;">
    <strong style="font-size:28px;">2.26</strong><br>
    Minimum Factor of Safety
  </div>

  <div style="flex:1; min-width:140px; background:#f3f4f6; border-top:4px solid #B31B1B; padding:18px; color:#222;">
    <strong style="font-size:28px;">3.68 mm</strong><br>
    Midspan Deflection
  </div>

</div>

### Handwritten Engineering Calculations
The entirety of this bridge was designed step by step in the document below. Explanations and implications of work was included in the GitHub for readability. Please refer to this document for more specifics. 

[View Handwritten Calculations](https://github.com/tylerb873/portfolio/blob/main/assets/images/ENGRD%202020%20STATICS%20(19).pdf)

### Spreadsheet Analysis

[View Structural Analysis Spreadsheet](https://github.com/tylerb873/portfolio/blob/main/assets/images/ENGRD%202020%20Bridge%20Portfolio%20Project%20Complete%20Spreadsheet.pdf)

## Design Requirements

The bridge was designed according to the following specifications:

- Bridge span: 12 m
- Truss height: 2.0–3.0 m
- Bridge width: 2.0 m
- Total pedestrian load: 30 kN
- Minimum factor of safety: 2.0
- Maximum vertical deflection: 25 mm
- Support conditions: Pin and roller

The bridge was modeled as two identical longitudinal, planar, pin-jointed trusses, with pedestrian loading distributed equally between them.

## Conceptual Design and Truss Selection

Three alternative truss configurations were considered: a Warren-like truss, a Pratt-like truss, and a Bailey-inspired truss (Modern Structures shout out).

Each configuration was evaluated based on its geometry, number of members and joints, static determinacy, and total member length.

![Truss Configuration Comparison]({{ '/assets/images/Truss-comparison.png' | relative_url }})

The Warren truss was ultimately selected because it required the fewest structural members and joints and had the shortest total member length. This provided a promising starting point for minimizing material usage and calculation complexity.

## Structural Analysis

The selected Warren truss (design #1) consisted of nine joints and fifteen members, with an overall span of 12 meters and a height of 2.5 meters.

The total pedestrian load of 30 kN was distributed equally between the two longitudinal trusses, resulting in a distributed load of 1.25 kN/m per truss. This distributed load was converted into equivalent concentrated loads based on the tributary length associated with each joint.

![Truss Geometry and Joint Loading](https://raw.githubusercontent.com/tylerb873/portfolio/main/assets/images/Truss%20Geometry%20and%20Joint%20Loading.png)

Using the equations of static equilibrium, the initial vertical support reactions were calculated to be 7.5 kN at each support.

The method of joints was subsequently used to determine the internal axial forces in each member. These forces were used to calculate the minimum required cross-sectional areas and moments of inertia based on yielding and Euler buckling criteria.

## Material and Cross-Section Selection

ASTM A36 structural steel was selected for its strength, stiffness, and suitability for structural applications along with being the foundation for much of the work we did in class. The material properties for this steel were obtained directly from the material properties table in the course textbook and used consistently throughout the structural analysis.

The following material properties were used throughout the analysis:

- Yield strength: 250 MPa
- Ultimate tensile strength: 400 MPa
- Elastic modulus: 200 GPa
- Density: 7,860 kg/m^3

Square hollow cross sections were selected to provide efficient material distribution and resistance to buckling.

A library of five cross sections was developed, with corresponding cross-sectional areas, moments of inertia, and masses per unit length calculated for use throughout the design process.

![Cross-Section Library](https://raw.githubusercontent.com/tylerb873/portfolio/main/assets/images/Cross-section%20library.png)

## Iteration 1: Initial Design

The initial design utilized a uniform square hollow cross section measuring 50 mm x 50 mm with a wall thickness of 2 mm for all structural members.

This provided a baseline design against which subsequent optimization efforts could be evaluated.

Each member was analyzed for axial stress, yielding, and, where applicable, Euler buckling. Vertical midspan deflection was calculated using the unit-load method of virtual work.

![Initial Design Analysis](https://raw.githubusercontent.com/tylerb873/portfolio/main/assets/images/Iteration%201.png)

Although the initial design satisfied the preliminary structural requirements, the relatively high factors of safety indicated that substantial material savings were possible.

## Iteration 2: Cross-Section Optimization

The second design iteration focused on reducing structural mass by assigning individual cross sections based on the internal axial forces and minimum required section properties of each member.

Smaller cross sections were generally assigned to tension members, while larger cross sections were retained for compression members to provide sufficient resistance to buckling.

![Optimized Design Analysis](https://raw.githubusercontent.com/tylerb873/portfolio/main/assets/images/Iteration%202%20%28final%29.png)

Through this optimization process, the structural mass per truss was reduced from approximately 133.89 kg to 81.87 kg.

## Final Design and Verification

Following cross-sectional optimization, the self-weight of each structural member was calculated using its cross-sectional area, length, and material density.

The final analysis was developed to account for the additional loading associated with member self-weight. Support reactions and internal member forces were recalculated, and the structure was evaluated for axial yielding, Euler buckling, and vertical deflection.

Additional unit-load analyses were performed to investigate vertical deflection at other joints throughout the structure.

## Results and Design Comparison

The optimization process achieved an approximately 38.9% reduction in structural mass compared to the initial uniform cross-section design.

![Final Structural Analysis](https://raw.githubusercontent.com/tylerb873/portfolio/main/assets/images/Final.png)

| Performance Metric | Initial Design | Final Design |
|---|---|---|
| Mass per Truss | 133.89 kg | 81.87 kg |
| Minimum Yielding Factor of Safety | 10.67 | 5.52 |
| Minimum Buckling Factor of Safety | 3.60 | 2.26 |
| Midspan Deflection | 2.15 mm | 3.68 mm |


The reported final analysis indicates that significant material savings can be achieved while comfortably maintaining the prescribed yielding, buckling, and midspan deflection requirements.

## Final Drawings and Member Sizing

Following the structural analysis and cross-sectional optimization, a member sizing guide and final dimensioned drawings were developed to document the proposed bridge design.

### Final Member Sizing Guide

The final member sizing guide identifies the selected cross-sectional dimensions for each structural member based on the results of the optimization process.

![Final Member Sizing Guide](https://raw.githubusercontent.com/tylerb873/portfolio/main/assets/images/Final%20Member%20Sizing%20Guide.png)

### Final Design - Cross Section and Elevation

The final dimensioned drawings illustrate the cross section and elevation of the proposed truss bridge:

[View Final Dimensioned Drawings (PDF)](https://github.com/tylerb873/portfolio/blob/main/assets/images/Final%20Design%20-%20Elevation%20and%20Cross-Section.pdf)

## Conclusion

The optimized Warren truss provides a lightweight and efficient solution to the proposed pedestrian bridge design. Through strategic member sizing, the structural mass was reduced by approximately 38.9%. The final design demonstrates an solid balance between structural strength, stability, and material efficiency.
