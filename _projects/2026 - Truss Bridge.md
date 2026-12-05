---
layout: project
title: Pedestrian Truss Bridge Design and Optimization
description: Structural analysis and material optimization of a 12-meter steel truss pedestrian bridge to cross a gorge in Ithaca, NY.
technologies:
  - Structural Analysis
  - Google Sheets
  - Engineering Design
  - Material Optimization
featured: true
---

## Project Overview

This project was completed as part of ENGRD 2020: Statics and Mechanics of Solids. The objective was to design a lightweight pedestrian bridge that satisfies prescribed structural strength, stability, and serviceability requirements while minimizing material usage.

## Design Requirements



### Handwritten Engineering Calculations

[View Handwritten Calculations](../assets/images/ENGRD%202020%20STATICS%20%2819%29.pdf)

### Spreadsheet Analysis

[View Structural Analysis Spreadsheet](../assets/images/ENGRD%202020%20Bridge%20Portfolio%20Project.pdf)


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

The design process involved evaluating alternative truss configurations, determining internal member forces, selecting appropriate materials and cross-sectional dimensions, and optimizing the structure through multiple design iterations.

### Handwritten Engineering Calculations

[View Handwritten Calculations](../assets/images/ENGRD%202020%20STATICS%20%2819%29.pdf)

### Spreadsheet Analysis

[View Structural Analysis Spreadsheet](../assets/images/ENGRD%202020%20Bridge%20Portfolio%20Project.pdf)

## Design Requirements

The following design requirements were established for the pedestrian bridge:

| Design Parameter | Requirement |
|---|---|
| Bridge Span | 12 m |
| Truss Height | 2.0–3.0 m |
| Bridge Width | 2.0 m |
| Total Pedestrian Load | 30 kN |
| Minimum Factor of Safety | 2.0 |
| Maximum Vertical Deflection | 25 mm |
| Support Conditions | Pin and Roller |

The bridge was modeled as two identical longitudinal, planar, pin-jointed trusses, with pedestrian loading distributed equally between them. Member self-weight was considered during the final design verification.

## Conceptual Design and Truss Selection

Three alternative truss configurations were developed and evaluated: a Warren-like truss, a Pratt-like truss, and a Bailey-inspired truss.

Each configuration was evaluated based on its geometry, number of joints and members, static determinacy, and total member length in a spreadsheet and compared side by side. 



The Warren truss was selected because it required the fewest structural members and joints and had the shortest total member length. This provided a promising starting point for minimizing material usage and reducing construction complexity.

## Structural Analysis

The total pedestrian load of 30 kN was distributed equally between the two longitudinal trusses, resulting in a uniformly distributed load of 1.25 kN/m along each truss.

The distributed load was converted into equivalent concentrated loads at the lower joints based on their respective tributary lengths.

Using the equations of static equilibrium, the initial vertical support reactions were calculated to be 7.5 kN at each support.

The method of joints was then used to determine the internal axial forces in all 15 structural members. Structural symmetry was utilized to simplify the calculations.

The resulting member forces were classified as either tension or compression and used to establish minimum cross-sectional properties.

## Material Selection

ASTM A36 structural steel was selected due to its strength, stiffness, availability, and suitability for structural applications.

The following material properties were used throughout the analysis:

| Material Property | Value |
|---|---|
| Yield Strength | 250 MPa |
| Ultimate Tensile Strength | 400 MPa |
| Elastic Modulus | 200 GPa |
| Density | 7,860 kg/m³ |

Square hollow cross sections were selected to provide efficient material distribution and resistance to buckling in compression members.

Minimum cross-sectional areas were determined using axial stress and yielding criteria, while minimum moments of inertia were determined using Euler's buckling equation.

## Iteration 1: Initial Design

The initial design utilized a uniform square hollow cross section measuring 50 mm × 50 mm with a wall thickness of 2 mm for all structural members.

This established a baseline design against which subsequent optimization efforts could be evaluated.

Each member was evaluated for axial stress, yielding, and, where applicable, Euler buckling. Vertical midspan deflection was calculated using the unit-load method of virtual work.

The initial design produced the following results:

- Total mass per truss: 133.89 kg
- Minimum yielding factor of safety: 10.67
- Minimum buckling factor of safety: 3.60
- Midspan deflection: 2.15 mm

Although the initial design satisfied the preliminary structural requirements, the relatively high factors of safety indicated that significant material reductions were possible.

## Iteration 2: Cross-Section Optimization

A library of five square hollow cross sections was developed to optimize individual structural members based on their internal axial forces.

| Section | Outside Dimensions (mm) | Wall Thickness (mm) |
|---|---|---|
| S1 | 25 × 25 | 2 |
| S2 | 30 × 30 | 2 |
| S3 | 40 × 40 | 2 |
| S4 | 50 × 50 | 2 |
| S5 | 50 × 50 | 3 |

Rather than utilizing a uniform cross section throughout the structure, individual members were assigned sections based on their minimum required cross-sectional area and moment of inertia.

Tension members generally required smaller cross sections, while compression members required larger sections to maintain adequate resistance to buckling.

The optimized design reduced the total structural mass per truss to approximately 81.87 kg while maintaining acceptable preliminary factors of safety and deflection.

## Final Design and Verification

Following cross-sectional optimization, the self-weight of each structural member was calculated using its cross-sectional area, length, and material density.

Member self-weight was incorporated into the final structural analysis through equivalent joint loads. Support reactions and internal member forces were recalculated to account for the additional loading.

The final member assignments were:

| Section | Members |
|---|---|
| S1 | AB, BC, CD, DE, BF, CG, CH, DI |
| S2 | BG, DH |
| S3 | AF, FG, HI, EI |
| S4 | GH |

The final design was evaluated for axial yielding, Euler buckling, and vertical deflection using the updated internal member forces.

## Results and Design Comparison

The following table summarizes the calculated results from the initial and optimized designs, including the reported final verification results.

| Performance Metric | Initial Design | Final Design |
|---|---|---|
| Mass per Truss (kg) | 133.89 | 81.87 |
| Minimum Yielding Factor of Safety | 10.67 | 5.52 |
| Minimum Buckling Factor of Safety | 3.60 | 2.26 |
| Midspan Deflection (mm) | 2.15 | 3.68 |

The optimization process achieved:

- Approximately 38.9% reduction in structural mass.
- Approximately 52 kg of material savings per longitudinal truss.
- Calculated yielding and buckling factors of safety above the required minimum of 2.0.
- Calculated midspan deflection substantially below the allowable limit of 25 mm.

## Conclusion

The design process demonstrated how structural analysis and iterative cross-sectional optimization can significantly reduce material usage while maintaining structural performance.

By evaluating alternative truss configurations, calculating internal member forces, and selecting cross sections based on individual member demands, the mass of the longitudinal trusses was reduced by approximately 38.9%.

This project provided practical experience in structural mechanics, material selection, buckling analysis, virtual work, spreadsheet-based engineering calculations, and iterative design optimization.

The analysis represents an idealized academic truss design rather than a construction-ready bridge design.


