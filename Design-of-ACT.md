# Design

## Architecture and Implementation

### Overall Framework Architecture

ACT employs a modular architecture that seamlessly integrates external verification tools while introducing novel verification methods:

```
┌─────────────────────────────────────────┐
│         Unified CLI Interface           │
│       (verifier_tensorised.py)          │
└─────────────┬───────────────────────────┘
              │
┌─────────────▼───────────────────────────┐
│         Core Framework Modules          │
│  • Model/Dataset/Spec Parsing           │
│  • Parameter Unification                │
│  • Result & Statistics Reporting        │
└─────┬─────────┬───────────────────┬─────┘
      │         │                   │
┌─────▼──┐  ┌───▼────┐  ┌───────────▼────────┐
│ ERAN   │  │αβ-CROWN│  │ACT Native Verifiers│
│External│  │External│  │• Hybrid Zonotope   │
│Verifier│  │Verifier│  │• Interval Analysis │
│        │  │        │  │• Spec Refinement   │
└────────┘  └────────┘  └────────────────────┘
```

### 1. External Tool Integration

#### Design
ACT integrates established verification tools through subprocess execution while maintaining parameter compatibility and unified result interpretation.

#### `act-main` Environment and Automatic Verifier Selection
The recommended workflow is to activate the `act-main` conda environment and launch `verifier_tensorised.py` from there. The pipeline in `verifier_tensorised.py` will automatically select and activate the appropriate verifier method and its corresponding environment (such as `act-abcrown` or `act-eran`) based on the user's command-line arguments. Users do not need to manually activate `act-abcrown` or `act-eran` as all environment switching and tool invocation is handled transparently by ACT. Simply start from `act-main` and run your verification command; ACT will take care of the rest.

#### ERAN Integration Implementation
- **Subprocess Execution**: ERAN runs in isolated `act-eran` conda environment
- **Parameter Translation**: ACT parameters translated to ERAN's expected format
- **Environment Isolation**: Prevents dependency conflicts through separate conda environments

#### αβ-CROWN Integration Implementation  
- **Subprocess Execution**: αβ-CROWN runs in isolated `act-abcrown` conda environment
- **Configuration Management**: Patchwork `empty_config.yaml` generation for αβ-CROWN requirements
- **Parameter Compatibility**: Parameter names adapted from αβ-CROWN's original interface for seamless integration

#### Integration Principles
1. **Tool Preservation**: No modifications to external verification tools
2. **Environment Isolation**: Separate conda environments prevent dependency conflicts
3. **Unified Interface**: Single command-line interface for multiple backends

### 2. Hybrid Zonotope Verification (ACT Native)

#### Core Innovation
The Hybrid Zonotope method represents ACT's primary novel contribution: a tensorized verification approach with configurable MILP/LP relaxation strategies.

#### Mathematical Foundation
Hybrid Zonotopes extend traditional zonotopes with:
- **Continuous Generators** ($G^c \in \mathbb{R}^{n \times n_g}, \; \varepsilon^c \in [-1,1]^{n_g}$): Standard zonotope representation
- **Binary Generators** ($G^b \in \mathbb{R}^{n \times n_b}, \; \varepsilon^b \in \lbrace -1,1 \rbrace^{n_b}$): MILP binary variable representation  
- **Affine Constraints** ($A^c \in \mathbb{R}^{n_c \times n_g}, \; A^b \in \mathbb{R}^{n_c \times n_b}, \; b \in \mathbb{R}^{n_c}$): Linear constraint integration on $(\varepsilon^c, \varepsilon^b)$

Formally, a Hybrid Zonotope is defined as:

```math
Z = \{\, c + G^c \varepsilon^c + G^b \varepsilon^b \mid
\varepsilon^c \in [-1,1]^{n_g},\;
\varepsilon^b \in \{-1,1\}^{n_b},\;
A^c \varepsilon^c + A^b \varepsilon^b = b
\,\}
```

#### Three Core Configurations

##### 1. HybridZ-Full (Full-precision MILP)
- **Relaxation Ratio**: 0.0
- **Strategy**: All activation neurons modeled with MILP binary variables
- **Precision**: Exact for ReLU; tightest available relaxation for Sigmoid/Tanh
- **Scalability**: Limited to small networks due to MILP complexity

##### 2. HybridZ-Relaxed (Fully-relaxed LP)  
- **Relaxation Ratio**: 1.0
- **Strategy**: All activation neurons relaxed to LP constraints
- **Precision**: Over-approximation (may produce spurious counterexamples)
- **Scalability**: Handles large networks more efficiently

##### 3. HybridZ-Partial (Mixed MILP+LP)
- **Relaxation Ratio**: 0.0 < r < 1.0 (configurable)
- **Strategy**: Fraction r of neurons in each activation layer relaxed to LP continuous, (1-r) as MILP binary
- **Precision**: Balanced trade-off between exactness and scalability
- **Innovation**: Supports adaptive relaxation strategies for improved trade-offs

### 3. Specification Refinement Framework

#### Branch-and-Bound Prototype
ACT includes a prototype specification refinement framework based on Branch-and-Bound (BaB) search for ReLU networks.

#### Current Capabilities
1. **Counterexample Reasoning**: Supports counterexample candidate generation via SMT, MILP, and LP solvers.
   - Solver-produced candidates are validated on the original network to distinguish genuine counterexamples from spurious ones.  
   - Within Hybrid Zonotopes, however, back-propagating solver solutions to concrete inputs is challenging, leaving spurious-example elimination incomplete.
2. **ReLU Splitting**: Branch-and-Bound refinement is implemented via branching on unstable ReLU activations.  
   - Current heuristic: maximum-width selection.  
   - This is a baseline approach and leaves room for stronger strategies (e.g., bound tightening, scoring functions).
3. **Prototype Nature**: Demonstrates feasibility of combining Hybrid Zonotopes with BaB, but still limited in two aspects:  
   - Counterexample backtracking is incomplete.  
   - Branching heuristics are rudimentary and can be refined.

#### Future Directions
Planned improvements include more sophisticated branching heuristics, efficient pruning rules, and robust spurious counterexample elimination.


### 4. Parameter Compatibility Layer

#### Design Principle
ACT maintains parameter compatibility with external tools while providing unified interfaces across all backends.

#### Parameter Categories
1. **Core Parameters**: Shared across all verifiers (model, dataset, epsilon)
2. **Verifier-Specific**: Method selection and backend configuration
3. **ACT Innovations**: Novel parameters for Hybrid Zonotope and specification refinement

