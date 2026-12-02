# A Prior-Guided Ordinal Graph Convolutional Network for Fault Diagnosis of Rolling Bearings under Unknown Damage Severity

# Overview

This repository provides the damage-aware adjacency normalization module associated with PG-OGCN, a prior-guided ordinal graph convolutional network for fault diagnosis of rolling bearings under unknown damage severity.

The module uses prior damage-severity estimates to modulate the edge weights of an existing graph through Gaussian weighting, followed by symmetric degree normalization. It corresponds to the damage-aware graph propagation component described in the paper.

The full PG-OGCN training pipeline and the CWRU and LUT datasets are not included in this repository.

# Requirements
- Python 3.9
- PyTorch

# Citation
If you find this work useful, please cite:
A Prior-Guided Ordinal Graph Convolutional Network for Fault Diagnosis of Rolling Bearings under Unknown Damage Severity," IEEE Sensors Journal, 2026. https://doi.org/10.1109/JSEN.2026.3754203
