# Nonlinear Active Suspension Control

[![MATLAB](https://img.shields.io/badge/MATLAB-R2024b-orange.svg)](https://www.mathworks.com/products/matlab.html)
[![Simulink](https://img.shields.io/badge/Simulink-Included-blue.svg)](https://www.mathworks.com/products/simulink.html)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 📖 Overview

This repository contains the modeling, analysis, and control design for a **Nonlinear Active Suspension System** based on the Quarter Car Model. The project was developed as part of the **Nonlinear Dynamics & Control** exam at the **University of Naples Federico II**.

The study focuses on handling realistic automotive non-linearities, specifically **hardening spring behavior** (cubic stiffness) and **hydraulic turbulent damping** (quadratic damping). Two distinct control strategies are implemented and compared:
1.  **Linear State Feedback Controller (SFC)**
2.  **Nonlinear Sliding Mode Controller (SMC)**

## 🚀 Features

-   **Physical Modeling**: Quarter Car Model with nonlinear spring ($k_1, k_2$) and nonlinear damper ($b_1, b_2$).
-   **Open-Loop Analysis**: Equilibrium points, Phase Plane Analysis, Lyapunov Stability, and Bifurcation Analysis.
-   **Control Synthesis**:
    -   Linearization around equilibrium for SFC.
    -   Sliding Surface design for SMC to handle nonlinearities.
-   **Robustness Analysis**: Testing against road profile disturbances and parametric uncertainties (mass/stiffness variations).
-   **Simulation**: Complete MATLAB Live Scripts (`.mlx`) and Simulink models (`.slx`) for step response, dynamic tracking, and disturbance rejection.

## 🛠 System Model

The vertical dynamics are described by the following second-order non-linear differential equation:

$$ m\ddot{x} = -k_1x - k_2x^3 - b_1\dot{x} - b_2\dot{x}|\dot{x}| + u $$

### Nominal Parameters
| Parameter | Description | Value |
| :--- | :--- | :--- |
| $m$ | Sprung Mass | 350 kg |
| $k_1$ | Linear Stiffness | 25,000 N/m |
| $k_2$ | Cubic Stiffness (Hardening) | 150,000 N/m³ |
| $b_1$ | Linear Damping | 1,500 Ns/m |
| $b_2$ | Quadratic Damping (Turbulence) | 200 Ns²/m² |

## 🎮 Control Strategies

### 1. State Feedback Controller (Linear)
Designed on the linearized model around the origin.
-   **Pros**: Smooth control effort, simple implementation.
-   **Cons**: Steady-state error due to unmodeled nonlinearities ($k_2x^3$), sensitive to disturbances.

### 2. Sliding Mode Controller (Nonlinear)
Designed to drive the system state to a specific sliding surface $\sigma(x)$.
-   **Pros**: Zero steady-state error, robust against matched disturbances and parametric uncertainties.
-   **Cons**: Control chattering (high-frequency switching).

## 📂 Project Structure

```text
.
├── README.md
├── LICENSE
├── Report/
│   └── NLDC_Report.pdf                           # Full Exam Report
│   └── NLDC_Presentation.pdf                     # Full Exam Presentation
├── Simulation Files/
│   └── Immagini/
│   │    └── SFC_Plot_Icon_.png
│   │    └── SMC_Plot_Icon_.png
│   │    └── SFCeSFC_.png
│   │    └── Sospensione.png
│   │    └── Sospensione_.png 
│   └── ActiveSuspension_Controller.slx           # Main Simulink Model
│   └── DNCL_matlab.mlx                           # Main Simulink Model
```
## ⚙️ Requirements

To run the simulations and analyze the results, the following software environment is required:

-   **MATLAB** (Recommended version: **R2024b** or newer)
    -   *Required for running Live Scripts (`.mlx`) and analysis scripts.*
-   **Simulink**
    -   *Required for executing the dynamic models (`.slx`).*
-   **Control System Toolbox**
    -   *Required for state-space analysis, pole placement, and linearization functions.*
-   **Symbolic Math Toolbox** (Optional)
    -   *Useful if you wish to re-derive the symbolic equations for the Sliding Mode Controller.*

### 🖥️ Hardware Recommendations
-   **RAM:** 8 GB minimum (16 GB recommended for faster Simulink simulations)
-   **Storage:** ~500 MB free space for MATLAB installation and project files
-   **OS:** Windows, macOS, or Linux (64-bit)

## 📊 Key Results

| Performance Metric | State Feedback (SFC) | Sliding Mode (SMC) |
| :--- | :--- | :--- |
| **Rise Time (Tr)** | ≈ 0.62 s | ≈ 1.1 s |
| **Settling Time (Ts)** | ≈ 2 s | ≈ 2 s |
| **Overshoot (OS%)** | ≈ 14% | 0% |
| **Steady-State Error** | ≈ 6.4% | 0% |
| **Disturbance Rejection** | Poor (±1.2 cm oscillations) | Excellent (Invariant) |
| **Robustness to Uncertainty** | Low (error drift) | High (maintains reference) |

### 🔍 Key Takeaways
- **SFC**: Fast response but fails to compensate nonlinear spring forces → steady-state error. Sensitive to road disturbances and parametric variations.
- **SMC**: Zero steady-state error, invariant to matched disturbances and parameter uncertainties. Trade-off: control chattering due to high-frequency switching.

---

## 🎓 Academic Context

- **University**: Università degli Studi di Napoli Federico II
- **School**: Scuola Politecnica e delle Scienze di Base
- **Degree Program**: Master's in Automation and Robotics Engineering
- **Department**: Dipartimento di Ingegneria Elettrica e Tecnologie dell'Informazione
- **Course**: Nonlinear Dynamics & Control
- **Professor**: Mario Di Bernardo
- **Candidate**: Nicholas Ruggiero [P38000312]
- **Academic Year**: 2025/2026

> This project was developed as part of the final exam for the Nonlinear Dynamics & Control course. All simulations, analyses, and control designs were implemented in MATLAB & Simulink.

---
