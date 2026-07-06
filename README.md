\# Simplified CFD Modelling of an Alkaline-Electrolyzer-Inspired Channel



Status: Working draft — not final public version.



\## Project Overview



This project presents a simplified ANSYS Fluent CFD model of liquid flow, hydrogen source transport, and heat transfer in an alkaline-electrolyzer-inspired channel. The goal was to build a controlled, physically meaningful CFD workflow rather than a full industrial electrolyzer model.



The model includes laminar liquid-channel flow, Faraday-law-based hydrogen generation at a cathode wall, liquid-background species transport, heat transfer, and current-density / heat-flux sensitivity studies.



\## Model Scope



\## Model Scope



Included physics:



\* 2D liquid-channel flow

\* Laminar flow

\* Hydrogen generation through a cathode-side source term

\* Liquid-background hydrogen transport

\* Energy equation and cathode heat flux

\* Current-density and heat-flux sensitivity study

\* Mesh and velocity sensitivity studies

\* Simplified Mixture multiphase model

\* Hydrogen gas as a secondary phase

\* Near-cathode hydrogen generation using a compiled Fluent C UDF

\* Velocity sensitivity of hydrogen gas holdup and temperature



Not included:



\* Full electrochemical potential solution

\* Butler-Volmer electrochemical kinetics

\* Porous electrodes

\* Separator or diaphragm transport

\* Population-balance bubble dynamics

\* Experimentally calibrated bubble-size distribution

\* Bubble detachment physics

\* Full industrial pressurized electrolyzer-stack geometry

\* Experimental validation



\## Geometry and Mesh



\- Channel length: 0.1 m

\- Channel height: 0.002 m

\- Mesh: 4140 quadrilateral cells

\- Boundaries: inlet, outlet, top wall, cathode wall, fluid domain



\## Verification Summary



The model was internally verified using analytical and balance-based checks:



| Check | Expected / analytical | Fluent result | Difference |

|---|---:|---:|---:|

| Pressure drop | 3.009 Pa | 3.057 Pa | 1.6% |

| H2 at 1000 A/m2 | 1.045e-6 kg/s | 1.055e-6 kg/s | 1.0% |

| H2 at 2000 A/m2 | 2.09e-6 kg/s | 2.12e-6 kg/s | 1.4% |

| H2 at 4000 A/m2 | 4.18e-6 kg/s | 4.28e-6 kg/s | 2.4% |

| Heat input at 500 W/m2 | 50 W | 50.24 W | 0.5% |

| Heat input at 1000 W/m2 | 100 W | 100.49 W | 0.5% |

| Heat input at 2000 W/m2 | 200 W | 201.02 W | 0.5% |



\## Sensitivity Study



| Case | Current density A/m2 | H2 flux kg/m2/s | Heat flux W/m2 | Outlet H2 mass fraction | Outlet temp K | Max temp K |

|---|---:|---:|---:|---:|---:|---:|

| S4\_i1000\_q500  | 1000 | 1.045e-5 | 500 | 5.285831e-05 | 353.7859 | 354.3264 |

| S4\_i2000\_q1000 | 2000 | 2.09e-5 | 1000 | 0.0001061689 | 354.4256 | 355.5084 |

| S4\_i4000\_q2000 | 4000 | 4.18e-5 | 2000 | 0.000214199  | 355.7151 | 357.8887 |



\## Additional Sensitivity Studies



\### Mesh Sensitivity



A mesh sensitivity check was performed using the same coupled reference case on coarse and fine meshes.



| Mesh | Elements | Nodes | Pressure drop Pa | Outlet H2 mass fraction | Outlet temp K | Max temp K | Cathode heat W |

|---|---:|---:|---:|---:|---:|---:|---:|

| Coarse | 2300 | 2436 | 5.072808 | 0.0001054449 | 354.4222 | 355.5038 | 100.4949 |

| Fine   | 8480 | 8733 | 5.170307 | 0.0001051468 | 354.4215 | 355.5435 | 100.4953 |



The main species and thermal outputs changed only slightly between coarse and fine meshes. Pressure drop changed by approximately 1.9%, which was acceptable for this simplified portfolio-level model.



\### Velocity Sensitivity



A velocity sensitivity study was performed on the fine mesh by varying inlet velocity while keeping the hydrogen source and cathode heat flux constant.



| Case | Inlet velocity m/s | Pressure drop Pa | Outlet mass flow kg/s | Outlet H2 mass fraction | Outlet temp K | Max temp K |

|---|---:|---:|---:|---:|---:|---:|

| V1\_low  | 0.005 | 3.564556 | -0.00998409 | 0.0002100653 | 355.6191 | 356.7445 |

| V2\_base | 0.010 | 5.170307 | -0.01996609 | 0.0001051468 | 354.4215 | 355.5435 |

| V3\_high | 0.020 | 8.487244 | -0.03993009 | 5.267894e-05 | 353.8224 | 354.9003 |



Increasing inlet velocity increased pressure drop and outlet mass flow. It reduced outlet H2 mass fraction because the same hydrogen source was diluted into a larger liquid mass flow. It also reduced outlet and maximum temperature because the same heat input was carried away by more liquid.



\## Extended Level 4C: Corrected Multiphase UDF Model



A corrected multiphase extension was developed using Fluent’s Mixture model with a liquid primary phase and hydrogen secondary phase. Hydrogen generation was implemented using a compiled C UDF applied as a phase-2 mass source in near-cathode cells.



This corrected single-zone approach avoided the artificial mini-channel behaviour observed in an earlier two-zone source-layer attempt. In the earlier approach, the source layer behaved like a separate gas-generating mini-channel and produced unrealistic local hydrogen saturation. The model was therefore rebuilt as one continuous fluid domain with a near-cathode UDF source.



The hydrogen source magnitude was based on Faraday-law production at a current density of 2000 A/m2:



| Quantity                     |           Value |

| ---------------------------- | --------------: |

| H2 wall flux                 | 2.09e-5 kg/m2/s |

| Effective source thickness   |          1e-4 m |

| Volumetric H2 source         |   0.209 kg/m3/s |

| Expected H2 outlet mass flow |    2.09e-6 kg/s |



The UDF source implementation was checked using outlet phase-2 mass flow. The Fluent outlet H2 mass flow matched the expected Faraday-based production rate of 2.09e-6 kg/s.



\### Corrected UDF Multiphase Velocity Sensitivity



| Inlet velocity m/s | Outlet H2 volume fraction | Outlet mixture temp K | Max mixture temp K | H2 mass balance               | Convergence status                       |

| -----------------: | ------------------------: | --------------------: | -----------------: | ----------------------------- | ---------------------------------------- |

|               0.01 |                0.32080607 |             359.81573 |          368.62711 | matched expected 2.09e-6 kg/s | converged                                |

|               0.02 |                 0.2493994 |              356.7907 |           364.4078 | source unchanged              | converged                                |

|               0.05 |                0.15856026 |              354.6938 |           360.4244 | matched expected 2.09e-6 kg/s | continuity oscillatory; trend point only |



The corrected single-zone UDF model showed a physically consistent velocity trend. Increasing electrolyte inlet velocity reduced the outlet hydrogen volume fraction and reduced both outlet and maximum temperatures. This indicates improved gas removal and heat removal at higher flow rates.



At the lowest velocity, the outlet hydrogen volume fraction was high. This is consistent with the large Faraday-based gas-generation rate relative to the liquid flow capacity of the 2 mm channel. Local near-cathode gas accumulation should be interpreted carefully because the simplified Mixture model with fixed bubble diameter does not include bubble coalescence, population balance, porous electrodes, or calibrated gas-removal physics.





\## Main Findings



Increasing current density increased the outlet hydrogen mass fraction. Increasing cathode heat flux increased both outlet temperature and maximum temperature. The imposed cathode heat-transfer rate scaled consistently with the applied heat flux.



The mesh sensitivity study supported numerical robustness, and the velocity sensitivity study demonstrated physically consistent dilution and heat-removal trends.



The corrected Level 4C multiphase UDF model further showed that increasing inlet velocity reduced hydrogen gas holdup and reduced the maximum mixture temperature. Increasing inlet velocity from 0.01 m/s to 0.05 m/s reduced outlet hydrogen volume fraction from 0.3208 to 0.1586 and maximum temperature from 368.6 K to 360.4 K.



The UDF hydrogen source implementation was verified through outlet hydrogen mass balance. The Fluent outlet phase-2 hydrogen mass flow matched the expected Faraday-law production rate of 2.09e-6 kg/s.



\## Literature Positioning



The project is aligned with published alkaline-water-electrolyzer CFD studies that use 2D CFD, multiphase gas-liquid modelling, electrochemical coupling, and non-isothermal transport. The present model is intentionally simpler and focuses on source-term implementation, transport verification, and sensitivity trends.



\## Limitations



This model is internally verified and literature-informed, but it is not experimentally validated. It should not be interpreted as a full industrial alkaline-electrolyzer model.



The Level 4C multiphase extension is best understood as a simplified gas-removal sensitivity study rather than a calibrated industrial electrolyzer prediction.



Important limitations:



\* simplified 2D channel geometry

\* no porous electrodes

\* no separator or diaphragm

\* no electrochemical potential field

\* no Butler-Volmer kinetics

\* no population-balance bubble model

\* fixed hydrogen bubble diameter

\* no calibrated bubble detachment model

\* no experimental validation

\* not a full pressurized alkaline electrolyzer stack model



Future work could include porous electrode regions, separator or diaphragm transport, electrochemical potential fields, calibrated gas-removal physics, bubble population modelling, and quantitative comparison with experimental or literature benchmark data.





\## Tools Used



\* ANSYS Fluent Student 2026 R1

\* ANSYS Workbench

\* ANSYS DesignModeler

\* ANSYS Meshing

\* Fluent compiled C UDF

\* Mixture multiphase model

\* Laminar flow model

\* Energy equation

\* Species transport

\* Windows project folder workflow

\* Manual verification using analytical and balance-based calculations

