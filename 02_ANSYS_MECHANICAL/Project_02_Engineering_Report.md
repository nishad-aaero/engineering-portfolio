# Static Structural Analysis of a Simplified Aircraft Landing Gear Attachment Bracket

**Engineering Project Report**

- **Prepared by:** Nishad Kumar Pokharel
- **Software:** CATIA V5 and ANSYS Mechanical 2026 R1
- **Project:** Engineering Portfolio — Project 02
- **Analysis Type:** Linear Static Structural Analysis
- **Material:** Generic Aluminum Alloy

---

# 1. Introduction

Aircraft landing gear attachment structures transfer loads from the landing gear assembly into the aircraft's supporting structure. These components must withstand mechanical loads while maintaining sufficient strength and stiffness.

This project investigates the structural response of a simplified landing gear attachment bracket using Finite Element Analysis (FEA).

The bracket was modelled in CATIA V5 and analysed using ANSYS Mechanical 2026 R1.

The project is intended for educational purposes and does not represent a certified aircraft component.

# 2. Project Objectives

The main objectives of this project are:

- Develop a three-dimensional bracket model using CATIA V5.
- Import the geometry into ANSYS Mechanical.
- Assign generic aluminum alloy material properties.
- Generate a finite element mesh.
- Apply appropriate supports and an external load.
- Evaluate von Mises stress and total deformation.
- Investigate mesh sensitivity.
- Verify force equilibrium.
- Calculate a preliminary yield-based safety factor.

# 3. CAD Model and Geometry

The bracket geometry was developed in CATIA V5 using the Part Design workbench.

The model consists of a rectangular base plate and a raised central support feature. Two mounting holes are incorporated into the base plate, while a larger transverse hole is positioned through the raised support to represent a simplified landing gear attachment point.

### 3.1 Main Geometric Features

| Feature | Dimension |
|---|---:|
| Base plate length | 120 mm |
| Base plate width | 50 mm |
| Base plate thickness | 12 mm |
| Raised support length | 30 mm |
| Raised support width | 50 mm |
| Raised support height | 40 mm |
| Base mounting holes | 2 × Ø10 mm |
| Central attachment hole | Ø16 mm |
| Support-base fillet | R4 mm |
| Upper support fillets | R2 mm |

### 3.2 Geometric Design

The two Ø10 mm mounting holes are positioned along the longitudinal centreline of the base plate, at 20 mm and 100 mm from the left end.

The Ø16 mm attachment hole passes transversely through the raised support. Its centre is positioned 15 mm from either vertical side and 20 mm from the top and bottom edges.

The completed geometry was exported from CATIA V5 in STEP format for finite element analysis in ANSYS Mechanical.

# 4. Material Properties

The bracket was assigned a generic Aluminum Alloy material in ANSYS Mechanical 2026 R1.

The material properties used in the simulation are listed below.

### 4.1 Material Properties

| Property | Assigned Value |
|---|---:|
| Material | Generic Aluminum Alloy |
| Density | 2770 kg/m³ |
| Young's Modulus | 71 GPa |
| Poisson's Ratio | 0.33 |
| Bulk Modulus | 69 GPa (approx.) |
| Tensile Yield Strength | 280 MPa |

### 4.2 Material Selection

Aluminum alloy was selected as an educational material assumption because of its relevance to lightweight structural engineering applications.

The material properties were entered or selected in the ANSYS Engineering Data environment.

**Note:** The selected material is identified only as a generic Aluminum Alloy. It should not be interpreted as a specific certified alloy or temper, such as 6061-T6. The values are approximate and are used solely for this educational analysis.

# 5. Boundary Conditions and Loading

The static structural analysis was performed in ANSYS Mechanical using fixed support constraints and an externally applied force.

### 5.1 Fixed Supports

Fixed Support boundary conditions were applied to the inner cylindrical surfaces of both Ø10 mm mounting holes.

These constraints restrict translational and rotational movement at the selected support regions.

### 5.2 Applied Force

A downward force of 5000 N was applied to the inner cylindrical surface of the Ø16 mm central attachment hole.

The force was defined using the global coordinate system:

| Component | Applied Force |
|---|---:|
| X | 0 N |
| Y | 0 N |
| Z | -5000 N |

The negative Z direction represents the downward loading direction.

### 5.3 Analysis Assumptions

The supports and loading conditions represent a simplified structural loading scenario.

The model assumes:
- Static loading.
- Linear elastic material behaviour.
- Idealized fixed mounting conditions.
- No explicit contact or pin-bearing interaction.
- No fatigue or dynamic loading effects.

These assumptions are intended for educational finite element analysis and do not represent actual aircraft landing gear installation conditions.

# 6. Finite Element Mesh

The bracket geometry was discretized into finite elements using the ANSYS Mechanical meshing system.

A global element size was defined, with additional local sizing controls applied to critical geometric regions.

### 6.1 Mesh Configuration

| Mesh Parameter | Element Size |
|---|---:|
| Global element size | 5 mm |
| Mounting hole local sizing | 1.5 mm |
| Central hole local sizing | 1.5 mm |
| Fillet local sizing | 2 mm |

Local mesh refinement was used around the mounting holes, central attachment hole and support fillets to improve the representation of stress gradients in these regions.

### 6.2 Final Mesh Statistics

| Parameter | Value |
|---|---:|
| Nodes | 121,906 |
| Elements | 85,566 |
| Global element size | 5 mm |

The final mesh was successfully generated and solved within the available ANSYS Student version limits.

### 6.3 Mesh Considerations

A finer mesh can improve the representation of geometric details and stress gradients. However, increasing mesh density also increases computational requirements.

The 5 mm global mesh was selected as the finest successfully solved configuration in this study. The mesh sensitivity of the stress results is discussed separately in Section 8.

### 6.4 Mesh Visualization

The following figure shows the final finite element mesh used for the 5 mm global mesh analysis.

![Finite element mesh of the bracket](../Images/mesh_5mm.png)

**Figure 1.** Finite element mesh of the simplified landing gear attachment bracket.


# 7. Results and Discussion

The static structural analysis was solved successfully using the 5 mm global mesh configuration.

The main results evaluated were total deformation and equivalent von Mises stress.

### 7.1 Total Deformation

The maximum total deformation obtained from the analysis was:

**Maximum Total Deformation: 0.018878 mm**

The deformation result indicates a small displacement of the bracket under the applied 5000 N load.

The deformation distribution was evaluated to understand the structural response of the bracket under the specified loading conditions.

### 7.2 Equivalent von Mises Stress

The maximum equivalent von Mises stress obtained was:

**Maximum von Mises Stress: 84.194 MPa**

The highest stress concentrations were observed around the edges of the two Ø10 mm mounting holes.

These regions experience localized stress concentrations due to the applied loading and support constraints.

### 7.3 Preliminary Yield-Based Safety Factor

The preliminary yield-based safety factor was calculated using:

SF = Yield Strength / Maximum von Mises Stress

SF = 280 / 84.194

**SF ≈ 3.33**

This value is preliminary because the maximum stress was sensitive to mesh size. It should not be treated as a validated design safety factor.


### 7.4 Simulation Result Visualizations

**Total Deformation**

![Total deformation contour](../Images/total_deformation_5mm.png)

**Figure 2.** Total deformation distribution obtained from the static structural analysis.

**Equivalent von Mises Stress**

![Equivalent von Mises stress contour](../Images/von_mises_stress_5mm.png)

**Figure 3.** Equivalent von Mises stress distribution obtained from the static structural analysis.


# 8. Mesh Sensitivity Study

A mesh sensitivity study was conducted by changing the global element size while keeping the local sizing controls unchanged.

The purpose was to investigate how mesh refinement affected the calculated deformation and equivalent von Mises stress.

### 8.1 Mesh Comparison

| Global Element Size | Nodes | Elements | Maximum Deformation (mm) | Maximum Stress (MPa) |
|---|---:|---:|---:|---:|
| 8 mm | 113088 | 79840 | 0.018870 | 89.596 |
| 6 mm | 118863 | 83653 | 0.018879 | 101.85 |
| 5 mm | 121906 | 85566 | 0.018878 | 84.194 |
| 4 mm | 128648 | 89903 | Not solved | Not available |

### 8.2 Discussion

The maximum deformation remained almost unchanged across the successfully solved mesh configurations.

However, the maximum equivalent von Mises stress varied noticeably as the global element size changed.

This indicates that the peak stress result had not achieved mesh convergence within the tested configurations.

A 4 mm global mesh was generated, but the analysis could not be solved because the available ANSYS Student version limits were exceeded.

Therefore, the 5 mm mesh was retained as the finest successfully solved configuration.

The stress results should be interpreted with caution, particularly because the maximum stress occurs near constrained mounting-hole surfaces.

# 9. Validation

A force-equilibrium check was performed to verify the reaction forces generated by the applied loading and support conditions.

### 9.1 Reaction Force Verification

The applied force was 5000 N in the negative Z direction.

The total reaction force obtained from the fixed supports was approximately 5000 N in the positive Z direction.

| Component | Reaction Force |
|---|---:|
| X | 4.0392 × 10⁻⁶ N |
| Y | -4.2128 × 10⁻⁷ N |
| Z | 5000 N |

The horizontal reaction components were negligible compared with the applied vertical load.

### 9.2 Validation Discussion

The reaction force results confirm that the model satisfies translational force equilibrium to numerical precision.

The deformation results were also consistent across the successfully solved mesh configurations.

However, stress convergence was not demonstrated. Further refinement and investigation of the mounting-hole support conditions would be required for stronger validation.

# 10. Conclusions

A simplified aircraft landing gear attachment bracket was designed in CATIA V5 and evaluated using static structural analysis in ANSYS Mechanical 2026 R1.

The analysis demonstrated the use of finite element modelling to investigate structural deformation and stress distribution under an applied mechanical load.

The main findings were:

- The maximum total deformation was 0.018878 mm.
- The maximum equivalent von Mises stress was 84.194 MPa for the 5 mm mesh.
- The highest stress concentrations occurred around the two base mounting holes.
- The preliminary yield-based safety factor was approximately 3.33.
- Force equilibrium was verified through the reaction force results.
- Deformation results were stable across the successfully solved mesh configurations.
- Maximum stress convergence was not established.

This project provided practical experience in CAD modelling, material assignment, finite element meshing, structural loading, result interpretation and basic numerical validation.

The analysis is an educational engineering study and should not be considered an aircraft component certification or a validated landing gear design.

# 11. Limitations and Future Improvements

Although the static structural analysis was completed successfully, several limitations were identified during the modelling and simulation process.

### 11.1 Limitations

- **Simplified Geometry:** The bracket represents an educational model rather than an actual aircraft landing gear attachment component.
- **Generic Material:** Generic Aluminum Alloy properties were used instead of verified properties for a specific aerospace-grade alloy and temper.
- **Idealized Supports:** Fixed supports were applied directly to the inner cylindrical surfaces of the mounting holes. This does not fully represent realistic pin, bolt or bearing interactions.
- **Linear Static Analysis:** The simulation considered static loading and linear elastic material behaviour. Dynamic, impact, fatigue and nonlinear effects were not investigated.
- **Mesh Sensitivity:** Maximum von Mises stress varied between the successfully solved mesh configurations. Stress convergence was therefore not established.
- **Simplified Loading:** A single 5000 N downward force was applied without modelling the complete landing gear assembly or realistic load transfer.

### 11.2 Future Improvements

Further development of this project could include:

- Modelling realistic bolt, pin or bearing connections.
- Investigating contact interactions between connected components.
- Performing additional mesh refinement and convergence studies.
- Evaluating different loading conditions and load directions.
- Conducting fatigue and modal analyses.
- Investigating alternative materials and geometric optimization.
- Comparing simulation results with analytical calculations or experimental testing.

These improvements would provide a more comprehensive understanding of the structural behaviour of the bracket.

---

**End of Report**
