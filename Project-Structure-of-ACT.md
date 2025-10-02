# Project Structure

## Complete Project Directory Guide

```
Abstract-Constraint-Transformer/
├── README.md                           # This file - comprehensive project documentation
├── .gitmodules                         # Git submodule configuration for ERAN and αβ-CROWN
├── .gitignore                          # Git ignore patterns for Python, conda environments, etc
│
├── configs/                            # Verification configuration files and defaults
│   ├── abcrown_defaults.ini            # Default parameters for αβ-CROWN verifier
│   ├── eran_defaults.ini               # Default parameters for ERAN verifier  
│   ├── hybridz_defaults.ini            # Default parameters for Hybrid Zonotope verifier
│   └── [dataset]_defaults.ini          # Dataset-specific default configurations
│
├── gurobi/                             # Gurobi MILP solver integration
│   ├── README.md                       # Gurobi setup and licensing guide
│   └── gurobi.lic                      # Gurobi license file (user-provided)
│
├── setup/                              # Environment setup scripts and requirements
│   ├── README.md                       # Setup documentation and troubleshooting guide
│   ├── setup.sh                        # Main automated setup script for all environments
│   ├── eran_env_setup.sh               # ERAN-specific environment setup script
│   ├── main_requirements.txt           # ACT main environment Python dependencies
│   ├── abcrown_requirements.txt        # αβ-CROWN environment Python dependencies
│   └── eran_requirements.txt           # ERAN environment Python dependencies
│
├── verifier/                           # Main verification framework and interfaces
│   ├── README.md                       # Verifier module documentation and usage guide
│   ├── main.py                         # Main unified verification interface (entry point)
│   ├── path_config.py                  # Centralized path configuration for module imports
│   │
│   ├── abstract_constraint_solver/     # Core verification algorithm implementations
│   │   ├── base_verifier.py            # Base verifier class with common functionality
│   │   │
│   │   ├── abcrown/                    # αβ-CROWN integration module
│   │   │   ├── abcrown_verifier.py     # αβ-CROWN integration and execution wrapper
│   │   │   ├── abcrown_runner.py       # αβ-CROWN backend runner script
│   │   │   └── empty_config.yaml       # Required configuration file for αβ-CROWN operation
│   │   │
│   │   ├── eran/                       # ERAN integration module
│   │   │   └── eran_verifier.py        # ERAN integration and execution wrapper
│   │   │
│   │   ├── hybridz/                    # ACT Hybrid Zonotope verification module
│   │   │   ├── hybridz_verifier.py     # Hybrid Zonotope verification implementation
│   │   │   ├── hybridz_transformers.py # Hybrid Zonotope abstract transformer classes
│   │   │   └── hybridz_operations.py   # Hybrid Zonotope operation methods and MILP/LP integration
│   │   │
│   │   └── interval/                   # ACT Interval verification module
│   │       └── interval_verifier.py    # Interval arithmetic verification implementation
│   │
│   ├── input_parser/                    # Specification parsing and dataset handling
│   │   ├── dataset.py                  # Dataset loading and preprocessing utilities
│   │   ├── model.py                    # Neural network model loading and parsing
│   │   ├── spec.py                     # Specification handling (VNNLIB, local robustness)
│   │   ├── type.py                     # Type definitions and data structures
│   │   └── vnnlib_parser.py            # VNNLIB specification format parser
│   │
│   └── bab_refinement/                 # Branch-and-bound refinement algorithms
│       └── bab_spec_refinement.py      # Branch-and-bound specification refinement
│
├── modules/                            # External verifier submodules
│   ├── README.md                       # Submodules overview and integration notes
│   ├── abcrown/                        # αβ-CROWN complete verifier submodule
│   └── eran/                           # ERAN abstract interpretation verifier submodule
│
├── models/                             # Pre-trained neural network models
│   ├── README.md                       # Model collection overview and usage guide
│   ├── Sample_models/                  # Custom sample models for testing and development
│   │   ├── MNIST/                      # Sample MNIST CNN models
│   │   │   ├── small_relu_mnist_cnn_model_1.onnx       # Small CNN with ReLU activation
│   │   │   ├── small_sigmoid_mnist_cnn_model_1.onnx    # Small CNN with Sigmoid activation
│   │   │   └── small_tanh_mnist_cnn_model_1.onnx       # Small CNN with Tanh activation
│   │   │
│   │   └── CIFAR10/                                    # Sample CIFAR-10 CNN models
│   │       ├── small_relu_cifar10_cnn_model_1.onnx     # Small CNN with ReLU activation
│   │       ├── small_sigmoid_cifar10_cnn_model_1.onnx  # Small CNN with Sigmoid activation
│   │       └── small_tanh_cifar10_cnn_model_1.onnx     # Small CNN with Tanh activation
│
└── data/                                               # Sample datasets and verification specifications
    ├── README.md                                       # Dataset documentation and format specifications
    ├── MNIST_csv/                                      # MNIST dataset in CSV format
    │   └── mnist_first_100_samples.csv                 # First 100 MNIST test samples for verification
    │
    ├── CIFAR10_csv/                                    # CIFAR-10 dataset in CSV format
    │   └── cifar10_first_100_samples.csv               # First 100 CIFAR-10 test samples for verification
    │
    ├── anchor/                                         # Anchor datasets for specification anchoring
    │   └── mnist_csv.csv                               # MNIST anchor points for VNNLIB specification anchoring
    │
    ├── vnnlib/                                         # VNNLIB specification examples
    │   ├── set_vnnlib_example.vnnlib                   # Set-based property specification example (e.g., ACAS Xu style)
    │   └── local_vnnlib_example.vnnlib                 # Local robustness property specification example
    │
    └── json/                                           # JSON-format specification examples
        └── test_global_box.json                        # Box constraint specification in JSON format
```

## Key Directories

### **Hierarchical Architecture Benefits**
The modular structure provides:
- **Clear Separation**: Each verifier algorithm in its own module
- **Centralized Configuration**: Unified path management and default parameters  
- **Easy Extension**: Add new verifiers by creating new modules in `abstract_constraint_solver/`
- **Independent Development**: Each module can be developed and tested separately
- **Clean Imports**: Centralized path configuration eliminates import complexity

### `/configs/` - Configuration Management
Centralized parameter defaults and settings:
- **Verifier Defaults**: Pre-configured optimal parameters for each verification algorithm
- **Dataset Defaults**: Dataset-specific normalization and preprocessing settings
- **Extensible**: Easy to add new configurations for custom verifiers or datasets

### `/gurobi/` - MILP/LP Solver Integration  
Gurobi optimization solver setup:
- **License Management**: Centralized license file location
- **Environment Detection**: Automatic license path resolution
- **Integration**: Seamless MILP backend for Hybrid Zonotope verification

### `/verifier/` - Core Verification Framework
The main verification engine with hierarchical organization:

#### **Main Interface**
- **Entry Point**: `main.py` - Unified command-line interface
- **Path Configuration**: `path_config.py` - Centralized module import path management

#### **`/abstract_constraint_solver/` - Verification Algorithm Implementations**
- **Base Framework**: `base_verifier.py` - Common verifier functionality and interface
- **ABCrown Module**: `abcrown/` - Complete αβ-CROWN integration with dedicated runner
- **ERAN Module**: `eran/` - ERAN abstract interpretation integration
- **HybridZ Module**: `hybridz/` - Novel Hybrid Zonotope verification with MILP/LP backend
- **Interval Module**: `interval/` - Interval arithmetic verification methods

#### **`/input_parser/` - Specification and Data Handling**
- **Specification Parsing**: `spec.py`, `vnnlib_parser.py` - Multiple format support (VNNLIB, JSON, etc.)
- **Model Loading**: `model.py` - Neural network parsing (ONNX, PyTorch)
- **Dataset Processing**: `dataset.py` - Dataset preprocessing and normalization
- **Type Definitions**: `type.py` - Core data structures and enumerations

#### **`/bab_refinement/` - Advanced Refinement Algorithms**
- **Specification Refinement**: `bab_spec_refinement.py` - Branch-and-bound based property refinement

For directory-specific usage and advanced options, see: [`verifier/README.md`](https://github.com/doctormeeee/Abstract-Constraint-Transformer/blob/main/verifier/README.md)

### `/modules/` - External Verifier Integration
Git submodules for established verification tools:
- **ERAN**: Abstract interpretation methods (DeepPoly, DeepZono)
- **αβ-CROWN**: Complete verification with branch-and-bound
For integration details and troubleshooting, see: [`modules/README.md`](https://github.com/doctormeeee/Abstract-Constraint-Transformer/blob/main/modules/README.md)

### `/setup/` - Environment Management
Automated installation and configuration:
 For installation, environment, and troubleshooting guides, see: [`setup/README.md`](https://github.com/doctormeeee/Abstract-Constraint-Transformer/blob/main/setup/README.md)

### `/models/` and `/data/` - Test Resources
Sample models and datasets for evaluation:
 For model and dataset format details, see: [`models/README.md`](https://github.com/doctormeeee/Abstract-Constraint-Transformer/blob/main/models/README.md), [`data/README.md`](https://github.com/doctormeeee/Abstract-Constraint-Transformer/blob/main/data/README.md)