# Little Blazer Engine

This this repo documents the Purdue MFET 1603 final project, through the progressive CAD design and assembly of a small internal-combustion engine. The project developed individual components, weekly sub-assemblies, and a fully constrained top-level assembly (TLA) in Siemens NX, using the provided Technical Data Packages (TDPs) and Teamcenter product-data-management workflow.

![Little Blazer Engine](attachments/LBE-GIF.gif)

## Project structure

The engine was built incrementally over the project schedule. Work progressed from the base and crankshaft assemblies through the piston and rod, valve, and fuel-container assemblies, ending with the flywheel and completed TLA. Each completed sub-assembly was added to the TLA to maintain a clear record of progress and a functioning engine mechanism.

![TLA hierarchy chart](attachments/hierarchy-chart.png)

## Design and modeling expectations

- The **Model-MFET** template and metric millimeter units were used for parts and assemblies.
- The provided TDPs were followed for geometry, design intent, materials, colors, and annotations.
- Sketches were fully defined, features were clearly renamed in the Part Navigator, and appropriate NX features such as Hole Feature were used where applicable.
- User expressions were included to capture the design intent of each component.
- Components were assigned appropriate materials and distinct colors.
- The required 3D annotations were added for the specified views when called for by the project rubric.

## Assembly and data management

- All parts, sub-assemblies, and the TLA were stored in **Teamcenter**.
- The prescribed project naming conventions were used, and the correct instructor-provided parts were referenced without creating copies or revisions.
- Assembly contents were populated with the correct next-level components, and current work was uploaded whenever work stopped.
- Assembly constraints were applied to preserve the intended degrees of freedom. Rotating the flywheel produced the expected piston and valve motion.
- Each finished weekly sub-assembly was added to the TLA, and the complete assembly was maintained as the project advanced.

The repository includes project reference attachments and a gallery. Detailed part requirements, naming rules, instructor-part identifiers, and submission procedures were defined in the course TDP and Teamcenter instructions.
