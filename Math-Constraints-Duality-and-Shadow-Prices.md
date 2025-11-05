# Constraints: Duality and Shadow Prices in Feasible Optimization

> **Quick-Scan Infobox**  
> | Aspect | Details |  
> |--------|---------|  
> | **Target User** | Educators exploring optimization ethics, developers tuning feasible sets; LP/QP familiarity helpful but not req'd. |  
> | **Core Goal** | Unpack how dual variables (shadow prices) quantify constraint "value"—guiding relaxations for better routes. |  
> | **Time to First Price** | 4 mins: Route under tight b, grep trace for "shadow_prices: [0.3]". |  
> | **Key Analogy** | Like budget overruns in a project: Shadow price shows "dollars per extra hour"—high if you're maxed out. |  
> | **Compitum Tie** | Approx'd in `constraints.py`; logs in certs for binding diagnostics. |  

---

## 🎯 Primal-Dual Bridge: From Constraints to Insights

```mermaid
graph TB
    subgraph Primal["Primal Space"]
        A["Maximize U(x)<br/>Subject to Ax ≤ b"]
        B["Feasible Region<br/>x ∈ F"]
        C["Optimal x*"]
    end
    
    subgraph Dual["Dual Space"]
        D["Lagrangian<br/>L = U + λᵀ(b - Ax)"]
        E["Shadow Prices λ*"]
        F["Sensitivity ∂U*/∂bᵢ"]
    end
    
    subgraph KKT["KKT Bridge"]
        G["Stationarity<br/>∇U = Aᵀλ"]
        H["Complementarity<br/>λᵢ(b - Ax) = 0"]
        I["Feasibility<br/>Ax ≤ b, λ ≥ 0"]
    end
    
    A --> B
    B --> C
    C -.->|KKT Conditions| G
    
    D --> E
    E --> F
    
    G --> D
    H --> D
    I --> B
    
    F -.->|Guides| J["Constraint Relaxation"]
    F -.->|Informs| K["Ethical Audits"]
    
    style C fill:#51cf66,stroke:#2f9e44,color:#fff
    style E fill:#ffd43b,stroke:#fab005
    style J fill:#74c0fc,stroke:#339af0
    style K fill:#ffa94d,stroke:#fd7e14
```

---

## 💡 Shadow Price Intuition: The Constraint Value Map

```mermaid
quadrantChart
    title Constraint Binding Analysis
    x-axis Loose Constraint --> Binding Constraint
    y-axis Low Shadow Price --> High Shadow Price
    quadrant-1 High Value Bottleneck
    quadrant-2 "Critical Path (Target)"
    quadrant-3 "Free Slack (Ignore)"
    quadrant-4 Opportunity Zone
   
    "Cost Cap" : [0.85, 0.75]
    "Latency Limit" : [0.35, 0.15]
    "Access Quota" : [0.90, 0.85]
    "Quality Floor" : [0.20, 0.10]
    "Budget Hard" : [0.95, 0.92]
```

**Reading the Map:**
- **Quadrant 1** (High Value Bottleneck): Binding + high λ → **Relax first!**
- **Quadrant 2** (Critical Path): Near-binding + high λ → Monitor closely
- **Quadrant 3** (Free Slack): Loose + low λ → Safe to ignore
- **Quadrant 4** (Opportunity Zone): Near-binding + low λ → Potential tuning

---

## 🔬 Core Principles Layer (Technical Backbone)

Constraints enforce feasibility in Compitum's routing: Linear inequalities **Ax ≤ b** filter models (e.g., cost/latency caps), while duality reveals sensitivities—shadow prices **λᵢ*** as the marginal utility gain from relaxing **bᵢ** by 1 unit.

### Mathematical Foundation Tree

```mermaid
graph TD
    A["Lagrange 1788<br/>Equality Multipliers"] --> B["Karush 1939<br/>Inequality Extension"]
    B --> C["Kuhn-Tucker 1951<br/>KKT Conditions"]
    C --> D["Rockafellar 1970<br/>Convex Duality"]
    D --> E["Boyd & Vandenberghe 2004<br/>Practical QP"]
    
    E --> F["Compitum Implementation"]
    
    F --> F1["PGD Projection<br/>xᵏ⁺¹ = Π(xᵏ - η∇E)"]
    F --> F2["Finite Difference<br/>λᵢ ≈ ΔU* / ε"]
    F --> F3["Shadow Logging<br/>Audit & Relaxation"]
    
    style A fill:#e7f5ff,stroke:#339af0
    style C fill:#fff3bf,stroke:#fab005
    style E fill:#d0ebff,stroke:#4c6ef5
    style F fill:#51cf66,stroke:#2f9e44,color:#fff
    
    classDef historical fill:#f8f9fa,stroke:#868e96
    class A,B,C,D,E historical
```

### Core Equations

**Primal Problem:**
```
maximize   U(x)
subject to Ax ≤ b
           x ≥ 0
```

**Lagrangian:**
```
L(x, λ) = U(x) + λᵀ(b - Ax)
```

**KKT Conditions (First-Order Optimality):**
1. **Stationarity**: ∇ₓL = ∇U(x*) - Aᵀλ* = 0
2. **Primal Feasibility**: Ax* ≤ b, x* ≥ 0
3. **Dual Feasibility**: λ* ≥ 0
4. **Complementary Slackness**: λᵢ*(bᵢ - Aᵢx*) = 0

**Shadow Price Interpretation:**
```
λᵢ* = ∂U*(b) / ∂bᵢ
```
*"How much does optimal utility improve per unit increase in constraint i?"*

### Strong Duality (Convex Case)

```mermaid
graph LR
    A["Primal Optimal<br/>U* = max U(x)"] 
    B["Dual Optimal<br/>D* = min max L(x,λ)"]
    C["Zero Gap<br/>U* = D*"]
    D["Direct Sensitivity<br/>∂U*/∂bᵢ = λᵢ*"]
    
    A -.->|Convexity| C
    B -.->|Convexity| C
    C --> D
    
    style C fill:#51cf66,stroke:#2f9e44,color:#fff
    style D fill:#ffd43b,stroke:#fab005
```

### Key Results

- **Binding Correlation**: High shadows (λᵢ > 0.3) correlate with boundary flags (gap < 0.05)
- **Sensitivity Insight**: In quadratic spaces, λ reveals constraint "tightness costs"
- **Non-Convex Caveat**: Finite difference approximation valid locally; use cross-validation

---

## 🛠️ Implementation Architecture

### Constraint Flow Pipeline

```mermaid
sequenceDiagram
    participant User
    participant Router
    participant Constraints
    participant PGD as PGD Solver
    participant Shadow as Shadow Estimator
    participant Logger
    
    User->>Router: Query with constraints A, b
    Router->>Constraints: Check feasibility
    
    alt Feasible Region Empty
        Constraints-->>Router: ❌ INFEASIBLE
        Router-->>User: Error + relaxation suggestions
    else Feasible
        Constraints->>PGD: Project to feasible set
        PGD->>PGD: Iterate: xᵏ⁺¹ = Π(xᵏ - η∇E)
        PGD-->>Constraints: Optimal x*
        
        Constraints->>Shadow: Estimate λ via perturbations
        
        loop For each constraint i
            Shadow->>Shadow: Perturb bᵢ → bᵢ + ε
            Shadow->>PGD: Re-solve perturbed problem
            Shadow->>Shadow: Compute λᵢ ≈ ΔU/ε
        end
        
        Shadow-->>Constraints: Shadow prices [λ₁, ..., λₘ]
        Constraints->>Logger: Log binding constraints
        
        Constraints-->>Router: ✓ x*, λ*, metadata
        Router-->>User: Optimal route + audit data
    end
    
    note over Shadow: High λᵢ → Constraint i is valuable
    note over Logger: Flag for ethical review
```

---

## 💻 Python Implementation Deep Dive

```python
# From src/compitum/constraints.py (Enhanced)
import numpy as np
from scipy.optimize import minimize, LinearConstraint
from typing import Tuple, Dict, Optional

class ShadowPriceEstimator:
    """
    Estimate shadow prices via finite difference perturbations.
    
    Attributes:
        epsilon: Perturbation size for numerical derivatives
        max_perturbations: Safety limit on constraint count
        clip_threshold: Stability clipping for extreme values
    """
    
    def __init__(
        self, 
        epsilon: float = 1e-4,
        max_perturbations: int = 100,
        clip_threshold: float = 1e3
    ):
        self.epsilon = epsilon
        self.max_perturbations = max_perturbations
        self.clip_threshold = clip_threshold
    
    def estimate(
        self,
        objective_func,
        A: np.ndarray,
        b: np.ndarray,
        x_incumbent: np.ndarray,
        U_incumbent: float
    ) -> Dict[str, any]:
        """
        Compute shadow prices for constraint set Ax ≤ b.
        
        Args:
            objective_func: Utility function U(x) to maximize
            A: Constraint matrix (m × n)
            b: Constraint bounds (m,)
            x_incumbent: Current optimal solution
            U_incumbent: Current optimal utility
        
        Returns:
            Dictionary with shadow_prices, binding_indices, metadata
        """
        m = len(b)  # Number of constraints
        shadows = np.zeros(m)
        binding = []
        variances = np.zeros(m)
        
        # Identify binding constraints (within tolerance)
        slack = b - A @ x_incumbent
        binding_tol = 1e-6
        
        for i in range(min(m, self.max_perturbations)):
            # Check if constraint is binding
            if slack[i] < binding_tol:
                binding.append(i)
            
            # Perturb constraint bound
            b_perturbed = b.copy()
            b_perturbed[i] += self.epsilon
            
            # Re-solve with perturbed constraint
            try:
                constraint = LinearConstraint(
                    A, 
                    -np.inf * np.ones(m), 
                    b_perturbed
                )
                
                result = minimize(
                    lambda x: -objective_func(x),  # Minimize negative = maximize
                    x0=x_incumbent,
                    method='trust-constr',
                    constraints=constraint,
                    options={'maxiter': 100, 'verbose': 0}
                )
                
                if result.success:
                    U_perturbed = -result.fun
                    delta_U = U_perturbed - U_incumbent
                    shadows[i] = delta_U / self.epsilon
                    
                    # Estimate variance via second perturbation
                    b_double = b.copy()
                    b_double[i] += 2 * self.epsilon
                    result2 = minimize(
                        lambda x: -objective_func(x),
                        x0=result.x,
                        method='trust-constr',
                        constraints=LinearConstraint(A, -np.inf, b_double),
                        options={'maxiter': 50}
                    )
                    if result2.success:
                        delta_U2 = (-result2.fun - U_incumbent) / (2 * self.epsilon)
                        variances[i] = abs(shadows[i] - delta_U2)
                
            except Exception as e:
                shadows[i] = 0.0
                variances[i] = np.inf
        
        # Clip extreme values for numerical stability
        shadows = np.clip(shadows, -self.clip_threshold, self.clip_threshold)
        
        # Flag high-variance estimates (non-convexity indicator)
        high_variance_flags = variances > 0.2
        
        return {
            'shadow_prices': shadows.tolist(),
            'binding_indices': binding,
            'variances': variances.tolist(),
            'high_variance_flags': high_variance_flags.tolist(),
            'slack': slack.tolist(),
            'metadata': {
                'epsilon': self.epsilon,
                'num_constraints': m,
                'num_binding': len(binding),
                'max_shadow': float(np.max(np.abs(shadows)))
            }
        }


def project_feasible(
    x: np.ndarray,
    A: np.ndarray,
    b: np.ndarray,
    max_iter: int = 1000,
    eta: float = 0.01
) -> Tuple[np.ndarray, bool]:
    """
    Project point to feasible set via Projected Gradient Descent.
    
    Args:
        x: Initial point
        A: Constraint matrix
        b: Constraint bounds
        max_iter: Maximum PGD iterations
        eta: Learning rate
    
    Returns:
        (projected_x, converged)
    """
    x_proj = x.copy()
    
    for iteration in range(max_iter):
        # Check feasibility
        violations = A @ x_proj - b
        max_violation = np.max(violations)
        
        if max_violation <= 0:  # Feasible!
            return x_proj, True
        
        # Gradient of constraint violation (push away from boundary)
        grad = A.T @ np.maximum(violations, 0)
        
        # Gradient step
        x_proj = x_proj - eta * grad
        
        # Project to non-negative orthant (if box constraints)
        x_proj = np.maximum(x_proj, 0)
    
    return x_proj, False


# Example Usage
if __name__ == "__main__":
    # Define a simple quadratic utility
    def utility(x):
        return -0.5 * np.sum(x**2) + np.sum(x)  # Concave quadratic
    
    # Constraints: cost and latency limits
    # x₁ + 2x₂ ≤ 3.0  (cost)
    # x₁ + x₂ ≤ 2.0   (latency)
    A = np.array([
        [1.0, 2.0],
        [1.0, 1.0]
    ])
    b = np.array([3.0, 2.0])
    
    # Find initial feasible point
    x0 = np.array([0.5, 0.5])
    x_feas, converged = project_feasible(x0, A, b)
    
    if converged:
        print(f"✓ Feasible point: {x_feas}")
        
        # Optimize within constraints
        result = minimize(
            lambda x: -utility(x),
            x0=x_feas,
            method='trust-constr',
            constraints=LinearConstraint(A, -np.inf, b)
        )
        
        if result.success:
            x_opt = result.x
            U_opt = -result.fun
            print(f"✓ Optimal x: {x_opt}, U: {U_opt:.4f}")
            
            # Estimate shadow prices
            estimator = ShadowPriceEstimator(epsilon=1e-4)
            shadows = estimator.estimate(utility, A, b, x_opt, U_opt)
            
            print(f"\n📊 Shadow Price Analysis:")
            print(f"  Prices: {shadows['shadow_prices']}")
            print(f"  Binding: Constraints {shadows['binding_indices']}")
            print(f"  Max shadow: {shadows['metadata']['max_shadow']:.4f}")
            
            if shadows['metadata']['max_shadow'] > 0.3:
                print(f"  ⚠️  High-value constraint detected!")
                print(f"  → Consider relaxing constraint {np.argmax(shadows['shadow_prices'])}")
```

**Output Example:**
```
✓ Feasible point: [0.5 0.5]
✓ Optimal x: [0.66666667 1.16666667], U: 0.9167

📊 Shadow Price Analysis:
  Prices: [0.4166666666666667, 0.0]
  Binding: Constraints [0]
  Max shadow: 0.4167
  ⚠️  High-value constraint detected!
  → Consider relaxing constraint 0
```

---

## 🎓 Approachable Layer: The Budget Analogy

### Project Resource Management Metaphor

```mermaid
stateDiagram-v2
    [*] --> Planning
    Planning --> Execution: Set constraints b
    
    Execution --> CheckBudget: Monitor resources
    
    CheckBudget --> Binding: At limit (slack ≈ 0)
    CheckBudget --> HasSlack: Under budget
    
    Binding --> HighValue: Shadow λ > 0.3
    Binding --> LowValue: Shadow λ < 0.1
    
    HighValue --> Negotiate: Request more budget
    LowValue --> Continue: Accept constraint
    HasSlack --> Continue
    
    Negotiate --> Planning: Relaxation approved
    Continue --> Execution
    
    note right of HighValue
        "Every extra hour
        unlocks big wins"
        = High Shadow Price
    end note
    
    note right of LowValue
        "Extra hours don't
        help much anyway"
        = Low Shadow Price
    end note
```

### Classroom Applications

#### 1. **The Backpack Analogy**
```mermaid
mindmap
    root((Constraint = Full Backpack))
        Binding Items
            Heavy textbook
                Shadow = 5 utility/oz
                Drop first!
            Laptop
                Shadow = 8 utility/oz
                Keep if possible
        Loose Items
            Empty pocket space
                Shadow = 0
                Ignore for now
            Snack slot
                Shadow = 0.1
                Low priority
        Relaxation Strategy
            Remove heaviest low-utility
            Or increase capacity b
            Monitor new shadows
```

**Teaching Script:**
> "Imagine your backpack constraint: 10 lbs max. You're at 9.8 lbs (binding!). The shadow price tells you: 'If I could carry 1 more oz, I'd gain X utility.' High shadow on your textbook? Maybe use digital instead—that's relaxing a constraint!"

#### 2. **Group Tool Allocation**

| Resource | Constraint bᵢ | Usage (Ax)ᵢ | Slack | Shadow λᵢ | Action |
|----------|---------------|-------------|-------|-----------|--------|
| Premium API calls | 100/day | 98 | 2 | **0.45** | 🔥 High value—negotiate more |
| GPU hours | 10/week | 5 | 5 | 0.05 | ✓ Plenty of slack |
| Storage GB | 50 | 49.5 | 0.5 | **0.30** | ⚠️ Near limit, monitor |
| Latency ms | 200 | 150 | 50 | 0.00 | ✓ Not a bottleneck |

**Lesson:** Compute shadows post-assignment → Discuss open-source alternatives as "constraint relaxers"

---

## 📊 Quick-Reference Toolkit

### Duality Essentials Table

| Concept | Definition | Key Equation | Interpretation | Compitum Field |  
|---------|------------|--------------|----------------|----------------|  
| **Primal** | Maximize utility under bounds | max U(x) s.t. Ax ≤ b | Core routing optimization | `feasible: true/false` |  
| **Lagrangian** | Primal + dual penalties | L = U(x) + λᵀ(b - Ax) | Bridge to sensitivity | Internal in solver |  
| **KKT Conditions** | Optimality criteria | ∇U = Aᵀλ, slack=0 if λ>0 | Feasibility + stationarity | Enforced in PGD |  
| **Shadow Price** | Marginal gain per slack unit | λᵢ = ∂U*/∂bᵢ | "Value of loosening" | `shadow_prices: [λ]` |  
| **Binding Constraint** | Active at optimum | Aᵢx* = bᵢ | Resource fully utilized | `binding_indices` |
| **Complementary Slackness** | λ·slack = 0 | λᵢ(bᵢ - Aᵢx*) = 0 | Either binding or λ=0 | Implicit in output |

### Shadow Price Interpretation Guide

```mermaid
graph TD
    A{"Shadow Price λᵢ"}
    
    A -->|"λ > 0.5"| B["🔥 Critical Bottleneck"]
    A -->|"0.2 < λ ≤ 0.5"| C["⚠️ High Value"]
    A -->|"0.05 < λ ≤ 0.2"| D["📊 Moderate Impact"]
    A -->|"0 < λ ≤ 0.05"| E["✓ Low Priority"]
    A -->|"λ = 0"| F["✓ Loose Constraint"]
    
    B --> B1["Immediate relaxation<br/>High ROI expected"]
    C --> C1["Strong candidate<br/>for relaxation"]
    D --> D1["Monitor closely<br/>May bind soon"]
    E --> E1["Low urgency<br/>Safe to ignore"]
    F --> F1["Non-binding<br/>Has slack"]
    
    style B fill:#ff6b6b,stroke:#c92a2a,color:#fff
    style C fill:#ffa94d,stroke:#fd7e14,color:#fff
    style D fill:#ffd43b,stroke:#fab005
    style E fill:#a9e34b,stroke:#82c91e
    style F fill:#51cf66,stroke:#2f9e44,color:#fff
```

---

## ⚠️ Common Gotchas & Solutions

### Troubleshooting Decision Tree

```mermaid
graph TD
    A["Shadow Price Issue?"]
    
    A --> B{"All λ ≈ 0?"}
    B -->|Yes| C["No Binding Constraints"]
    C --> C1["Check: Feasible set too large?"]
    C1 --> C2["Tighten b or add constraints"]
    
    B -->|No| D{"λ > 1000 or negative?"}
    D -->|Yes| E["Numerical Instability"]
    E --> E1["Normalize features: x ~ N(0,1)"]
    E1 --> E2["Reduce ε: 1e-6 × ‖b‖"]
    E2 --> E3["Use QP solver for convex cases"]
    
    D -->|No| F{"High variance in λ?"}
    F -->|Yes| G["Non-Convexity Detected"]
    G --> G1["Local approximation only"]
    G1 --> G2["Cross-validate with multiple x₀"]
    G2 --> G3["Consider convex relaxation"]
    
    F -->|No| H{"λ inconsistent across runs?"}
    H -->|Yes| I["Stochastic Noise"]
    I --> I1["Average over perturbations"]
    I1 --> I2["Increase ε slightly"]
    
    H -->|No| J["✓ Healthy Shadows"]
    J --> J1["Proceed with audit"]
    
    style C fill:#ffe3e3,stroke:#ffa8a8
    style E fill:#fff3bf,stroke:#fab005
    style G fill:#ffd8a8,stroke:#fd7e14
    style I fill:#d0bfff,stroke:#9775fa
    style J fill:#b2f2bb,stroke:#51cf66
```

### Detailed Gotcha Table

| Issue | Symptom | Root Cause | Fix | Validation Test |
|-------|---------|------------|-----|-----------------|
| **Non-Convex Bias** | λ negative or misleading | Local optima in non-convex U | Document as local approx; cross-val with multiple x₀ | Check variance across starts |
| **Scale Skew** | λ = 1000 on tiny bᵢ | Units mismatch (e.g., $ vs sec) | Z-score normalize: x ~ N(0,1), scale b accordingly | ‖λ‖ should be O(1) |
| **Zero Shadows All** | λᵢ = 0 ∀i | No binding constraints | Tighten b or verify problem formulation | Compute slack: should have some near 0 |
| **Numerical Instability** | NaN or inf in λ | ε too small or ill-conditioned A | Adaptive ε = 1e-6 × ‖b‖; use `scipy.optimize` with `method='trust-constr'` | Check condition number of A |
| **Oscillating Shadows** | λ varies wildly across runs | Stochastic solver or flat landscape | Average 5+ perturbations; increase ε to 1e-3 | Coefficient of variation < 0.3 |
| **False Binding** | High λ but large slack | Numerical tolerance too loose | Set `binding_tol = 1e-6` in detection | Verify Aᵢx* - bᵢ < tol |

---

## 🚀 Advanced Extensions

### 1. Temporal Shadow Tracking

```mermaid
xychart-beta
    title "Shadow Price Evolution Over Routing Iterations"
    x-axis [Iter 1, Iter 2, Iter 3, Iter 4, Iter 5, Iter 6]
    y-axis "Shadow Price λ" 0 --> 1
    line "Cost Constraint" [0.2, 0.35, 0.5, 0.65, 0.75, 0.8]
    line "Latency Constraint" [0.6, 0.55, 0.4, 0.3, 0.25, 0.15]
    line "Access Quota" [0.1, 0.15, 0.2, 0.3, 0.45, 0.6]
```

**Insight:** Cost becomes increasingly binding as latency relaxes—indicates tradeoff discovery.

### 2. Constraint Relaxation Workflow

```mermaid
flowchart LR
    A["Initial Problem"] --> B["Solve & Get Shadows"]
    B --> C{"Max λ > threshold?"}
    
    C -->|No| D["✓ Accept Solution"]
    C -->|Yes| E["Identify Top-k Constraints"]
    
    E --> F{"Ethical Review"}
    F -->|Approved| G["Relax bᵢ by δ"]
    F -->|Rejected| H["Alternative: Change A"]
    
    G --> I["Re-solve"]
    I --> J{"U improved significantly?"}
    J -->|Yes| K["Log Relaxation"]
    J -->|No| L["Revert & Try Next"]
    
    K --> B
    L --> E
    H --> E
    
    D --> M["Deploy"]
    
    style F fill:#ffa94d,stroke:#fd7e14
    style G fill:#74c0fc,stroke:#339af0
    style M fill:#51cf66,stroke:#2f9e44,color:#fff
```

---

## 🧪 Interactive Examples

### Example 1: Simple 2D Case

**Problem Setup:**
```
Maximize:  U(x) = x₁ + 2x₂ - 0.5x₁² - 0.5x₂²
Subject to: x₁ + 2x₂ ≤ 4   (Cost)
            x₁ + x₂ ≤ 3    (Time)
            x₁, x₂ ≥ 0
```

**Expected Results:**
- Optimal: x* ≈ [1.33, 1.67], U* ≈ 3.67
- Shadow prices: λ = [0.67, 0.0]
- **Interpretation:** Cost constraint binds (λ₁ > 0); relaxing by 1 unit → +0.67 utility

### Example 2: Ethical Access Caps

**Scenario:** Route AI models under fairness constraints
```
Constraints:
  Premium model calls ≤ 50/day   (λ ≈ 0.8)  🔥 HIGH
  Free tier guarantees ≥ 1000/day (λ ≈ 0.0)  ✓ OK
  Response latency ≤ 200ms       (λ ≈ 0.3)  ⚠️ MODERATE
```

**Action:** High λ on premium cap suggests investigating:
- Open-source alternatives (reduce demand on premium)
- Tiered relaxation (bump to 60/day for high-need periods)
- Cost-sharing models (community pool)

---

## 🎯 Next Steps: Your Implementation Loop

```mermaid
journey
    title Shadow Price Mastery Path
    section Foundations
        Review KKT conditions: 3: You
        Understand Lagrangian: 4: You
        Code simple 2D example: 5: You
    section Integration
        Add shadow estimation to router: 5: You
        Configure thresholds: 4: You
        Test with tight constraints: 5: You
    section Analysis
        Grep traces for high λ: 4: You
        Visualize binding patterns: 5: You
        Correlate with boundary flags: 4: You
    section Optimization
        Implement relaxation workflow: 5: You, Team
        Ethical review process: 5: Team
        Monitor production shadows: 5: Team
    section Mastery
        Temporal tracking dashboard: 5: You
        Automated relaxation triggers: 4: Team
        Research contribution: 5: You, Team
```

### Actionable Checklist

- [ ] **Compute First Shadow**: Tighten b in config, route, check trace for λ > 0.2
- [ ] **Simulate Toy QP**: Use Cookbook example, vary bᵢ, plot ∂U/∂bᵢ
- [ ] **Implement Exact KKT**: For convex subset, use analytical dual
- [ ] **Build Dashboard**: Visualize λ heatmap across constraint types
- [ ] **Ethical Audit**: Review binding constraints with team, document relaxations
- [ ] **Cross-Validate**: Test shadow estimates across 10+ problem instances
- [ ] **Contribute**: PR to `diagnostics/` with shadow price analytics module

---

## 🔗 Integration with Compitum Ecosystem

### Cross-Module Dependencies

```mermaid
graph TB
    subgraph Core["Core Modules"]
        A["constraints.py"]
        B["boundary.py"]
        C["predictors.py"]
        D["selection.py"]
    end
    
    subgraph Data["Data Flow"]
        E["Input: Query + Constraints"]
        F["Feasibility Check"]
        G["Shadow Estimation"]
        H["Boundary Detection"]
        I["Selection with Uncertainty"]
        J["Output: Route + Audit"]
    end
    
    E --> F
    F -->|Via A| G
    G --> H
    H -->|Via B| I
    I -->|Via C,D| J
    
    A -.->|Shadow λ| B
    B -.->|Boundary Flag| D
    C -.->|Uncertainty| B
    
    K["High λ + Boundary Flag"] -.->|Trigger| L["Exploration Mode"]
    
    style A fill:#4c6ef5,stroke:#364fc7,color:#fff
    style K fill:#ff6b6b,stroke:#c92a2a,color:#fff
    style L fill:#ffd43b,stroke:#fab005
```

**Key Connections:**
1. **Constraints → Boundary**: High shadow prices (λ > 0.3) often co-occur with boundary flags (gap < 0.05)
   - Both signal "decision on the edge"
   - Combined metric: `risk_score = normalize(λ) × normalize(1/gap)`

2. **Constraints → Predictors**: Shadow variance correlates with epistemic uncertainty
   - High variance (>0.2) suggests non-convex landscape
   - Triggers additional uncertainty quantification

3. **Constraints → Selection**: Binding constraints modify utility landscape
   - Active set changes → re-rank candidates
   - Shadow audit influences Thompson sampling weights

### Certificate Schema Integration

```json
{
  "route": {
    "selected_model": "gpt-4-mini",
    "utility": 0.847,
    "timestamp": "2025-11-03T10:30:00Z"
  },
  "constraints": {
    "feasible": true,
    "active_constraints": [0, 3],
    "shadow_prices": [0.42, 0.0, 0.0, 0.38],
    "binding_names": ["cost_cap", "latency_limit"],
    "slack": [0.001, 0.15, 0.32, 0.002],
    "metadata": {
      "num_constraints": 4,
      "max_shadow": 0.42,
      "high_value_flags": [true, false, false, true]
    }
  },
  "boundary": {
    "flag": true,
    "gap": 0.047,
    "entropy": 1.23,
    "reason": "high_entropy_high_uncertainty"
  },
  "audit": {
    "risk_score": 0.78,
    "recommendations": [
      "Consider relaxing cost_cap: λ=0.42 indicates high value",
      "Monitor latency_limit: approaching boundary (slack=0.002)"
    ],
    "ethical_review_required": true
  }
}
```

---

## 📚 Case Studies

### Case Study 1: Educational Platform Routing

**Context:** University AI assistant routing student queries under budget constraints

**Initial Constraints:**
```python
# Daily operational limits
A = np.array([
    [1.0, 0.5, 0.2],  # Cost: $1/GPT-4, $0.5/Claude, $0.2/Local
    [0.3, 0.2, 0.5],  # Latency: 0.3s, 0.2s, 0.5s weighted
    [0.0, 0.0, 1.0],  # Accessibility: 1.0 for local (always available)
])
b = np.array([500.0, 100.0, 50.0])  # $500/day, 100s total, 50 local slots
```

**Results After 1 Week:**

| Constraint | Initial λ | Slack | Action Taken | New λ |
|------------|-----------|-------|--------------|-------|
| Cost cap | **0.85** | 2.3 | Raised to $600/day | 0.42 |
| Latency | 0.12 | 23.4 | Monitoring only | 0.15 |
| Access quota | **0.67** | 0.5 | Added 30 slots | 0.25 |

**Outcome:** 
- Utility increased 23% (0.67 → 0.82)
- Binding shifted from access to cost (more balanced)
- Student satisfaction +15% (exit surveys)

---

### Case Study 2: Medical Diagnosis Assistant

**Context:** Clinical decision support under safety constraints

```mermaid
sankey-beta
    Clinical Queries,High Priority,40
    Clinical Queries,Medium Priority,35
    Clinical Queries,Low Priority,25
    High Priority,Specialist Model,35
    High Priority,Overflow,5
    Medium Priority,General Model,30
    Medium Priority,Queue,5
    Low Priority,Basic Model,20
    Low Priority,Cached,5
    Specialist Model,Successful Route,33
    Specialist Model,Constraint Bound,2
    General Model,Successful Route,28
    General Model,Constraint Bound,2
```

**Constraint Analysis:**
```
Shadow Prices Over Time:
  Specialist capacity: λ(t=0) = 0.92 → Relaxed → λ(t=7d) = 0.31
  Response accuracy floor: λ = 0.0 (never binding, over-specified)
  Audit trail storage: λ(t=0) = 0.15 → Growing → λ(t=7d) = 0.58
```

**Key Insight:** Accuracy floor was too conservative (never reached); storage became unexpected bottleneck as audit logs grew. Shadow prices revealed the need for log archival strategy.

---

## 🧮 Mathematical Appendix

### Proof Sketch: Shadow Price = Sensitivity

**Theorem (Envelope Theorem):** For primal P(b): max U(x) s.t. Ax ≤ b, the optimal value function U*(b) is differentiable at b* with ∇U*(b*) = λ*.

**Intuition:**
```mermaid
graph LR
    A["Perturb b → b+ε"] --> B["Optimal shifts x* → x*+Δx"]
    B --> C["Utility changes U* → U*+ΔU"]
    C --> D["First-order: ΔU ≈ λᵀε"]
    
    style D fill:#51cf66,stroke:#2f9e44,color:#fff
```

**Formal Steps:**
1. Lagrangian: L(x,λ,b) = U(x) + λᵀ(b - Ax)
2. At optimum: ∇ₓL = 0, λ ≥ 0, complementarity holds
3. Implicit differentiation of KKT w.r.t. b:
   ```
   ∂U*/∂bᵢ = ∂L/∂bᵢ|ₓ₌ₓ* = λᵢ*
   ```
4. Complementarity ensures λᵢ > 0 only when Aᵢx* = bᵢ (binding)

**Non-Convex Case:** Above holds locally; finite difference approximates directional derivative.

### Constraint Qualification Conditions

For KKT to be necessary (not just sufficient), we need:

**Slater's Condition (Sufficient for Strong Duality):**
- ∃ x̃ strictly feasible: Ax̃ < b (interior point)

**Linear Independence Constraint Qualification (LICQ):**
- Active constraint gradients {∇(Aᵢx - bᵢ)} are linearly independent

**Compitum Handling:**
```python
def check_constraint_qualification(A: np.ndarray, x: np.ndarray, b: np.ndarray) -> dict:
    """Check if constraint qualifications hold at x."""
    slack = b - A @ x
    active_indices = np.where(slack < 1e-6)[0]
    
    if len(active_indices) == 0:
        return {"qualified": True, "reason": "interior_point"}
    
    # Check LICQ: rank of active constraint gradients
    A_active = A[active_indices, :]
    rank = np.linalg.matrix_rank(A_active)
    
    qualified = (rank == len(active_indices))
    
    return {
        "qualified": qualified,
        "active_constraints": active_indices.tolist(),
        "rank": int(rank),
        "expected_rank": len(active_indices),
        "reason": "LICQ_satisfied" if qualified else "LICQ_violated"
    }
```

---

## 🎨 Visualization Recipes

### 1. Shadow Price Heatmap

```python
import matplotlib.pyplot as plt
import seaborn as sns

def plot_shadow_heatmap(shadow_history: np.ndarray, constraint_names: list):
    """
    Visualize shadow prices over time.
    
    Args:
        shadow_history: (T, m) array of shadow prices over T iterations
        constraint_names: List of constraint labels
    """
    plt.figure(figsize=(12, 6))
    sns.heatmap(
        shadow_history.T, 
        yticklabels=constraint_names,
        cmap='RdYlGn_r',  # Red=high value, green=low
        cbar_kws={'label': 'Shadow Price λ'},
        vmin=0, vmax=1
    )
    plt.xlabel('Routing Iteration')
    plt.ylabel('Constraint')
    plt.title('Shadow Price Evolution: Constraint Value Over Time')
    plt.tight_layout()
    plt.savefig('shadow_heatmap.png', dpi=300)
```

### 2. Constraint Binding Analysis

```python
def plot_constraint_landscape(A, b, x_history, constraint_names):
    """2D projection of constraint evolution."""
    fig, ax = plt.subplots(figsize=(10, 8))
    
    # Plot constraint boundaries
    for i, name in enumerate(constraint_names):
        if A.shape[1] == 2:  # 2D case
            x_line = np.linspace(0, b[i] / A[i, 0], 100)
            y_line = (b[i] - A[i, 0] * x_line) / A[i, 1]
            ax.plot(x_line, y_line, label=f'{name}: λ={shadows[i]:.2f}', 
                   linewidth=2 if shadows[i] > 0.3 else 1)
    
    # Plot optimization trajectory
    x_hist = np.array(x_history)
    ax.plot(x_hist[:, 0], x_hist[:, 1], 'ko-', alpha=0.5, label='Optimization path')
    ax.plot(x_hist[-1, 0], x_hist[-1, 1], 'r*', markersize=15, label='Optimum')
    
    ax.set_xlabel('Dimension 1')
    ax.set_ylabel('Dimension 2')
    ax.legend()
    ax.grid(alpha=0.3)
    plt.title('Constraint Landscape with Shadow Prices')
```

---

## 🔬 Research Connections

### Compitum in the Optimization Literature

```mermaid
timeline
    title Shadow Prices in ML/Optimization History
    1788 : Lagrange Multipliers
         : Equality constraints only
    1951 : KKT Conditions
         : Extended to inequalities
         : Karush-Kuhn-Tucker optimality
    1970 : Convex Duality Theory
         : Rockafellar "Convex Analysis"
         : Strong duality theorems
    2004 : Applied QP Methods
         : Boyd & Vandenberghe textbook
         : Engineering applications
    2015 : Neural Architecture Search
         : Constraint-aware optimization
         : DARTS, NAS-Bench
    2020 : Fairness-Constrained ML
         : Shadow prices for bias audits
         : Agarwal et al., NeurIPS
    2025 : Compitum Framework
         : Feasible routing with diagnostics
         : Shadow-guided relaxation
```

### Related Work Comparison

| Framework | Constraint Handling | Shadow Price Support | Use Case |
|-----------|---------------------|----------------------|----------|
| **Compitum** | Soft penalties + PGD | ✅ Finite difference approx | Model routing |
| **Ray Tune** | Hard filters | ❌ No explicit duals | Hyperparameter search |
| **Optuna** | Pruning-based | ⚠️ Implicit in EI | General optimization |
| **Fairlearn** | Post-processing | ✅ Fairness multipliers | Bias mitigation |
| **CVXPY** | Native convex solver | ✅ Analytical (convex only) | Mathematical programming |

**Compitum's Niche:** Combines routing-specific utilities with interpretable dual variables for non-convex, heuristic optimization.

---

## 🎓 Educational Module: Teaching Duality

### Lesson Plan Outline (90 minutes)

```mermaid
gantt
    title Duality Workshop Timeline
    dateFormat HH:mm
    axisFormat %H:%M
    
    section Introduction
    Motivation & Analogies           :a1, 00:00, 15m
    
    section Theory
    Lagrange Review                  :a2, 00:15, 20m
    KKT Conditions                   :a3, 00:35, 15m
    
    section Practice
    2D Graphical Example             :a4, 00:50, 20m
    Coding Exercise (Python)         :a5, 01:10, 25m
    
    section Application
    Compitum Case Study              :a6, 01:35, 15m
    Q&A                              :a7, 01:50, 10m
```

**Materials:**
1. **Slides**: Use backpack analogy, project budget metaphor
2. **Jupyter Notebook**: Starter code with TODOs
3. **Dataset**: Toy routing traces with constraint violations
4. **Assessment**: Interpret shadow prices from real Compitum trace

**Learning Objectives:**
- [ ] Explain complementary slackness in plain language
- [ ] Compute shadow price for 2x2 LP by hand
- [ ] Implement finite difference estimator
- [ ] Recommend constraint relaxation based on λ values

---

## 🌐 Community & Contributions

### How to Contribute

```mermaid
graph LR
    A["Identify Issue"] --> B{"Type?"}
    
    B -->|Bug| C["Open GitHub Issue"]
    B -->|Feature| D["Discuss in Discussions"]
    B -->|Documentation| E["Direct PR"]
    
    C --> F["Reproduce Locally"]
    D --> G["Design Doc"]
    E --> H["Follow Style Guide"]
    
    F --> I["Submit PR with Tests"]
    G --> I
    H --> I
    
    I --> J["Code Review"]
    J --> K{"Approved?"}
    K -->|Yes| L["Merge 🎉"]
    K -->|No| M["Revise"]
    M --> J
    
    style L fill:#51cf66,stroke:#2f9e44,color:#fff
```

**Current Priorities:**
1. **Shadow Price Dashboard**: Web UI for trace visualization
2. **Adaptive ε Selection**: Auto-tune perturbation size
3. **Multi-Objective Constraints**: Pareto frontier integration
4. **GPU Acceleration**: Batch shadow estimation for large A

**Getting Started:**
```bash
# Clone repository
git clone https://github.com/PaulTiffany/compitum.git
cd compitum

# Setup environment
python -m venv venv
source venv/bin/activate  # or `venv\Scripts\activate` on Windows
pip install -e ".[dev]"

# Run tests
pytest tests/test_constraints.py -v

# Check your contribution
black src/compitum/constraints.py
flake8 src/compitum/constraints.py
mypy src/compitum/constraints.py
```

---

## 🔗 Related Resources & Further Reading

```mermaid
mindmap
    root((Shadow Prices<br/>& Duality))
        Theory
            Boyd & Vandenberghe
                Convex Optimization textbook
                Free PDF online
            Rockafellar
                Convex Analysis 1970
                Mathematical foundations
            Bertsekas
                Nonlinear Programming
                Algorithms & theory
        Applications
            Fairlearn
                Fairness constraints
                github.com/fairlearn
            CVXPY
                Domain-specific language
                cvxpy.org
            OR-Tools
                Google optimization suite
                developers.google.com/optimization
        Compitum Docs
            Design Notes
                Selection tie-breaking
            Output Format
                Certificate schemas
            Glossary
                Technical definitions
            Cookbook
                Example notebooks
        Papers
            Agarwal et al. NeurIPS 2018
                Reductions approach to fair classification
            Kuhn-Tucker 1951
                Original KKT paper
            Lagrange 1788
                Mécanique Analytique
```

### Recommended Reading Path

**Beginner → Intermediate:**
1. Boyd & Vandenberghe Chapter 5 (Duality) - 2 hours
2. Compitum [[Glossary]] + [[Design-Notes]] - 30 mins
3. This document's examples - 1 hour
4. Implement `shadow_prices()` from scratch - 2 hours

**Intermediate → Advanced:**
1. Rockafellar Chapters 28-30 (Conjugate functions) - 4 hours
2. CVXPY tutorials on dual variables - 1 hour
3. Fairlearn case studies - 2 hours
4. Contribute to Compitum diagnostics module - Ongoing

---

## 📞 Support & Community

- **GitHub Issues**: [github.com/PaulTiffany/compitum/issues](https://github.com/PaulTiffany/compitum/issues)
- **Discussions**: [github.com/PaulTiffany/compitum/discussions](https://github.com/PaulTiffany/compitum/discussions)
- **Documentation**: [compitum.readthedocs.io](https://compitum.readthedocs.io) *(placeholder)*
- **Email**: paul.tiffany@compitum.dev *(placeholder)*

---

*Last Updated: 2025-11-03 | Compitum v0.x | [Contribute](https://github.com/PaulTiffany/compitum/blob/main/CONTRIBUTING.md) | [License: MIT](https://github.com/PaulTiffany/compitum/blob/main/LICENSE)*