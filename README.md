# Robust Control of a Tiltrotor Aircraft

## Project Overview

Academic project focused on the design and comparison of robust control strategies for the vertical and attitude dynamics of a nonlinear tiltrotor aircraft model. The objective is to achieve altitude tracking and attitude regulation in the presence of uncertain physical and actuator parameters, output disturbances, and measurement noise.

Three control approaches are investigated: Linear Quadratic Gaussian (LQG) control, H-infinity mixed-sensitivity synthesis, and mu-synthesis through D-K iteration. Controllers are designed using a linearized model and subsequently evaluated in nonlinear simulations.

## Objectives

- Develop and validate a nonlinear aircraft, actuator, and sensor model.
- Represent parametric uncertainty using frequency-dependent multiplicative uncertainty.
- Design and compare optimal and robust feedback controllers.
- Assess nominal stability, nominal performance, robust stability, and robust performance.
- Evaluate reference tracking and disturbance rejection on the nonlinear model under parameter variations and different initial conditions.

## Methodology

### 1. Dynamic modeling and linearization

The aircraft model describes vertical motion and attitude using two equivalent thrust inputs. The nonlinear equations are derived from a Lagrangian formulation and linearized around a level-flight equilibrium. First-order actuator dynamics with time delays and additive Gaussian measurement noise are included. The nonlinear model is implemented and validated in Simulink; first-order Pade approximations are used for actuator delays in the linear design model.

### 2. Uncertainty modeling

Uncertain aircraft and actuator parameters are represented with `ureal`. Sampled frequency responses are used to construct input-multiplicative uncertainty weights with `usample` and `ucover`. A structured dynamic uncertainty model and a generalized plant are assembled using linear fractional transformations (LFTs).

Frequency-dependent weights define the desired trade-off between tracking and disturbance rejection, control effort, and high-frequency noise attenuation through the sensitivity functions S, KS, and T.

### 3. Controller synthesis

- **LQG:** LQR and Kalman filter design, considering configurations with and without integral action.
- **H-infinity mixed sensitivity:** frequency-domain controller synthesis using `mixsyn` and `hinfsyn`.
- **Mu-synthesis:** automated D-K iteration using `musyn`, complemented by a custom iterative MATLAB implementation using `hinfsyn`, `mussv`, and rational D-scaling fitting with `fitmagfrd`.

### 4. Robustness analysis

Nominal and robust stability and performance are assessed on the linearized closed-loop system. Structured singular value analysis, robustness margins, and worst-case perturbations are evaluated using `mussv`, `robstab`, and `robgain`. Nominal, sampled uncertain, and worst-case time responses are compared.

### 5. Nonlinear simulation

The controllers are implemented on the nonlinear Simulink model for a vertical takeoff and attitude-tracking task. Simulations include parameter variations, output disturbances, measurement noise, and the nonlinear coupling between attitude and vertical thrust. A grid of 12 initial conditions is tested to assess tracking performance beyond the nominal operating condition.

## Results

The analysis shows that all three controller designs achieve nominal and robust stability for the modeled linear uncertainty. Mixed-sensitivity synthesis meets the nominal weighted performance requirements but falls slightly short of robust performance. D-K iteration achieves both nominal and robust performance, illustrating the benefit of incorporating the uncertainty structure into controller synthesis.

The automated D-K procedure and the custom implementation both achieve an estimated robust-performance mu bound below one.

In nonlinear simulations, all three controllers track the prescribed references in the main test scenario. LQG and mixed sensitivity satisfy the tracking-error criterion for all 12 sampled initial conditions, while D-K iteration does so for four. This highlights the distinction between frequency-domain guarantees for the linearized uncertain model and empirical performance on the nonlinear system. The finite initial-condition grid does not establish a guaranteed region of attraction.

## Technical Skills

- Nonlinear system modeling and equilibrium linearization
- Optimal control, LQR, and Kalman filtering
- H-infinity control and mixed-sensitivity synthesis
- Structured singular value analysis and mu-synthesis
- D-K iteration and frequency-domain uncertainty modeling
- Linear fractional transformations and generalized plant formulation
- Robust stability, robust performance, and worst-case analysis
- MATLAB, Simulink, Control System Toolbox, and Robust Control Toolbox

## Personal Contribution

Dynamic modeling, uncertainty representation, controller design, implementation of a custom D-K iteration routine, robustness analysis, nonlinear simulation, and technical reporting.

## Academic Context

**Course:** CSI (academic control project)  
**Degree:** MSc in Robotics and Automation Engineering  
**Institution:** University of Pisa  
**Author:** Mattia Giovannini  
**Year:** 2025

This repository provides a portfolio overview of the academic project. Original MATLAB scripts, Simulink models, detailed project specifications, and the full academic report are not included.
