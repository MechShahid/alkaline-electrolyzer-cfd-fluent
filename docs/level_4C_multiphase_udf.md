\# Level 4C Multiphase UDF Model



\## Purpose



This document describes the corrected Level 4C multiphase extension of the alkaline-electrolyzer-inspired Fluent model.



The aim of this step was to move beyond single-phase species transport and include a simplified gas-liquid multiphase representation of hydrogen generation near the cathode.



This model is not a full industrial alkaline electrolyzer model. It is a simplified CFD sensitivity study designed to demonstrate:



\* Fluent Mixture multiphase setup

\* hydrogen gas as a secondary phase

\* near-cathode hydrogen generation using a compiled C UDF

\* hydrogen volume-fraction prediction

\* velocity sensitivity of gas holdup and temperature

\* hydrogen mass-balance verification



\## Background



The earlier single-phase model treated hydrogen as a transported dilute species in a liquid background. This was useful for checking source implementation, mass balance, and heat-transfer trends, but it did not provide a gas volume-fraction field.



The Level 4C extension therefore introduced a simplified gas-liquid Mixture model with:



\* phase 1: liquid surrogate

\* phase 2: hydrogen gas

\* dispersed interface treatment

\* fixed hydrogen bubble diameter

\* near-cathode hydrogen source



\## Initial Source-Layer Attempt



An initial Level 4C attempt used a separate near-cathode source layer.



The total channel was split into:



| Region          |            Size |

| --------------- | --------------: |

| Main channel    | 100 mm × 1.9 mm |

| H2 source layer | 100 mm × 0.1 mm |

| Total channel   | 100 mm × 2.0 mm |



The hydrogen source was applied inside the thin source layer as a phase-2 mass source.



For a current density of 2000 A/m²:



| Quantity                     |           Value |

| ---------------------------- | --------------: |

| H2 wall flux                 | 2.09e-5 kg/m²/s |

| Source-layer thickness       |          1e-4 m |

| Equivalent volumetric source |   0.209 kg/m³/s |



However, this two-zone approach produced non-physical behaviour. The source layer behaved like an artificial mini-channel with its own inlet and outlet slices. Hydrogen accumulated strongly inside the thin layer and the phase-2 volume fraction reached nearly 1.



This was not accepted as the final model.



\## Corrected Single-Zone Approach



The model was rebuilt as a single continuous fluid channel:



| Quantity            |          Value |

| ------------------- | -------------: |

| Channel length      |          0.1 m |

| Channel height      |        0.002 m |

| Fluid zones         |              1 |

| Inlet zones         |              1 |

| Outlet zones        |              1 |

| Near-cathode source | Applied by UDF |



The corrected model avoided a separate source-layer body. Instead, hydrogen generation was applied inside near-cathode cells using a compiled Fluent C UDF.



This approach kept the channel as one continuous fluid domain and avoided artificial source-layer outlet behaviour.



\## Mesh



The corrected Level 4C model used a mapped/quad-style mesh.



| Quantity                | Value |

| ----------------------- | ----: |

| Nodes                   | 16605 |

| Elements                | 16320 |

| Lengthwise divisions    |   200 |

| Heightwise divisions    |    80 |

| Approximate cell height | 25 µm |



The source thickness was 0.1 mm, so the near-cathode source region covered approximately four cells in the wall-normal direction.



\## Multiphase Model Setup



The corrected model used Fluent’s Mixture multiphase model.



| Setting                     | Value            |

| --------------------------- | ---------------- |

| Multiphase model            | Mixture          |

| Number of phases            | 2                |

| Primary phase               | Liquid surrogate |

| Secondary phase             | Hydrogen         |

| Interface type              | Dispersed        |

| Slip velocity               | On               |

| Volume-fraction formulation | Implicit         |

| Drag model                  | Schiller-Naumann |

| Slip model                  | Manninen         |

| Hydrogen bubble diameter    | 1e-5 m           |

| Energy equation             | On               |

| Viscous model               | Laminar          |



\## Boundary Conditions



| Boundary                                | Condition                      |

| --------------------------------------- | ------------------------------ |

| Inlet                                   | Phase-1 liquid velocity varied |

| Inlet temperature                       | 353.15 K                       |

| Phase-2 inlet volume fraction           | 0                              |

| Outlet                                  | 0 Pa gauge pressure            |

| Phase-2 outlet backflow volume fraction | 0                              |

| Cathode wall                            | Heat flux = 1000 W/m²          |

| Top wall                                | Adiabatic                      |



The inlet velocity was varied to study the effect of electrolyte flushing on hydrogen gas holdup and heat removal.



\## Hydrogen Source Calculation



The hydrogen source was based on Faraday-law production at the cathode.



For the corrected Level 4C base case:



| Quantity                   | Symbol |           Value |

| -------------------------- | -----: | --------------: |

| Current density            |      i |       2000 A/m² |

| H2 wall mass flux          |   j\_H2 | 2.09e-5 kg/m²/s |

| Effective source thickness |    δ\_s |          1e-4 m |

| Volumetric H2 source       |   S\_H2 |   0.209 kg/m³/s |



The source conversion is:



```text

S\_H2 = j\_H2 / δ\_s

```



Therefore:



```text

S\_H2 = 2.09e-5 / 1e-4 = 0.209 kg/m³/s

```



The expected outlet hydrogen mass flow for the 100 mm cathode length was:



```text

ṁ\_H2 = 2.09e-6 kg/s

```



\## UDF Implementation



The hydrogen source was implemented using a compiled Fluent C UDF.



```c

\#include "udf.h"



\#define Y\_CATHODE -4.917589e-04

\#define SOURCE\_THICKNESS 1.0e-04



DEFINE\_SOURCE(h2\_near\_cathode\_source, c, t, dS, eqn)

{

&#x20;   real xc\[ND\_ND];

&#x20;   real y;

&#x20;   real source;



&#x20;   C\_CENTROID(xc, c, t);

&#x20;   y = xc\[1];



&#x20;   dS\[eqn] = 0.0;

&#x20;   source = 0.0;



&#x20;   if (y <= Y\_CATHODE + SOURCE\_THICKNESS)

&#x20;   {

&#x20;       source = 0.209;

&#x20;   }



&#x20;   return source;

}

```



The UDF activates the hydrogen source only in cells close to the cathode wall.



| Quantity             |               Value |

| -------------------- | ------------------: |

| Cathode y-position   |     -4.917589e-04 m |

| Source thickness     |           1.0e-04 m |

| Active source region | y ≤ -3.917589e-04 m |

| Source magnitude     |       0.209 kg/m³/s |



The UDF was hooked to:



```text

Cell Zone Conditions

→ surface\_body

→ Phase = phase-2

→ Source Terms

→ Mass

→ h2\_near\_cathode\_source

```



\## Solver Settings



| Setting                        | Value              |

| ------------------------------ | ------------------ |

| Pressure-velocity coupling     | SIMPLE             |

| Pressure interpolation         | PRESTO!            |

| Momentum discretization        | First Order Upwind |

| Volume fraction discretization | First Order Upwind |

| Energy discretization          | First Order Upwind |



Initial under-relaxation factors:



| Equation        | Under-relaxation factor |

| --------------- | ----------------------: |

| Pressure        |                     0.3 |

| Momentum        |                     0.7 |

| Volume fraction |                     0.5 |

| Energy          |                     1.0 |



For the 0.05 m/s velocity case, more stable settings were tested:



| Equation        | Under-relaxation factor |

| --------------- | ----------------------: |

| Pressure        |                     0.2 |

| Volume fraction |                     0.3 |



\## Corrected Level 4C Results



| Inlet velocity | Outlet H2 volume fraction | Outlet mixture temperature | Maximum mixture temperature | H2 mass balance               | Convergence status                       |

| -------------: | ------------------------: | -------------------------: | --------------------------: | ----------------------------- | ---------------------------------------- |

|       0.01 m/s |                0.32080607 |                359.81573 K |                 368.62711 K | matched expected 2.09e-6 kg/s | converged                                |

|       0.02 m/s |                 0.2493994 |                 356.7907 K |                  364.4078 K | source unchanged              | converged                                |

|       0.05 m/s |                0.15856026 |                 354.6938 K |                  360.4244 K | matched expected 2.09e-6 kg/s | continuity oscillatory; trend point only |



\## Mass-Balance Verification



The UDF hydrogen source was checked by comparing the expected Faraday-law hydrogen production rate with the Fluent outlet phase-2 hydrogen mass flow.



For the 0.01 m/s case:



| Quantity                        |        Value |

| ------------------------------- | -----------: |

| Expected H2 mass flow           | 2.09e-6 kg/s |

| Fluent outlet phase-2 mass flow | 2.09e-6 kg/s |



For the 0.05 m/s case:



| Quantity                        |        Value |

| ------------------------------- | -----------: |

| Expected H2 mass flow           | 2.09e-6 kg/s |

| Fluent outlet phase-2 mass flow | 2.09e-6 kg/s |



This confirms that the corrected UDF source was implemented consistently.



\## Engineering Interpretation



The corrected single-zone UDF model showed a physically consistent velocity trend.



Increasing inlet velocity reduced:



\* outlet hydrogen volume fraction

\* outlet mixture temperature

\* maximum mixture temperature



This indicates that higher electrolyte velocity improves both gas removal and heat removal.



At 0.01 m/s, the outlet hydrogen volume fraction was high. This is physically understandable because the hydrogen generation rate was large relative to the liquid flow capacity of the 2 mm channel. However, the absolute gas volume-fraction values should be interpreted carefully because the model uses a simplified Mixture formulation with a fixed bubble diameter.



\## Convergence Notes



The 0.01 m/s and 0.02 m/s cases converged to the target residual levels.



The 0.05 m/s case showed oscillatory continuity residuals even after reducing pressure and volume-fraction under-relaxation factors. However, the hydrogen mass balance was correct and the trend was physically consistent. This case should therefore be treated as a trend point only, not as a fully converged quantitative prediction.



\## Limitations



The Level 4C model is a simplified multiphase sensitivity model. It is internally checked but not experimentally validated.



Important limitations:



\* 2D simplified channel geometry

\* no porous electrodes

\* no separator or diaphragm

\* no electrochemical potential field

\* no Butler-Volmer kinetics

\* no bubble detachment model

\* no population-balance model

\* fixed hydrogen bubble diameter

\* no calibrated gas-removal physics

\* no experimental validation

\* not a full pressurized industrial alkaline electrolyzer model



\## Summary



The corrected Level 4C model improved the project by adding a simplified multiphase gas-volume-fraction prediction while keeping the modelling assumptions transparent.



The key result is that the near-cathode UDF source matched the expected hydrogen production rate, and the velocity sensitivity showed physically consistent gas-removal and heat-removal trends.



