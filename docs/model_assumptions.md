\# Model Assumptions



\## Purpose of This Document



This document summarizes the main modelling assumptions used in the simplified alkaline-electrolyzer-inspired CFD model.



The purpose is to clearly separate what the model represents from what it does not represent.



\## Overall Modelling Approach



The model represents an alkaline-electrolyzer-inspired channel using a simplified 2D CFD domain.



The aim is not to reproduce a full industrial electrolyzer. The aim is to build a controlled Fluent workflow for studying:



\* liquid flow

\* hydrogen generation

\* hydrogen transport

\* heat transfer

\* gas-liquid multiphase behaviour

\* velocity sensitivity

\* source-term verification



\## Geometry Assumptions



The geometry is simplified as a straight 2D channel.



| Quantity              | Assumption                                             |

| --------------------- | ------------------------------------------------------ |

| Channel length        | 0.1 m                                                  |

| Channel height        | 0.002 m                                                |

| Dimensionality        | 2D                                                     |

| Cathode               | represented by lower wall / cathode-side source region |

| Anode                 | not explicitly modelled                                |

| Separator / diaphragm | not included                                           |

| Porous electrodes     | not included                                           |

| Manifolds             | not included                                           |



This geometry was selected to keep the problem simple, controlled, and suitable for verification.



\## Flow Assumptions



The liquid flow is treated as laminar.



| Quantity       | Assumption                                       |

| -------------- | ------------------------------------------------ |

| Flow regime    | laminar                                          |

| Inlet velocity | prescribed                                       |

| Outlet         | pressure outlet                                  |

| Wall condition | no slip                                          |

| Gravity        | used only where required by the multiphase setup |

| Turbulence     | not included                                     |



The simplified channel is intended for controlled transport analysis, not for reproducing complex stack-scale circulation.



\## Species and Hydrogen Source Assumptions



Hydrogen generation is represented using a Faraday-law-based source term.



| Quantity                  | Assumption                             |

| ------------------------- | -------------------------------------- |

| Current density           | imposed parameter                      |

| Hydrogen source           | prescribed from Faraday-law production |

| Source location           | cathode wall or near-cathode region    |

| Electrochemical potential | not solved                             |

| Butler-Volmer kinetics    | not included                           |

| Oxygen-side reaction      | not explicitly modelled                |



For the corrected Level 4C multiphase model, the hydrogen source is applied in near-cathode cells using a compiled Fluent C UDF.



The source magnitude for the base Level 4C case is:



| Quantity                   | Symbol |           Value |

| -------------------------- | -----: | --------------: |

| Current density            |      i |       2000 A/m² |

| H2 wall flux               |   j\_H₂ | 2.09e-5 kg/m²/s |

| Effective source thickness |    δ\_s |          1e-4 m |

| Volumetric source          |   S\_H₂ |   0.209 kg/m³/s |

| Expected H2 mass flow      |   ṁ\_H₂ |    2.09e-6 kg/s |



\## Thermal Assumptions



The thermal model solves the energy equation with a prescribed cathode heat flux.



| Quantity                   | Assumption                            |

| -------------------------- | ------------------------------------- |

| Inlet temperature          | prescribed                            |

| Cathode heat input         | prescribed heat flux                  |

| Top wall                   | adiabatic                             |

| Heat generation            | represented through imposed heat flux |

| Electrochemical heat split | not modelled                          |

| External heat losses       | not modelled                          |



The heat flux is used to study thermal sensitivity rather than to represent a fully resolved electrochemical heat-generation model.



\## Multiphase Assumptions



The corrected Level 4C model uses Fluent’s Mixture multiphase model.



| Quantity                       | Assumption       |

| ------------------------------ | ---------------- |

| Primary phase                  | liquid surrogate |

| Secondary phase                | hydrogen gas     |

| Interface type                 | dispersed        |

| Slip velocity                  | enabled          |

| Drag model                     | Schiller-Naumann |

| Slip model                     | Manninen         |

| Bubble diameter                | fixed at 1e-5 m  |

| Population balance             | not included     |

| Bubble detachment              | not included     |

| Bubble coalescence and breakup | not included     |



The multiphase model is used to estimate gas-volume-fraction trends. It is not calibrated for exact gas holdup prediction.



\## Mesh Assumptions



The model uses structured or mapped quadrilateral-style meshes.



For the corrected Level 4C model:



| Quantity                            | Value |

| ----------------------------------- | ----: |

| Nodes                               | 16605 |

| Elements                            | 16320 |

| Lengthwise divisions                |   200 |

| Heightwise divisions                |    80 |

| Approximate wall-normal cell height | 25 µm |



The near-cathode UDF source thickness is 0.1 mm, which corresponds to approximately four wall-normal cells.



\## Solver Assumptions



The corrected multiphase model used steady-state Fluent settings.



| Setting                        | Assumption         |

| ------------------------------ | ------------------ |

| Solver type                    | pressure-based     |

| Pressure-velocity coupling     | SIMPLE             |

| Pressure interpolation         | PRESTO!            |

| Momentum discretization        | First Order Upwind |

| Volume fraction discretization | First Order Upwind |

| Energy discretization          | First Order Upwind |

| Time formulation               | steady-state       |



First-order schemes were used for robustness in the simplified multiphase model.



\## Verification Assumptions



The model was checked using internal consistency tests.



Verification checks included:



\* analytical pressure-drop comparison

\* hydrogen mass-balance comparison

\* heat-input balance

\* mesh sensitivity

\* velocity sensitivity

\* UDF source mass-balance verification



These checks confirm that the model setup behaves consistently. They do not constitute experimental validation.



\## Interpretation Assumptions



The results should be interpreted as trend-based engineering insight.



Correct interpretation:



\* higher velocity improves hydrogen removal

\* higher velocity improves heat removal

\* higher current density increases hydrogen production

\* higher heat flux increases outlet and maximum temperature

\* UDF source implementation is mass-balance consistent



Incorrect interpretation:



\* the model predicts exact industrial electrolyzer performance

\* the gas volume fraction is experimentally validated

\* the model includes complete electrochemistry

\* the model includes calibrated bubble physics

\* the model is ready for stack design



\## Summary



The model assumptions were chosen to create a controlled, explainable CFD workflow.



The project demonstrates how simplified physics, source-term implementation, internal verification, and sensitivity analysis can be combined to study electrolyzer-relevant transport behaviour in ANSYS Fluent.



