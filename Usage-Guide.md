# Usage

## User Guide and Examples

### Basic Verification Command

Activate the main environment and run verification:

```bash
conda activate act-main
cd verifier/
python main.py [OPTIONS]
```
**Note:** Users only need to interact with the `act-main` environment. The `main.py` script will automatically activate and manage the required verifier environments (`act-abcrown`, `act-eran`) based on your chosen backend and method. There is no need to manually switch or configure these supporting environments.

## Command Line Arguments

ACT provides a comprehensive command-line interface with parameters organized into ACT native features and external tool compatibility. All parameters are designed to work seamlessly across different verification backends.



### Core Verification Parameters

```bash
--verifier {interval,eran,abcrown,hybridz}    # Verification backend selection
                                              # - interval: ACT native interval analysis
                                              # - eran: ERAN external verifier
                                              # - abcrown: αβ-CROWN external verifier  
                                              # - hybridz: ACT novel hybrid zonotope verifier

--method METHOD                               # Verification method (depends on verifier):
                                              # ERAN: deepzono, refinezono, deeppoly, refinepoly
                                              # αβ-CROWN: alpha_beta
                                              # ACT-HybridZ: hybridz, hybridz_relaxed, hybridz_relaxed_with_bab
                                              # ACT-Interval: interval

--device {cpu,cuda}                           # Computation device (default: cpu)
```

### Model and Data Parameters

```bash
--model_path PATH                             # Path to neural network model file (.onnx/.tf/.pt format supported)
--dataset {mnist,cifar10} or PATH             # Dataset name or path to CSV file
--anchor PATH                                 # Anchor dataset path for data point anchoring in specifications

--start INT                                   # Start from the i-th property in dataset (default: 0)
--end INT                                     # End with the (i-1)-th property in dataset (default: 10000)
--select_instance INT [INT ...]               # Select specific instances to verify (list of indices)
--num_outputs INT                             # Number of output classes (default: 10)

--mean FLOAT [FLOAT ...]                      # Mean values for data preprocessing normalisation
                                              # (auto-detected: MNIST=[0.1307], CIFAR10=[0.4914,0.4822,0.4465])
--std FLOAT [FLOAT ...]                       # Standard deviation for data preprocessing normalisation  
                                              # (auto-detected: MNIST=[0.3081], CIFAR10=[0.2023,0.1994,0.2010])
```

### Specification Parameters

```bash
--spec_type {local_lp,local_vnnlib,set_vnnlib,set_box}
                                              # Verification specification type:
                                              # - local_lp: Lp norm around data points
                                              # - local_vnnlib: VNNLIB with anchor points  
                                              # - set_vnnlib: Set-based VNNLIB (e.g., AcasXu)
                                              # - set_box: Box constraints

--norm {1,2,inf}                              # Lp-norm for epsilon perturbation (default: inf)
--epsilon FLOAT                               # Perturbation bound (Lp norm)
--epsilon_min FLOAT                           # Minimum perturbation bound (default: 0.0)

--robustness_type {verified-acc,runnerup,clean-acc,specify-target,all-positive}
                                              # Robustness verification target:
                                              # - verified-acc: Verify against all labels
                                              # - runnerup: Verify against runner-up labels only

--vnnlib_path PATH                            # Path to VNNLIB specification file
--vnnlib_path_prefix PATH                     # Prefix for VNNLIB specification paths
--input_lb FLOAT [FLOAT ...]                  # Lower bounds for set-based input specification  
--input_ub FLOAT [FLOAT ...]                  # Upper bounds for set-based input specification
```

### ACT Hybrid Zonotope Parameters (Novel Features)

```bash
--relaxation_ratio FLOAT                      # ACT Hybrid Zonotope relaxation ratio (default: 1.0)
                                              # - 0.0: Full-precision MILP
                                              # - 1.0: Fully-relaxed LP
                                              # - 0.0~1.0: Partially-relaxed MILP+LP
                                              # Note: hybridz_relaxed_with_bab forces 1.0

--enable_generator_merging                    # ACT parallel generator merging optimization in final 
                                              # linear layer (disabled by default for performance)

--cosine_threshold FLOAT                      # ACT Cosine similarity threshold for parallel generator 
                                              # detection (default: 0.95, range: 0.0-1.0)
```

### ACT Specification Refinement Parameters (Branch-and-Bound)

```bash
--enable_spec_refinement                      # Enable specification refinement BaB verification
                                              # Automatically triggers when initial verification returns UNKNOWN/UNSAT

--bab_max_depth INT                           # Maximum search depth (default: 8)
--bab_max_subproblems INT                     # Maximum number of subproblems (default: 500)
--bab_time_limit FLOAT                        # Time limit in seconds (default: 300.0)
--bab_split_tolerance FLOAT                   # Split tolerance (default: 1e-6)
--bab_verbose                                 # Enable verbose output (default: True)
```

## Verification Examples

### Simplified CLI Examples (Using Configuration Defaults)

With the default configuration system in `configs/`, verification can be run with minimal parameters. Appropriate defaults are automatically loaded based on the verifier, method, and dataset combination.

```bash
# αβ-CROWN verification - minimal parameters
python main.py \
    --verifier abcrown \
    --method alpha_beta \
    --model_path ../models/Sample_models/CIFAR10/small_relu_cifar10_cnn_model_1.onnx \
    --dataset cifar10 \
    --epsilon 0.01 \
    --start 0 \
    --end 1

# HybridZ verification with BaB - minimal parameters
python main.py \
    --verifier hybridz \
    --method hybridz_relaxed \
    --model_path ../models/Sample_models/MNIST/small_relu_mnist_cnn_model_1.onnx \
    --dataset mnist \
    --epsilon 0.01 \
    --start 0 \
    --end 5

# ERAN verification - minimal parameters
python main.py \
    --verifier eran \
    --method deeppoly \
    --model_path ../models/Sample_models/MNIST/small_relu_mnist_cnn_model_1.onnx \
    --dataset mnist \
    --epsilon 0.01 \
    --start 0 \
    --end 10
```

**Note**: The above examples use configuration defaults for `mean`, `std`, `norm`, `spec_type`, and other common parameters. This reduces CLI complexity while preserving full functionality.

### Detailed CLI Examples (Full Parameter Control)

For advanced usage or custom datasets, any default parameter can be overridden:

### 1. ERAN Verifier (External Tool Integration)

**Supported Datasets**: Torchvision datasets (`mnist`, `cifar10`)  
**Methods**: `deepzono`, `refinezono`, `deeppoly`, `refinepoly`  

```bash
# MNIST with DeepPoly
python main.py \
    --verifier eran \
    --method deeppoly \
    --model_path ../models/Sample_models/MNIST/small_relu_mnist_cnn_model_1.onnx \
    --dataset mnist \
    --spec_type local_lp \
    --start 0 \
    --end 10 \
    --epsilon 0.01 \
    --norm inf \
    --mean 0.1307 \
    --std 0.3081

# CIFAR-10 with DeepZono
python main.py \
    --verifier eran \
    --method deepzono \
    --model_path ../models/Sample_models/CIFAR10/small_relu_cifar10_cnn_model_1.onnx \
    --dataset cifar10 \
    --spec_type local_lp \
    --start 0 \
    --end 5 \
    --epsilon 0.01 \
    --norm inf \
    --mean 0.4914 0.4822 0.4465 \
    --std 0.2023 0.1994 0.2010
```

### 2. αβ-CROWN Verifier (External Tool Integration)

**Supported Datasets**: Torchvision datasets (`mnist`, `cifar`)  
**Methods**: `alpha_beta`  

```bash
# MNIST with Alpha-Beta-Crown
python main.py \
    --verifier abcrown \
    --method alpha_beta \
    --model_path ../models/Sample_models/MNIST/small_relu_mnist_cnn_model_1.onnx \
    --dataset mnist \
    --spec_type local_lp \
    --start 0 \
    --end 10 \
    --epsilon 0.1 \
    --norm inf \
    --mean 0.1307 \
    --std 0.3081
```

### 3. HybridZ Verifier (ACT Native Implementation)

**Supported Datasets**: 
- Torchvision: `mnist`, `cifar10`
- CSV files: `--dataset path/to/file.csv`
- VNNLIB: `--vnnlib_path path/to/file.vnnlib`

**Methods Available**:
- `hybridz` → **HybridZ-Full** (Full-precision MILP)
- `hybridz_relaxed --relaxation_ratio 1.0` → **HybridZ-Relaxed** (Fully-relaxed LP)
- `hybridz_relaxed --relaxation_ratio 0.5` → **HybridZ-Partial** (Partial relaxation MILP+LP)
- `hybridz_relaxed_with_bab --enable_spec_refinement` → **HybridZ+BaB** (With specification refinement)

#### 3.1 HybridZ with Torchvision Datasets

```bash
# HybridZ-Full: MNIST verification
python main.py \
    --verifier hybridz \
    --method hybridz \
    --model_path ../models/Sample_models/MNIST/small_relu_mnist_cnn_model_1.onnx \
    --dataset mnist \
    --spec_type local_lp \
    --start 0 \
    --end 1 \
    --epsilon 0.01 \
    --norm inf \
    --mean 0.1307 \
    --std 0.3081

# HybridZ-Relaxed: CIFAR-10 verification  
python main.py \
    --verifier hybridz \
    --method hybridz_relaxed \
    --model_path ../models/Sample_models/CIFAR10/small_relu_cifar10_cnn_model_1.onnx \
    --dataset cifar10 \
    --spec_type local_lp \
    --start 0 \
    --end 5 \
    --epsilon 0.001 \
    --norm inf \
    --relaxation_ratio 1.0 \
    --mean 0.4914 0.4822 0.4465 \
    --std 0.2023 0.1994 0.2010

# HybridZ-Partial: Mixed MILP+LP with 50% relaxation
python main.py \
    --verifier hybridz \
    --method hybridz_relaxed \
    --model_path ../models/Sample_models/MNIST/small_relu_mnist_cnn_model_1.onnx \
    --dataset mnist \
    --spec_type local_lp \
    --start 0 \
    --end 5 \
    --epsilon 0.01 \
    --norm inf \
    --relaxation_ratio 0.5 \
    --mean 0.1307 \
    --std 0.3081
```

#### 3.2 HybridZ with CSV Files

```bash
# CSV-based batch verification
python main.py \
    --verifier hybridz \
    --method hybridz \
    --model_path ../models/Sample_models/MNIST/small_relu_mnist_cnn_model_1.onnx \
    --dataset ../data/MNIST_csv/mnist_first_100_samples.csv \
    --spec_type local_lp \
    --start 0 \
    --end 10 \
    --epsilon 0.01 \
    --norm inf \
    --mean 0.1307 \
    --std 0.3081
```

#### 3.3 HybridZ with VNNLIB Specifications

```bash
# Local VNNLIB with anchor points
python main.py \
    --verifier hybridz \
    --method hybridz \
    --model_path ../models/Sample_models/MNIST/small_relu_mnist_cnn_model_1.onnx \
    --vnnlib_path ../data/vnnlib/local_vnnlib_example.vnnlib \
    --spec_type local_vnnlib \
    --anchor ../data/anchor/mnist_csv.csv

# Set-based VNNLIB verification
python main.py \
    --verifier hybridz \
    --method hybridz_relaxed \
    --model_path ../models/Sample_models/MNIST/small_relu_mnist_cnn_model_1.onnx \
    --vnnlib_path ../data/vnnlib/set_vnnlib_example.vnnlib \
    --spec_type set_vnnlib \
    --relaxation_ratio 1.0
```

#### 3.4 HybridZ+BaB Specification Refinement

```bash
# HybridZ with BaB specification refinement
python main.py \
    --verifier hybridz \
    --method hybridz_relaxed_with_bab \
    --model_path ../models/Sample_models/MNIST/small_relu_mnist_cnn_model_1.onnx \
    --dataset mnist \
    --spec_type local_lp \
    --start 0 \
    --end 5 \
    --epsilon 0.01 \
    --norm inf \
    --enable_spec_refinement \
    --bab_max_depth 8 \
    --bab_max_subproblems 500 \
    --bab_time_limit 300 \
    --mean 0.1307 \
    --std 0.3081
```

## Parameter Compatibility

- **ERAN Verifier**: Supports datasets: `mnist`, `cifar10`, `acasxu`. Does not support specification refinement BaB.
- **αβ-CROWN Verifier**: Supports datasets: `mnist`, `cifar`, `eran`. Supports BaB.
- **ACT Interval Verifier**: Supports all datasets and all ACT native features including BaB-based specification refinement.
- **ACT Hybrid Zonotope Verifier**: Supports all datasets and all ACT native features. Specification refinement BaB only available with `hybridz_relaxed_with_bab` method.

## CSV File Format

For custom datasets, use CSV format with the following structure:
```csv
# Each row: label,pixel_1,pixel_2,...,pixel_n
7,0.1,0.2,0.3,...,0.8
2,0.2,0.1,0.4,...,0.9
```