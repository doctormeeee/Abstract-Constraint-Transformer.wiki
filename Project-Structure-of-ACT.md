# Project Structure

## Complete Project Directory Guide

```
Abstract-Constraint-Transformer/
├── README.md                           # This file - comprehensive project documentation
├── .gitmodules                         # Git submodule configuration for ERAN and αβ-CROWN
├── .gitignore                          # Git ignore patterns for Python, conda environments, etc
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
│   ├── base_verifier.py                # Base verifier class with common functionality
│   ├── eran_verifier.py                # ERAN integration and execution wrapper
│   ├── abcrown_verifier.py             # αβ-CROWN integration and execution wrapper
│   ├── interval_verifier.py            # ACT Interval verification implementation
│   ├── hybridz_verifier.py             # ACT Hybrid Zonotope verification implementation
│   ├── hybridz_transformers.py         # Hybrid Zonotope abstract transformer classes
│   ├── hybridz_operations.py           # Hybrid Zonotope operation methods
│   ├── abcrown_runner.py               # Legacy αβ-CROWN runner (deprecated)
│   ├── bab_spec_refinement.py          # Branch-and-bound specification refinement
│   ├── dataset.py                      # Dataset loading and preprocessing utilities
│   ├── model.py                        # Neural network model loading and parsing
│   ├── spec.py                         # Specification handling (VNNLIB, local robustness)
│   ├── type.py                         # Type definitions and data structures
│   ├── vnnlib_parser.py                # VNNLIB specification format parser
│   └── empty_config.yaml               # Required configuration file for αβ-CROWN backend operation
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

### `/verifier/` - Core Verification Framework
The main verification engine containing:
- **Entry Point**: `main.py` - Unified command-line interface
- **Modular Verifiers**: `base_verifier.py`, `eran_verifier.py`, `abcrown_verifier.py`, `interval_verifier.py`, `hybridz_verifier.py` - Separate verifier implementations
- **Core Algorithms**: `hybridz_transformers.py`, `hybridz_operations.py` - Novel Hybrid Zonotope implementation
- **Specification Refinement**: `bab_spec_refinement.py` - Prototype Branch-and-Bound based specification refinement
- **External Integration**: `abcrown_runner.py` - Legacy αβ-CROWN wrapper (deprecated)
- **Specification Handling**: `spec.py`, `vnnlib_parser.py` - Multiple format support
- **Model & Dataset**: `model.py`, `dataset.py` - Neural network parsing and dataset preprocessing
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