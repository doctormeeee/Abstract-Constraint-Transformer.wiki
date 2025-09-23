# Setup

## Installation and Configuration Guide

### Prerequisites

Before installation, ensure you have the following:
- **Git**: For cloning the repository with submodules
- **Linux system**: Recommended for ERAN dependencies (Ubuntu/Debian preferred)
- **Miniconda or Anaconda**: Required for environment management
  - Follow the steps: https://www.anaconda.com/docs/getting-started/miniconda/install#quickstart-install-instructions

### Gurobi License Setup

**Important**: ACT requires the Gurobi optimizer for MILP/LP solving. Academic users can obtain **free licenses**.

1. **Academic License**: Visit https://www.gurobi.com/academia/ to obtain a free academic license
2. **License Installation**: Once obtained, place your `gurobi.lic` file in `./gurobi/` directory

**Note**: Without a valid Gurobi license, verification methods that rely on MILP/LP solving (HybridZ methods) will not function.

## Installation Steps

### 1. Clone Repository

Clone the repository with all submodules:

```bash
git clone --recursive https://github.com/doctormeeee/Abstract-Constraint-Transformer.git
cd Abstract-Constraint-Transformer
```

### 2. Environment Setup

Run the automated setup script to create all required conda environments:

```bash
cd setup/
source setup.sh
```

This script will create three separate conda environments. **Users only need to work with `act-main`** - the other environments are automatically activated by `verifier_tensorised.py` based on your chosen verifier and method.

#### Primary Environment (`act-main`) - **User Interface**
- **Purpose**: Main ACT framework entry point and Hybrid Zonotope verification
- **Python Version**: 3.9
- **Key Dependencies**: PyTorch 2.x, ONNX tools, Gurobi, NumPy
- **Requirements**: `main_requirements.txt`
- **Usage**: Always activate this environment to run ACT commands

```bash
# Main environment packages include:
torch>=2.0.0,<2.4.0
torchvision>=0.12.0,<0.19.0
numpy>=1.20,<2.0
onnx, onnxruntime>=1.15
gurobipy>=10
tensorflow
```

#### Supporting Environments (Automatically Managed)
The following environments are automatically activated by ACT when needed - users do not need to manually switch to them:

**αβ-CROWN Environment (`act-abcrown`)**
- **Purpose**: αβ-CROWN complete verification (auto-activated for `--verifier abcrown`)
- **Python Version**: 3.9
- **Requirements**: `abcrown_requirements.txt`

**ERAN Environment (`act-eran`)**
- **Purpose**: ERAN abstract interpretation methods (auto-activated for `--verifier eran`)
- **Python Version**: 3.8 (for ONNX 1.8.0 compatibility)
- **Requirements**: `eran_requirements.txt`

### 3. Setup Script Features

-- The setup script automatically:
-- Checks for conda installation
-- Creates three separate environments with appropriate Python versions
-- Installs all required dependencies
-- Compiles ERAN system dependencies (GMP, MPFR, ELINA, DeepG)
-- Configures Gurobi for optimization
-- Patches \u03b1\u03b2-CROWN imports to prevent conflicts

## Verification Setup

After installation, verify that all environments are working correctly. **All commands should be run from the `act-main` environment** - ACT will automatically handle environment switching:

```bash
# Activate main environment (the only environment users need to work with)
conda activate act-main
cd verifier/

# Test ACT framework
python verifier_tensorised.py --help

# Test αβ-CROWN integration (automatically uses act-abcrown environment)
python verifier_tensorised.py --verifier abcrown --method alpha_beta --help

# Test ERAN integration (automatically uses act-eran environment)  
python verifier_tensorised.py --verifier eran --method deeppoly --help
```

**Note**: Users do not need to manually activate `act-abcrown` or `act-eran` environments. Simply stay in `act-main` and ACT will handle all environment switching automatically based on your chosen `--verifier` parameter.

## Troubleshooting

For detailed troubleshooting guides and common issues, see: [`setup/README.md`](https://github.com/doctormeeee/Abstract-Constraint-Transformer/blob/main/setup/README.md)

### Common Issues

1. **Gurobi license not found**: Ensure `gurobi.lic` is placed in `./gurobi/` directory
2. **ERAN compilation errors**: Ensure GMP and MPFR development libraries are installed
3. **Environment conflicts**: Use separate conda environments as designed
4. **Memory issues**: Verify sufficient RAM for large model verification (recommended: 16GB+)