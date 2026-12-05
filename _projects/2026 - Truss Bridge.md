---
layout: project
title: Pedestrian Truss Bridge Design and Optimization
description: Structural analysis and material optimization of a 12-meter steel pedestrian truss bridge spanning a gorge in Ithaca, NY.
technologies:
  - Structural Analysis
  - Google Sheets
  - Engineering Design
  - Material Optimization
featured: true
---

## Project Overview

This project was completed as part of ENGRD 2020: Statics and Mechanics of Solids at Cornell University. The objective was to design a lightweight pedestrian bridge that satisfies prescribed structural strength, stability, and serviceability requirements while minimizing material usage.

### Handwritten Engineering Calculations

[View Handwritten Calculations](../assets/images/ENGRD%202020%20STATICS%20%2819%29.pdf)

### Spreadsheet Analysis

[View Structural Analysis Spreadsheet](../assets/images/ENGRD%202020%20Bridge%20Portfolio%20Project.pdf)

## Design Requirements

The bridge was designed according to the following specifications:

- Bridge span: 12 m
- Truss height: 2.0–3.0 m
- Bridge width: 2.0 m
- Total pedestrian load: 30 kN
- Minimum factor of safety: 2.0
- Maximum vertical deflection: 25 mm
- Support conditions: Pin and roller

The bridge was modeled as two identical planar, pin-jointed trusses, with pedestrian loading distributed equally between them. Member self-weight was incorporated into the final design analysis.

## Conceptual Design and Truss Selection

Three alternative truss configurations were considered: a Warren truss, a Pratt truss, and a Bailey-inspired truss.

Each configuration was evaluated based on its geometry, number of members and joints, static determinacy, and total member length.

The Warren truss was ultimately selected because it required the fewest structural members and had the shortest total member length, providing the greatest initial potential for material savings.

![Truss Configuration Comparison](../assets/images/truss-comparison.png)

## Structural Analysis

The selected Warren truss consisted of nine joints and fifteen members, with an overall span of 12 meters and a height of 2.5 meters.

The total pedestrian load of 30 kN was distributed equally between the two longitudinal trusses, resulting in a distributed load of 1.25 kN/m per truss. This distributed load was converted into equivalent concentrated loads at the lower joints based on their respective tributary lengths.

![Truss Geometry and Loading](../assets/images/geometry-and-loading.png)

Using the equations of static equilibrium, the initial vertical support reactions were calculated to be 7.5 kN at each support.

The method of joints was subsequently used to determine the internal axial forces in each member. These forces were used to calculate the minimum required cross-sectional areas and moments of inertia based on yielding and Euler buckling criteria.

![Member Forces and Minimum Section Properties](../assets/images/member-forces.png)

## Material and Cross-Section Selection

ASTM A36 structural steel was selected for its strength, stiffness, and suitability for structural applications.

The material properties used throughout the analysis included:

- Yield strength: 250 MPa
- Ultimate tensile strength: 400 MPa
- Elastic modulus: 200 GPa
- Density: 7,860 kg/m³

Square hollow cross sections were selected to provide efficient material distribution and resistance to buckling.

A library of five cross sections was developed, with the corresponding cross-sectional areas and moments of inertia calculated for use throughout the design optimization process.

![Cross-Section Library](../assets/images/section-library.png)

## Iteration 1: Initial Design

The initial design utilized a uniform square hollow cross section measuring 50 mm × 50 mm with a wall thickness of 2 mm for all structural members.

This provided a baseline design against which subsequent material optimization efforts could be evaluated.

Each member was analyzed for axial stress, yielding, and, where applicable, Euler buckling. Vertical midspan deflection was calculated using the unit-load method of virtual work.

![Initial Design Analysis](../assets/images/iteration-1.png)

Although the initial design satisfied the preliminary structural requirements, the relatively high factors of safety indicated that substantial material savings were possible.

## Iteration 2: Cross-Section Optimization

The second design iteration focused on reducing structural mass by assigning individual cross sections based on the internal axial forces and minimum section properties of each member.

Smaller cross sections were generally assigned to tension members, while larger cross sections were retained for compression members to provide sufficient resistance to buckling.

![Optimized Design Analysis](../assets/images/iteration-2.png)

Through this optimization process, the structural mass per truss was reduced from approximately 133.89 kg to 81.87 kg.

## Final Design and Verification

Following cross-sectional optimization, the self-weight of each member was calculated using its cross-sectional area, length, and material density.

The additional loading was incorporated into the structural analysis through equivalent concentrated joint loads. Support reactions and internal member forces were recalculated to account for member self-weight.

The final design was evaluated for axial yielding, Euler buckling, and vertical deflection.

![Final Structural Verification](../assets/images/final-verification.png)

## Results and Design Comparison

The optimization process achieved an approximately 38.9% reduction in structural mass compared to the initial uniform cross-section design.

| Performance Metric | Initial Design | Final Design |
|---|---|---|
| Mass per Truss | 133.89 kg | 81.87 kg |
| Minimum Yielding Factor of Safety | 10.67 | 5.52 |
| Minimum Buckling Factor of Safety | 3.60 | 2.26 |
| Midspan Deflection | 2.15 mm | 3.68 mm |

The reported final analysis indicates that the optimized design satisfies the prescribed yielding, buckling, and midspan deflection requirements, subject to verification of the final loading calculations.

## Conclusion

This project demonstrated how structural analysis and iterative cross-sectional optimization can significantly reduce material usage while maintaining structural performance.

Through conceptual design evaluation, static equilibrium analysis, material selection, buckling analysis, and virtual work, the mass of the longitudinal trusses was reduced by approximately 38.9%.

The project provided practical experience in applying principles of statics and mechanics of solids to an engineering design problem while utilizing spreadsheet-based calculations to facilitate structural optimization.

The resulting design represents an idealized academic structural model rather than a construction-ready bridge.



