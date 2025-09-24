# About

Abstract Constraint Transformer (ACT) is a unified verification framework that brings together external verifiers (ERAN, αβ-CROWN) and introduces a novel natively-implemented approach based on Hybrid Zonotopes.

## Project Overview

ACT unifies external state-of-the-art verifiers and introduces a novel Hybrid Zonotope method:

### External Tool Integration
- **[ERAN](https://github.com/eth-sri/eran)**: ETH Robustness Analyzer with abstract interpretation methods (DeepPoly, DeepZono, etc)
- **[αβ-CROWN](https://github.com/Verified-Intelligence/alpha-beta-CROWN)**: Complete neural network verifier with Branch-and-Bound (BaB)

### Novel Hybrid Zonotope Methods
ACT introduces **Hybrid Zonotope**: A novel tensorized hybrid verification method with MILP/LP relaxation strategies, incorporating three core configurations:
- **Full-precision MILP**: Exact for ReLU; tightest relaxation for Sigmoid/Tanh, but scalability is limited to small networks
- **Fully-relaxed LP**: Fast approximation for large-scale verification  
- **Partially-relaxed MILP+LP**: Balanced precision-performance trade-off with configurable relaxation ratios

## Supported Formats

The framework supports multiple input formats and provides comprehensive verification capabilities:

### Model Formats
- ONNX neural network models
- TensorFlow saved models  
- PyTorch model checkpoints

### Specification Formats
- VNNLIB property specifications
- Local robustness properties (Lp-norm perturbations)
- Set-based specifications
- Box constraint specifications

### Datasets
- MNIST classification
- CIFAR-10 classification
- Custom CSV datasets
- Anchor-based specifications

## Core Features

1. **Unified Interface**: Single command-line interface for multiple verification backends
2. **Tensorized Implementation**: Efficient tensorized verification for Hybrid Zonotopes
3. **Hybrid Zonotope Relaxation:**: Novel configurable MILP+LP relaxation strategies
4. **Specification Refinement**: Prototype implementation of Branch-and-Bound with spurious counterexample detection
5. **Memory Optimization**: Optimized batching and memory management for large-scale networks
