# Learning Turbulence Models for Complex Flows from Closely Related versus Canonical Flows

This repository contains the code and simulation data for the paper by H. Wang, Z. Zhao, S. Heo, S. Jee and H. Xiao.

We compare two approaches to learning a turbulence model for a film-cooling jet in crossflow. The target-flow model is learned from sparse velocity measurements of the jet at a blowing ratio of 2.0. The canonical-flow model is learned jointly from a periodic hill, a backward-facing step and a pipe bend. Both use the same k–ω correction, input features and ensemble Kalman method.

The target-flow model predicts the velocity near the cooling hole more accurately than the canonical-flow model at blowing ratios of 1.0, 1.5 and 3.0. At 1.0, the baseline k–ω model is more accurate than both.

**Experimental data.** The particle image velocimetry measurements were provided by the research group at The Pennsylvania State University and are not included in this repository.
