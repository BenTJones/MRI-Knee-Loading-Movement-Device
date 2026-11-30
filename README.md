
# Design and Development of an MRI-Compatible Knee Motion and Loading Device

**Imperial College London | Department of Bioengineering**  
Third-Year MEng Group Research Project | 2025–2026  
Supervisor: Dr Pete Lally

![Final prototype](images/device_prototype.png)

## Project Overview

Conventional knee MRI is typically performed under static,
unloaded conditions, limiting the assessment of load-dependent
joint biomechanics associated with conditions such as osteoarthritis.

This project investigated the development of a compact, passive,
MRI-compatible device capable of delivering controlled knee
flexion and compressive loading within a conventional closed-bore
3 T MRI scanner.

The device combines a patient-controlled angular positioning
mechanism with a resistance-band loading system, avoiding the
need for powered actuation or specialist scanner infrastructure.

## Key Results

| Metric | Result |
|---|---|
| Bench-tested flexion range | 0–117° |
| Reported in-bore flexion range | 0–74° |
| Predicted compressive loading range | 86–271 N |
| MRI phantom testing | No observable device-induced artefacts |
| Mean volunteer comfort | 8.9/10 |
| Mean perceived safety | 9.9/10 |

The loading range was estimated through extrapolation of
experimental force-displacement measurements. Further
validation under operational imaging conditions is required.

## Device Design

![CAD assembly](images/cad_design.png)

The device consists of two integrated mechanical subsystems:

- **Movement subsystem:** Discrete knee-angle adjustment
  using a patient-controlled rope and notch-lock mechanism.
- **Loading subsystem:** Resistance-band-actuated footplate
  providing adjustable compressive loading.

The prototype was manufactured using a combination of
FDM additive manufacturing and CNC-machined polymer components.

## Experimental Methods and Validation

- Literature review and engineering requirement definition
- CAD modelling and iterative prototype development
- Finite element analysis
- Experimental force-displacement characterisation
- Linear and quadratic regression
- Statistical model selection and repeatability analysis
- 3 T phantom MRI testing
- Healthy-volunteer usability testing

### Force-Displacement Characterisation

![Force-displacement results](images/force_displacement_graph.png)

Resistance-band configurations were experimentally characterised
to investigate stiffness, force output and measurement
repeatability.

### MRI Compatibility

![MRI testing](images/phantom_testing.png)

Preliminary phantom imaging was conducted in a 3 T MRI scanner
to assess observable device-induced imaging artefacts.

## My Contributions

My contributions to this collaborative project included:

- Literature review and investigation of existing imaging methods.
- Mechanical design and prototype development.
- Experimental characterisation and evaluation.
- Technical documentation and project coordination.

## Project Documentation

- [Full Engineering Report](docs/Technical_Report.pdf)
- [Project Brochure](docs/Project_Brochure.pdf)

## Limitations and Future Work

The device represents a research prototype rather than a
clinically validated medical device.

Further work includes direct validation of loading at the
intended imaging position, quantitative MRI artefact assessment,
improved positional stability and validation under operational
imaging conditions.

## Team and Acknowledgements

Developed by the ScansOperator student project team at
Imperial College London under the supervision of Dr Pete Lally.

Full team authorship is provided in the engineering report.

We acknowledge the support of the Department of Bioengineering,
Hammersmith Hospital MRI team and Imperial College Hackspace.
