---
layout: project
title: Torque Wrench Analysis and Design
description: Engineering Materials Class Project
technologies: [Ansys]
image: /assets/images/fmd.jpeg
---

Collaborated with: Lea Seow

This project focuses on designing a non-ratcheting, horizontally indicating 3/8-inch torque wrench rated for 600 in-lbf. The handle must deflect at least 1 inch while maintaining safety factors of 2 for strength, 2 for fracture, and 1.5 for fatigue. Weight, cost, machinability, recyclability, and corrosion resistance were also considered.

## 1 The Baseline Design

### 1.1 Results

#### a. Hand Calculations

The baseline design used an M42 steel handle that was 16 inches long, 0.50 inches wide, and 0.45 inches thick. At 600 in-lbf, the equivalent end load was 37.5 lbf. The hand calculations resulted in a maximum normal stress of 35.56 ksi and a deflection of 0.421 inches. The strength, fracture, and fatigue safety factors were 10.41, 1.06, and 4.22, respectively. Although the design passed the strength and fatigue requirements, it failed the deflection and fracture requirements. Its estimated weight was 1.04 pounds, and its raw material cost was $6.26.

![Baseline hand calculations](https://hb497-byte.github.io/fa25-portfolio-hb497-byte/assets/images/baseline_calc.heic)

[Include baseline MATLAB code and output.]

#### b. FEM Calculations

The baseline design was also modeled in ANSYS. The FEM analysis resulted in a maximum normal stress of 98.83 ksi and a load-point deflection of 0.468 inches.

**Normal Stress**

![Baseline normal stress](https://hb497-byte.github.io/fa25-portfolio-hb497-byte/assets/images/baseline_stress.png)

**Directional Deformation**

![Baseline directional deformation](https://hb497-byte.github.io/fa25-portfolio-hb497-byte/assets/images/baseline_deform.png)

### 1.2 Questions

#### a. Comparison of Maximum Normal Stress

The baseline design was also modeled in ANSYS. The FEM analysis resulted in a maximum normal stress of 98.83 ksi, while the hand calculations predicted a stress of 35.56 ksi. The FEM stress was much higher than the hand-calculated stress. The maximum FEM stress occurred near the drive connection, where the geometry caused a local stress concentration. The hand calculations modeled the handle as a uniform cantilever beam and did not account for this three-dimensional connection.

#### b. Comparison of Displacement

The FEM analysis resulted in a load-point deflection of 0.468 inches. The hand calculations predicted a deflection of 0.421 inches. The FEM deflection was approximately 11% higher than the hand-calculated value, showing reasonable agreement between the two methods.

---

## 2 Your Design

### 2.1 Results

#### a. CAD Model

MATLAB was used to compare Ti-6Al-4V, 7075-T6 aluminum, and AISI 4340 steel. The revised handle remained 16 inches long but had a width of 0.45 inches and a thickness of 0.40 inches. For each material, MATLAB calculated the stress, deflection, strength safety factor, fracture safety factor, fatigue safety factor, weight, and cost. These results were then checked against the project requirements. The improved torque wrench had a 17-inch overall length and a 16-inch effective loading distance. The handle had a width of 0.45 inches and a thickness of 0.40 inches. The square drive measured approximately 0.38 inches by 0.38 inches and was positioned 1 inch from the end of the handle. A 0.01-inch fillet was added at the connection between the drive and the handle to reduce the sharp corner and lower the local stress concentration.

![Improved CAD model](https://hb497-byte.github.io/fa25-portfolio-hb497-byte/assets/images/dim4.png)

**Handle Dimensions**

![Handle length and width](https://hb497-byte.github.io/fa25-portfolio-hb497-byte/assets/images/dim3.png)

![Handle thickness](https://hb497-byte.github.io/fa25-portfolio-hb497-byte/assets/images/dim1.webp)

**Drive Dimensions**

![Drive dimensions, location, and lower extrusion](https://hb497-byte.github.io/fa25-portfolio-hb497-byte/assets/images/dim5.png)

![Upper drive extrusion](https://hb497-byte.github.io/fa25-portfolio-hb497-byte/assets/images/dim2.png)

**Fillet**

![Fillet radius](https://hb497-byte.github.io/fa25-portfolio-hb497-byte/assets/images/dim6.png)

#### b. Material Selection and Mechanical Properties

7075-T6 produced a deflection of 2.13 inches but failed the strength, fracture, and fatigue requirements. AISI 4340 passed the strength and fatigue requirements but failed the deflection and fracture requirements. Ti-6Al-4V was selected because it was the only material that passed every requirement. The values used were a Young’s modulus of 16.1 Msi, yield strength of 148 ksi, fracture toughness of 74.6 ksi√in, and fatigue strength of 88.9 ksi.

#### c. Loads and Boundary Conditions

[Describe the displacement constraint applied to the upper 0.40 inches of the drive.]

![Displacement boundary condition](https://hb497-byte.github.io/fa25-portfolio-hb497-byte/assets/images/displace.webp)

[Describe the 37.5 lbf force applied in the Z direction at the free end of the handle.]

![Applied force](https://hb497-byte.github.io/fa25-portfolio-hb497-byte/assets/images/force.png)

#### d. FEM Normal Stress Contour

![Improved normal stress](https://hb497-byte.github.io/fa25-portfolio-hb497-byte/assets/images/improved_stress.png)

[Describe the normal stress distribution and stress concentration near the drive.]

#### e. FEM Results Summary

**Directional Deformation**

![Directional deformation](https://hb497-byte.github.io/fa25-portfolio-hb497-byte/assets/images/improved_deform.png)

**Equivalent (von Mises) Stress**

![Stress concentration close-up](https://hb497-byte.github.io/fa25-portfolio-hb497-byte/assets/images/closeup_stress.png)

The Ti-6Al-4V design produced a maximum normal stress of 50.0 ksi and a deflection of 1.33 inches. Its strength, fracture, and fatigue safety factors were 2.96, 3.76, and 1.78, respectively. Therefore, it passed all four mechanical requirements. The estimated weight was 0.46 pounds, and the raw material cost was $5.71. Compared with the baseline design, the proposed design was lighter, provided more deflection, and had a higher fracture safety factor. The improved design was modeled in ANSYS with the drive region constrained and a 37.5-lbf force applied at the opposite end. The FEM analysis resulted in a maximum normal stress of 351.88 ksi and a load-point deflection of 1.416 inches. The analytical calculations predicted a stress of 50.0 ksi and a deflection of 1.33 inches. The FEM deflection was approximately 6% higher than the analytical result, showing reasonable agreement. However, the FEM stress was much higher than the analytical result. The maximum stress occurred at the connection between the square drive and the handle. This location produced a severe local stress concentration that was not included in the simplified beam calculations. The FEM stress also exceeded the 148-ksi yield strength of Ti-6Al-4V, indicating that the connection geometry would need to be revised.

#### f. Economic and Environmental Considerations

Ti-6Al-4V is more expensive per pound and more difficult to machine than the other materials considered. However, its low density reduced the total weight and raw material cost of the handle. The material is also recyclable and has strong resistance to fresh-water corrosion. Its machining cost and the energy needed to produce titanium would still need to be considered in a complete cost and environmental analysis.

### 2.2 Reflection

#### a. Additional Design Considerations

If this torque wrench were manufactured and sold, I would need to consider more than whether it meets the required safety factors. The wrench would need to be comfortable to hold and easy to read. The handle shape, grip material, overall length, and visibility of the indicator would all affect its usability. The design would also need to account for accidental overloading, repeated use, wear, corrosion, and possible damage from being dropped. Economically, I would need to consider machining, assembly, quality control, packaging, and transportation rather than only the raw material cost. Environmentally, I would consider the energy required to produce the material, machining waste, expected service life, and whether the components could be repaired or recycled.

#### b. Additional Knowledge and Skills

To fully design and manufacture the torque wrench, I would need more information about manufacturing methods, tolerances, connections, and calibration. The analytical model simplifies the handle as a cantilever beam, while an actual wrench has more complicated geometry and stress concentrations near the drive and handle connections. I would need a better understanding of how these features affect fatigue life and failure. I would also need to learn more about machining Ti-6Al-4V, selecting appropriate tolerances, designing the indicator and scale, and creating a repeatable calibration procedure. Additional knowledge about manufacturing costs, product safety standards, quality control, and testing would be necessary before the wrench could be sold.


#### c. Acquiring Knowledge and Skills

If my job depended on producing a safe and reliable design, I would not rely only on Google searches or AI responses. I would review engineering standards, material specifications, manufacturing handbooks, peer-reviewed papers, and technical information published by material suppliers. I would also speak with machinists, manufacturing engineers, materials engineers, and people experienced in designing or testing torque tools. Existing commercial torque wrenches could be examined to understand common design choices. Finally, I would build and test prototypes, compare the experimental results with the analytical and FEM predictions, and revise the design based on the test results.

#### d. Lifelong Learning

This project showed me that engineering problems involve more than the equations introduced in one class. Completing the initial calculations led to additional questions about materials, manufacturing, fatigue, fracture, cost, and user safety. Technology, design software, manufacturing processes, and engineering standards will continue to change throughout my career. Lifelong learning is therefore necessary for engineers to make responsible decisions and create safe designs. I plan to continue learning by asking questions, working with people from different engineering backgrounds, reading technical standards and research, and gaining experience through future projects. It is also important to recognize when I do not know enough about a subject and seek help from someone with more experience.
