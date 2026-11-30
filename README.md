# Static Structural Analysis of a Gull-Wing Aircraft

Static structural analysis of a gull-wing aircraft, carried out in ANSYS Mechanical 2026 R1 Student.

- **Author:** Dhanraj Sharma — B.Tech Aerospace Engineering, Sandip University, Nashik (2023–2027), CGPA 8.0+

## Setup

- **Software:** ANSYS Mechanical 2026 R1 Student, Static Structural
- **Support:** Fixed Keel Support
- **Load:** Aerodynamic Lift Pressure
- **Mesh:** Element size 20.0 mm, Quad Dominant sheet method, Sweep

## Results

| Quantity | Value |
| --- | --- |
| Max total deformation | **2.998 mm**, at the wing tip |
| Average total deformation | 0.80186 mm |
| Max equivalent (von Mises) stress | **59.67 MPa**, at the wing root / fuselage junction |
| Average equivalent stress | 3.8619 MPa |

## Images

### Mesh

![ANSYS mesh, element size 20.0 mm](images/ansys-mesh.png)

### Total deformation

![Total deformation, max 2.998 mm at the wing tip](images/ansys-total-deformation.png)

### Equivalent (von Mises) stress

![Equivalent stress, max 59.67 MPa at the wing root / fuselage junction](images/ansys-equivalent-stress.png)

### Geometry — SolidWorks "wing part 1"

![SolidWorks model, wing part 1](images/solidworks-wing-part-1.png)

## Note

The geometry for this analysis is SolidWorks "wing part 1". It is a separate part from the morphing wing project ("morphing Part1") — the results above apply only to this gull-wing analysis and must not be transferred to the morphing wing.
