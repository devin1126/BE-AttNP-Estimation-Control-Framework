# BE-AttNP Estimation and Control Framework

## Overview

This repository contains a complete estimation and control framework for multi-agent systems with homogeneous linear double-integrator dynamics. The framework leverages **Batch-Ensemble Attentive Neural Processes (BE-AttNPs)** to learn uncertainty-aware mappings for both distributed state estimation and multi-agent control while maintaining computational efficiency suitable for real-time applications.

To evaluate robustness and generalization, all experiments incorporate realistic sources of uncertainty, including:

* Time-varying communication topologies
* Random communication failures
* Process disturbances
* Measurement noise
* Dynamic graph connectivity changes

The repository is organized into two primary notebook implementations:

1. **Multi-Agent State Estimation** using BE-AttNP and PI-BE-AttNP architectures.
2. **Multi-Agent Control** using a BE-AttNP policy trained on consensus-based leader-follower trajectories.

Both implementations are evaluated against traditional and learning-based baselines to assess predictive accuracy, uncertainty quality, and robustness under degraded operating conditions.

---

## Multi-Agent State Estimation

**Notebook:** `BE-AttNP-GNN-DKF-MAS-Estimation.ipynb`

### Objective

The estimation notebook investigates distributed state estimation for a network of agents governed by linear double-integrator dynamics. The objective is to accurately reconstruct agent states from noisy measurements while accounting for changing communication structures and uncertainty in the sensing process.

### Implemented Models

#### BE-AttNP

The Batch-Ensemble Attentive Neural Process extends the standard Attentive Neural Process framework to the multi-agent setting. Agent observations and neighbor information are encoded into latent representations capable of capturing both local and network-level dynamics.

Key features include:

* Context-target Neural Process formulation
* Multi-head attention mechanisms
* Batch-Ensemble decoder architecture
* Probabilistic state predictions
* Uncertainty-aware inference

#### PI-BE-AttNP

The Physics-Informed Batch-Ensemble Attentive Neural Process augments the BE-AttNP with a simplified analytical dynamics model.

A physics-based prior generates an initial prediction which is refined through learned residual corrections produced by the neural process. This hybrid formulation improves estimation accuracy, convergence speed, and robustness under noisy operating conditions.

#### Baseline Methods

The following baselines are included for comparison:

* Distributed Kalman Filter (DKF)
* Graph Neural Network (GNN)
* Standard BE-AttNP
* Physics-Informed BE-AttNP

### Dataset Generation

Training and evaluation trajectories are generated using:

* Linear double-integrator dynamics
* Time-varying communication graphs
* Random graph switching
* Process disturbances
* Measurement noise

Each agent receives only locally available information and neighboring agent information as defined by the active communication graph.

### Evaluation Metrics

Performance is evaluated using:

* Root Mean Squared Error (RMSE)
* Negative Log Likelihood (NLL)
* Predictive uncertainty estimates
* Trajectory reconstruction accuracy

The notebook additionally provides visualizations of:

* Predicted trajectories
* Ground-truth trajectories
* Estimation uncertainty
* Learning curves
* Comparative performance statistics

### Key Contributions

* Distributed Neural Process state estimation
* Physics-informed residual learning
* Batch-Ensemble uncertainty modeling
* Robust operation under switching communication networks
* Comparison against classical and graph-based estimators

---

## Multi-Agent Control

**Notebook:** `BE-AttNP-MAS-Control.ipynb`

### Objective

The control notebook investigates uncertainty-aware multi-agent control using a Batch-Ensemble Attentive Neural Process trained to imitate consensus-driven leader-follower control policies.

The objective is to generate decentralized control commands that enable coordinated group behavior while maintaining robustness to communication degradation and environmental uncertainty.

### BE-AttNP Controller

The controller receives information describing:

* Agent position
* Agent velocity
* Goal-relative information
* Neighbor-relative states
* Communication graph structure
* Agent role information

The model predicts:

* Mean control action
* Control uncertainty estimate

This probabilistic formulation enables the controller to quantify confidence in generated actions while maintaining computational efficiency.

### Leader-Follower Formation Control

Training trajectories are generated using a consensus-based leader-follower controller.

#### Leader Agent

The leader is responsible for navigating toward a global objective while accounting for dynamic constraints.

#### Follower Agents

Follower agents maintain formation objectives through:

* Consensus control
* Relative position regulation
* Velocity synchronization
* Neighbor coordination

The resulting dataset captures a diverse collection of cooperative behaviors suitable for training Neural Process-based controllers.

### Dataset Characteristics

Generated trajectories include:

* Random initial conditions
* Dynamic communication topologies
* Communication dropouts
* Process disturbances
* Measurement uncertainty

These conditions expose the model to realistic multi-agent operating environments.

### Evaluation Metrics

Controller performance is evaluated through:

* Control RMSE
* Negative Log Likelihood (NLL)
* Trajectory tracking quality
* Formation maintenance performance
* Robustness to graph changes

The notebook provides visualizations of:

* Agent trajectories
* Leader-follower formations
* Predicted control actions
* Training convergence
* Comparative performance metrics

### Key Contributions

* Neural Process-based decentralized control
* Batch-Ensemble uncertainty estimation
* Robust control under communication degradation
* Leader-follower coordination learning
* Scalable multi-agent policy representation

---

## Repository Structure

```text
BE-AttNP-Estimation-Control-Framework/
│
├── BE-AttNP-GNN-DKF-MAS-Estimation.ipynb
│   Multi-agent state estimation framework
│
├── BE-AttNP-MAS-Control.ipynb
│   Multi-agent control framework
│
└── README.md
```

