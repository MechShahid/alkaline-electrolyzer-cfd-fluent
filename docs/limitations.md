\# Model Limitations



\## Purpose of This Document



This document records the main assumptions and limitations of the simplified alkaline-electrolyzer-inspired CFD model.



The purpose is to make the project technically honest and clear. The model is intended as a portfolio CFD study, not as a calibrated industrial electrolyzer prediction.



\## Overall Model Status



This project is:



\* internally verified

\* physics-based

\* literature-informed

\* useful for sensitivity analysis

\* useful for demonstrating ANSYS Fluent workflow and modelling judgement



This project is not:



\* experimentally validated

\* a full industrial alkaline electrolyzer model

\* a calibrated design tool

\* a complete electrochemical model

\* a pressurized stack-level model



\## Geometry Limitations



The model uses a simplified 2D channel geometry.



Included:



\* straight 2D channel

\* inlet and outlet boundaries

\* cathode-side hydrogen generation

\* top wall and cathode wall thermal boundaries



Not included:



\* real electrolyzer cell geometry

\* porous electrodes

\* spacer structures

\* separator or diaphragm

\* manifolds

\* stack compression effects

\* three-dimensional flow paths



The simplified geometry was chosen to keep the model controlled and suitable for verification.



\## Electrochemical Limitations



Hydrogen generation is imposed using a Faraday-law-based source term.



Included:



\* current-density-based H2 production

\* source implementation through Fluent source terms and C UDF

\* mass-balance verification of generated H2



Not included:



\* electrochemical potential field

\* charge transport

\* Butler-Volmer kinetics

\* overpotential calculation

\* electrode kinetics

\* coupling between local current density, concentration, temperature, and potential

\* oxygen-side electrochemistry



Therefore, the model should not be interpreted as a complete electrochemical cell model.



\## Multiphase Limitations



The corrected Level 4C model uses Fluent’s Mixture multiphase model with hydrogen as a secondary phase.



Included:



\* liquid primary phase

\* hydrogen secondary phase

\* dispersed gas-liquid treatment

\* fixed H2 bubble diameter

\* near-cathode H2 source through compiled UDF

\* H2 volume-fraction prediction



Not included:



\* bubble nucleation physics

\* bubble detachment model

\* bubble coalescence and breakup

\* population-balance modelling

\* experimentally calibrated bubble-size distribution

\* detailed interfacial-area transport

\* surface-tension-driven bubble dynamics



Because of these simplifications, absolute hydrogen volume-fraction values should be interpreted carefully. The model is more suitable for comparing trends than for predicting exact gas holdup in a real electrolyzer.



\## Thermal Limitations



The model includes heat transfer through the energy equation and a prescribed cathode heat flux.



Included:



\* inlet temperature

\* cathode heat flux

\* convective heat removal by the liquid

\* temperature sensitivity to heat flux and inlet velocity



Not included:



\* detailed electrochemical heat generation

\* reversible and irreversible heat separation

\* Joule heating in electrolyte

\* heat generation inside porous electrodes

\* heat loss to a real external environment

\* stack-level thermal management



The heat-flux boundary condition is a simplified representation used to study thermal sensitivity.



\## Boundary-Condition Limitations



The inlet and outlet boundary conditions are simplified.



Included:



\* prescribed inlet velocity

\* prescribed inlet temperature

\* pressure outlet

\* zero hydrogen gas volume fraction at inlet



Not included:



\* pressurized operating conditions

\* manifold-driven flow distribution

\* transient start-up or shutdown

\* pump dynamics

\* realistic electrolyte circulation loop

\* gas-liquid separator behaviour



\## Numerical Limitations



The simulations were checked using convergence trends, mass-balance checks, and mesh sensitivity.



However, some limitations remain:



\* first-order discretization was used for robustness in the multiphase cases

\* the 0.05 m/s Level 4C case showed oscillatory continuity residuals

\* the 0.05 m/s Level 4C case should be treated as a trend point only

\* no transient multiphase bubble evolution was resolved

\* no experimental benchmark was used for quantitative validation



\## Validation Status



The model is internally verified but not experimentally validated.



Internal checks include:



\* analytical pressure-drop comparison

\* hydrogen mass-balance verification

\* heat-input balance

\* mesh sensitivity check

\* velocity sensitivity check

\* UDF source mass-balance check



These checks support model consistency, but they do not replace validation against experimental measurements.



\## Correct Interpretation of Results



The results should be interpreted as:



\* simplified CFD sensitivity results

\* internally verified transport trends

\* evidence of correct source-term implementation

\* engineering insight into velocity effects on gas and heat removal



The results should not be interpreted as:



\* exact industrial electrolyzer predictions

\* validated gas holdup values

\* validated temperature fields for a commercial electrolyzer

\* stack-scale design data

\* experimentally calibrated performance predictions



\## Recommended Future Work



Future work could include:



\* porous electrode regions

\* separator or diaphragm domain

\* electrochemical potential equations

\* Butler-Volmer kinetics

\* oxygen-side modelling

\* pressurized operation

\* transient gas evolution

\* bubble population-balance model

\* calibrated bubble diameter or interfacial-area model

\* comparison with experimental or benchmark literature data

\* 3D geometry with realistic flow distribution



\## Summary



This project should be presented as a simplified, internally verified ANSYS Fluent CFD workflow for electrolyzer-relevant transport phenomena.



Its main value is not that it predicts a real electrolyzer exactly. Its value is that it demonstrates controlled modelling, source-term implementation, verification thinking, multiphase troubleshooting, and careful engineering interpretation.



