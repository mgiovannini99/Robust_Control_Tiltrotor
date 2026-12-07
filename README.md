# Robust Control of a Tiltrotor Aircraft

Academic project developed during my Master's degree in Robotics and Automation Engineering at the University of Pisa (June 2025).

The project investigates robust altitude and attitude control of a nonlinear tiltrotor model subject to parametric uncertainty, actuator dynamics and measurement noise. Three control strategies are designed and compared: **LQG, mixed-sensitivity H-infinity control and mu-synthesis (D-K iteration)**.

## System modeling

<p align="center">
  <img src="images/tiltrotor-model.png" width="300" alt="Tiltrotor dynamic model">
</p>

The two-degree-of-freedom model describes vertical motion and attitude. The control objective is vertical takeoff to a desired altitude while reaching a prescribed attitude.

- Nonlinear dynamics derived using the Lagrangian formulation and linearized around a horizontal equilibrium.
- First-order actuator models with time delays, approximated using first-order Pade models for linear synthesis.
- Altitude and attitude measurements affected by additive Gaussian noise.
- Physical parameter uncertainties of 10–20% and actuator parameter uncertainties of 10%.

## Robust control design

Parametric uncertainties are represented by a frequency-dependent input multiplicative uncertainty model, fitted using `ucover` and expressed through a Linear Fractional Transformation (LFT).

<p align="center">
  <img src="images/uncertainty-weights.png" width="650" alt="Input multiplicative uncertainty weights and sampled models">
</p>

The performance requirements are defined through frequency-dependent weights on sensitivity, control effort and complementary sensitivity.

| Controller | Design approach |
| --- | --- |
| LQG | LQR and Kalman filtering, with and without integral action |
| Mixed Sensitivity | H-infinity synthesis using `mixsyn` and `hinfsyn` |
| Mu-synthesis | Automated `musyn` and custom D-K iteration using `hinfsyn`, `mussv` and rational fitting of D-scalings |

## Robustness analysis

Nominal performance, robust stability and robust performance are evaluated using structured singular value analysis and cross-checked with MATLAB Robust Control Toolbox tools.

| Controller | Nominal stability | Nominal performance (mu NP) | Robust stability (mu RS) | Robust performance (mu RP) |
| --- | :---: | ---: | ---: | ---: |
| LQG | Yes | 3.8135 | 0.2525 | 3.8140 |
| Mixed Sensitivity | Yes | 0.8128 | 0.4337 | 1.0355 |
| D-K Iteration | Yes | 0.9548 | 0.4337 | 0.9686 |

Values are the reported peaks of the structured singular value upper bounds (rounded). A value below one certifies the corresponding criterion for the modeled linear uncertainty, subject to the frequency coverage of the analysis.

| LQG | Mixed Sensitivity | D-K Iteration |
| :---: | :---: | :---: |
| ![LQG mu analysis](images/mu-lqg.png) | ![Mixed sensitivity mu analysis](images/mu-mixed-sensitivity.png) | ![D-K iteration mu analysis](images/mu-dk.png) |

D-K iteration is the only approach that meets both nominal and robust performance requirements in the reported linear analysis. Mixed Sensitivity achieves better nominal performance but narrowly misses the robust performance threshold.

## Nonlinear simulation results

The three controllers are implemented in Simulink and evaluated on the nonlinear model under reference commands, output disturbances, measurement noise and sampled parameter uncertainties.

| LQG | Mixed Sensitivity | D-K Iteration |
| :---: | :---: | :---: |
| ![LQG altitude and attitude responses](images/nonlinear-lqg.png) | ![Mixed sensitivity altitude and attitude responses](images/nonlinear-mixed-sensitivity.png) | ![D-K altitude and attitude responses](images/nonlinear-dk.png) |

Blue curves represent nominal responses; red curves represent sampled uncertain models.

A further study evaluates 12 initial conditions by varying altitude, vertical velocity and attitude. Both mean absolute tracking errors over the final 50 seconds must be below 2% of their respective reference values.

| Controller | Initial conditions meeting both requirements |
| --- | ---: |
| LQG | 12/12 |
| Mixed Sensitivity | 12/12 |
| D-K Iteration | 4/12 |

These results highlight the distinction between frequency-domain robustness of the linearized system and performance on the nonlinear model. Linear robust performance does not imply that the same tracking requirements are satisfied for every nonlinear initial condition.

## Technologies and methods

MATLAB, Simulink, Robust Control Toolbox, LQG, Kalman filtering, H-infinity control, mixed sensitivity, mu-synthesis, D-K iteration, LFT, uncertainty modeling and nonlinear simulation.

All results are simulation-based. The figures and numerical results are taken from the original academic report; no experimental flight validation is claimed. This repository documents the project and its results rather than providing a runnable implementation.
