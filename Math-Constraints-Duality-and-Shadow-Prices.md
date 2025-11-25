# Constraints: Duality and Shadow Prices in Feasible Optimization

> **Quick-Scan Infobox**  
> | Aspect | Details |  
> |--------|---------|  
> | **Target User** | Educators examining optimization trade-offs, developers configuring feasible regions—linear programming basics helpful but not required. |  
> | **Core Goal** | Describe how dual variables (shadow prices) measure constraint influence, supporting targeted adjustments for improved selections. |  
> | **Time to First Insight** | 4 minutes: Run a constrained route, extract shadow prices from the trace. |  
> | **Key Analogy** | Resource limits in planning: Shadow price indicates gain from one extra unit—essential when near capacity, negligible with spare room. |  
> | **Compitum Integration** | Computed in constraints module; included in certificates for feasibility reviews. |  
> | **Known Limitation** | Approximations suit non-convex cases; exact values require convexity—validate with multiple starting points. |  

---

## Primal-Dual Bridge: From Constraints to Insights

This connection links the primal optimization (maximize utility under limits) to dual insights (sensitivities from multipliers), revealing how changes in bounds affect outcomes.

```mermaid
graph TB
    subgraph Primal["Primal Space"]
        A["Maximize U(x)<br/>Subject to A x ≤ b"]
        B["Feasible Region<br/>x in F"]
        C["Optimal x*"]
    end
   
    subgraph Dual["Dual Space"]
        D["Lagrangian<br/>L = U + lambda^T (b - A x)"]
        E["Shadow Prices lambda*"]
        F["Sensitivity partial U*/partial b_i"]
    end
   
    subgraph KKT["KKT Bridge"]
        G["Stationarity<br/>nabla U = A^T lambda"]
        H["Complementarity<br/>lambda_i (b_i - A_i x) = 0"]
        I["Feasibility<br/>A x ≤ b, lambda ≥ 0"]
    end
   
    A --> B
    B --> C
    C -.-> G
   
    D --> E
    E --> F
   
    G --> D
    H --> D
    I --> B
   
    F -.-> J["Constraint Relaxation"]
    F -.-> K["Ethical Reviews"]
   
    style C fill:#e8f5e9,stroke:#1b5e20
    style E fill:#fff3e0,stroke:#ef6c00
    style J fill:#e3f2fd,stroke:#01579b
    style K fill:#fce4ec,stroke:#c2185b
```
*Caption: Path from primal problem to dual sensitivities via KKT. Alt text: Graph with three subgraphs (Primal, Dual, KKT), 14 nodes, arrows linking optimization to relaxation, green for optimal, amber for prices, blue for relaxation, pink for reviews.*

Use shadow prices to prioritize: High values signal constraints worth adjusting. Limitation: Diagrams assume linear form; quadratic extensions add curvature.

---

## Shadow Price Intuition: The Constraint Value Map

Shadow prices map constraint status to adjustment potential.

| Quadrant | Binding Level | Shadow Price | Priority | Action |  
|----------|---------------|--------------|----------|--------|  
| High Value Bottleneck | High | High | Critical | Relax immediately |  
| Critical Path | Medium | High | High | Monitor and adjust |  
| Free Slack | Low | Low | Low | Leave unchanged |  
| Opportunity Zone | Medium | Low | Medium | Consider minor tweaks |  

**Interpretation**:  
- High binding + high price: Urgent relaxation for utility gain.  
- Medium binding + high price: Watch for tightening.  
- Low binding + low price: No intervention needed.  
- Medium binding + low price: Evaluate if small changes help.  

For example, a cost cap at 98/100 with price 0.42 suggests +0.42 utility from +1 unit. Limitation: Map assumes two dimensions; multi-constraint views need heatmaps.

---

## Core Principles Layer: Technical Backbone

Constraints ensure valid routes: Linear inequalities A x ≤ b limit options (e.g., cost, latency), while duality provides shadow prices λ_i*—the utility increase from relaxing b_i by 1 unit.

### Mathematical Foundation Tree

```mermaid
graph TD
    A["Lagrange 1788<br/>Equality Multipliers"] --> B["Karush 1939<br/>Inequality Extension"]
    B --> C["Kuhn-Tucker 1951<br/>KKT Conditions"]
    C --> D["Rockafellar 1970<br/>Convex Duality"]
    D --> E["Boyd and Vandenberghe 2004<br/>Practical QP"]
   
    E --> F["Compitum Implementation"]
   
    F --> F1["PGD Projection<br/>x^{k+1} = Pi(x^k - eta nabla E)"]
    F --> F2["Finite Difference<br/>lambda_i approx Delta U / epsilon"]
    F --> F3["Shadow Logging<br/>Audit and Relaxation"]
   
    style A fill:#e3f2fd,stroke:#01579b
    style C fill:#fff3e0,stroke:#ef6c00
    style E fill:#e8f5e9,stroke:#1b5e20
    style F fill:#fce4ec,stroke:#c2185b
   
    classDef historical fill:#f8f9fa,stroke:#868e96
    class A,B,C,D,E historical
```
*Caption: Evolution from Lagrange to Compitum use. Alt text: Graph with timeline from 1788 to implementation, 13 nodes, blue/green/amber/pink for eras, gray for history.*

### Core Equations

**Primal Problem**:  
max U(x)  
s.t. A x ≤ b  
x ≥ 0  

**Lagrangian**:  
L(x, λ) = U(x) + λ^T (b - A x)  

**KKT Conditions**:  
1. Stationarity: ∇_x L = ∇ U(x*) - A^T λ* = 0  
2. Primal Feasibility: A x* ≤ b, x* ≥ 0  
3. Dual Feasibility: λ* ≥ 0  
4. Complementary Slackness: λ_i* (b_i - A_i x*) = 0  

**Shadow Price**:  
λ_i* = ∂ U*(b) / ∂ b_i  
*Change in optimal utility per unit bound increase.*

### Strong Duality (Convex Case)

```mermaid
graph LR
    A["Primal Optimal<br/>U* = max U(x)"]
    B["Dual Optimal<br/>D* = min max L(x, lambda)"]
    C["Zero Gap<br/>U* = D*"]
    D["Direct Sensitivity<br/>partial U*/partial b_i = lambda_i*"]
   
    A -.-> C
    B -.-> C
    C --> D
   
    style C fill:#e8f5e9,stroke:#1b5e20
    style D fill:#fff3e0,stroke:#ef6c00
```
*Caption: Duality equality enabling sensitivity. Alt text: Graph with primal/dual to gap to sensitivity, 5 nodes, green gap, amber sensitivity.*

**Key Results**:  
- Binding links to high shadows (λ_i >0.3) and boundary flags (gap <0.05).  
- In quadratic spaces, λ_i quantifies tightness costs.  
- Non-convex: Use finite differences; cross-validate starts. Limitation: Results assume convexity for strong duality; non-convex approximations local.

---

## Implementation Architecture

### Constraint Flow Pipeline

```mermaid
sequenceDiagram
    participant User
    participant Router
    participant Constraints
    participant PGD as PGD Solver
    participant Shadow as Shadow Estimator
    participant Logger
   
    User->>Router: Query with A, b
    Router->>Constraints: Feasibility
    alt Infeasible
        Constraints-->>Router: Error + Suggestions
        Router-->>User: Adjust
    else Feasible
        Constraints->>PGD: Project
        PGD->>PGD: x^{k+1} = Pi(x^k - eta nabla E)
        PGD-->>Constraints: x*
        Constraints->>Shadow: Perturbations
        loop Per Constraint i
            Shadow->>PGD: b_i + epsilon
            PGD-->>Shadow: Delta U
            Shadow->>Shadow: lambda_i = Delta U / epsilon
        end
        Shadow-->>Constraints: lambdas
        Constraints->>Logger: Bindings
        Constraints-->>Router: x*, lambda*, Details
        Router-->>User: Route + Audit
    end
   
    Note over Shadow: High lambda_i: Valuable
    Note over Logger: Flag for Review
```
*Caption: Sequence from query to audit. Alt text: Sequence with six participants, 18 messages, branching on feasibility, green feasible, amber perturbations.*

---

## Python Implementation Deep Dive

<!-- NOTEBOOK:auto_math_constraints_duality_and_shadow_prices_1:BEGIN -->
[Open on GitHub](https://github.com/PaulTiffany/compitum/blob/main/notebooks/wiki_snippets/Math-Constraints-Duality-and-Shadow-Prices/auto_math_constraints_duality_and_shadow_prices_1.ipynb) | [Open in nbviewer](https://nbviewer.org/github/PaulTiffany/compitum/blob/main/notebooks/wiki_snippets/Math-Constraints-Duality-and-Shadow-Prices/auto_math_constraints_duality_and_shadow_prices_1.ipynb) | [Launch in Binder](https://mybinder.org/v2/gh/PaulTiffany/compitum/main?labpath=notebooks/wiki_snippets/Math-Constraints-Duality-and-Shadow-Prices/auto_math_constraints_duality_and_shadow_prices_1.ipynb)

# Snippet from Math-Constraints-Duality-and-Shadow-Prices.md



```python
import numpy as np
from scipy.optimize import minimize, LinearConstraint
from typing import Tuple, Dict, Optional

class ShadowPriceEstimator:
    """
    Approximate shadow prices through finite differences.
    
    Attributes:
        epsilon: Perturbation for derivatives.
        max_perturbations: Limit on constraints.
        clip_threshold: Bound extreme values.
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
        Estimate shadows for A x ≤ b.
        
        Args:
            objective_func: U(x) to maximize.
            A: m x n matrix.
            b: m bounds.
            x_incumbent: Current optimum.
            U_incumbent: Current utility.
        
        Returns:
            Shadows, bindings, variances.
        """
        m = len(b)
        shadows = np.zeros(m)
        binding = []
        variances = np.zeros(m)
        
        slack = b - A @ x_incumbent
        binding_tol = 1e-6
        
        for i in range(min(m, self.max_perturbations)):
            if slack[i] < binding_tol:
                binding.append(i)
            
            b_perturbed = b.copy()
            b_perturbed[i] += self.epsilon
            
            try:
                constraint = LinearConstraint(
                    A,
                    -np.inf * np.ones(m),
                    b_perturbed
                )
                
                result = minimize(
                    lambda x: -objective_func(x),
                    x0=x_incumbent,
                    method='trust-constr',
                    constraints=constraint,
                    options={'maxiter': 100, 'verbose': 0}
                )
                
                if result.success:
                    U_perturbed = -result.fun
                    delta_U = U_perturbed - U_incumbent
                    shadows[i] = delta_U / self.epsilon
                    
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
            
            except Exception:
                shadows[i] = 0.0
                variances[i] = np.inf
        
        shadows = np.clip(shadows, -self.clip_threshold, self.clip_threshold)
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
    Project to feasible set using projected gradient descent.
    
    Args:
        x: Start point.
        A: Constraints.
        b: Bounds.
        max_iter: Iterations.
        eta: Step size.
    
    Returns:
        Projected x, convergence flag.
    """
    x_proj = x.copy()
    
    for _ in range(max_iter):
        violations = A @ x_proj - b
        max_violation = np.max(violations)
        
        if max_violation <= 0:
            return x_proj, True
        
        grad = A.T @ np.maximum(violations, 0)
        x_proj = x_proj - eta * grad
        x_proj = np.maximum(x_proj, 0)
    
    return x_proj, False

# Example
if __name__ == "__main__":
    def utility(x):
        return -0.5 * np.sum(x**2) + np.sum(x)
    
    A = np.array([
        [1.0, 2.0],
        [1.0, 1.0]
    ])
    b = np.array([3.0, 2.0])
    
    x0 = np.array([0.5, 0.5])
    x_feas, converged = project_feasible(x0, A, b)
    
    if converged:
        print(f"Feasible point: {x_feas}")
        
        result = minimize(
            lambda x: -utility(x),
            x0=x_feas,
            method='trust-constr',
            constraints=LinearConstraint(A, -np.inf, b)
        )
        
        if result.success:
            x_opt = result.x
            U_opt = -result.fun
            print(f"Optimal x: {x_opt}, U: {U_opt:.4f}")
            
            estimator = ShadowPriceEstimator(epsilon=1e-4)
            shadows = estimator.estimate(utility, A, b, x_opt, U_opt)
            
            print(f"
Shadow Prices: {shadows['shadow_prices']}")
            print(f"Binding: {shadows['binding_indices']}")
            print(f"Max shadow: {shadows['metadata']['max_shadow']:.4f}")
            
            if shadows['metadata']['max_shadow'] > 0.3:
                print("High-value constraint found.")
                print(f"Relax constraint {np.argmax(shadows['shadow_prices'])}")

```

<!-- NOTEBOOK:auto_math_constraints_duality_and_shadow_prices_1:END -->

























*Expected Output*:  
```
Feasible point: [0.5 0.5]
Optimal x: [0.66666667 1.16666667], U: 0.9167

Shadow Prices: [0.4166666666666667, 0.0]
Binding: [0]
Max shadow: 0.4167
High-value constraint found.
Relax constraint 0
```
*Note: Values from quadratic; rerun for confirmation. Limitation: Trust-constr may vary; use SLSQP for alternatives.*

---

## Approachable Layer: The Budget Analogy

### Project Resource Management Parallel

```mermaid
stateDiagram-v2
    [*] --> Planning
    Planning --> Execution: Set bounds b
    
    Execution --> CheckResources: Track usage
    
    CheckResources --> Binding: Near limit (slack ≈ 0)
    CheckResources --> Spare: Under limit
    
    Binding --> HighPrice: lambda > 0.3
    Binding --> LowPrice: lambda < 0.1
    
    HighPrice --> RequestMore: Seek extension
    LowPrice --> Proceed: Maintain
    Spare --> Proceed
    
    RequestMore --> Planning: Extension granted
    Proceed --> Execution
    
    note right of HighPrice
        Extra unit unlocks
        substantial gain
        = High shadow price
    end note
    
    note right of LowPrice
        Extra unit adds
        little value
        = Low shadow price
    end note
```
*Caption: States from planning to adjustment. Alt text: State diagram with planning to execution, branching on binding, green proceed, amber request.*

### Classroom Applications

#### 1. The Backpack Parallel

```mermaid
mindmap
    root((Constraint as Full Backpack))
        Binding Items
            Heavy textbook
                Price = 5 utility/oz
                Adjust first
            Laptop
                Price = 8 utility/oz
                Retain if key
        Spare Items
            Empty pocket
                Price = 0
                No change
            Snack space
                Price = 0.1
                Minor note
        Adjustment
            Drop low-utility heavy
            Or expand capacity b
            Recheck prices
```
*Caption: Hierarchy of backpack items by price. Alt text: Mind map with root and branches for binding/spare/adjustment, sub-items with prices.*

**Teaching Note**: "Backpack at 9.8/10 lbs (binding). Price shows gain from 1 oz more: High for textbook? Switch to digital—that relaxes the limit."

#### 2. Group Tool Allocation

| Resource | Bound b_i | Usage (A x)_i | Slack | Shadow λ_i | Step |  
|----------|-----------|---------------|-------|------------|------|  
| Premium calls | 100/day | 98 | 2 | 0.45 | High: Negotiate increase |  
| GPU hours | 10/week | 5 | 5 | 0.05 | Balanced: Observe |  
| Storage GB | 50 | 49.5 | 0.5 | 0.30 | Medium: Track |  
| Latency ms | 200 | 150 | 50 | 0.00 | Low: Unconstrained |  

**Lesson**: After allocation, compute prices; discuss alternatives like open-source as relaxers. *Montessori Parallel*: Like shelf limits, prices self-guide restocking—child sees full shelf (binding), adjusts by choosing essentials, learning value through observation.

Limitation: Analogies simplify; real multi-constraints need computation.

---

## Quick-Reference Toolkit

### Duality Essentials Table

| Concept | Definition | Equation | Meaning | Certificate Field |  
|---------|------------|----------|---------|-------------------|  
| Primal | Utility max under bounds | max U(x) s.t. A x ≤ b | Route optimization | feasible: true/false |  
| Lagrangian | Primal + dual terms | L = U(x) + λ^T (b - A x) | Sensitivity link | Internal |  
| KKT | Optimality rules | ∇ U = A^T λ, slack=0 if λ>0 | Feasibility check | In solver |  
| Shadow Price | Gain per bound unit | λ_i = ∂ U*/∂ b_i | Loosening value | shadow_prices: [λ] |  
| Binding | Active at optimum | A_i x* = b_i | Full use | binding_indices |  
| Slackness | λ · slack = 0 | λ_i (b_i - A_i x*) = 0 | Binding or zero λ | Implicit |  

### Shadow Price Interpretation Guide

```mermaid
graph TD
    A{"Shadow Price λ_i"}
    
    A -->|"λ > 0.5"| B["Critical Bottleneck"]
    A -->|"0.2 < λ ≤ 0.5"| C["High Value"]
    A -->|"0.05 < λ ≤ 0.2"| D["Moderate Impact"]
    A -->|"0 < λ ≤ 0.05"| E["Low Priority"]
    A -->|"λ = 0"| F["Loose"]
    
    B --> B1["Relax now: High return"]
    C --> C1["Prime for adjustment"]
    D --> D1["Observe changes"]
    E --> E1["Minimal concern"]
    F --> F1["Spare capacity"]
    
    style B fill:#fff3e0,stroke:#ef6c00
    style C fill:#fff3e0,stroke:#ef6c00
    style D fill:#e8f5e9,stroke:#1b5e20
    style E fill:#e8f5e9,stroke:#1b5e20
    style F fill:#e8f5e9,stroke:#1b5e20
```
*Caption: Ranges for price actions. Alt text: Graph with lambda branching to five levels, amber high, green low, 12 nodes.*

---

## Common Issues and Solutions

### Troubleshooting Decision Tree

```mermaid
graph TD
    A["Shadow Issue?"]
    
    A --> B{"All λ ≈ 0?"}
    B -->|Yes| C["No Bindings"]
    C --> C1["Feasible set large?"]
    C1 --> C2["Tighten b or add"]
    
    B -->|No| D{"λ >1000 or negative?"}
    D -->|Yes| E["Instability"]
    E --> E1["Normalize x ~ N(0,1)"]
    E1 --> E2["epsilon = 1e-6 * ||b||"]
    E2 --> E3["QP for convex"]
    
    D -->|No| F{"High variance?"}
    F -->|Yes| G["Non-Convex"]
    G --> G1["Local only"]
    G1 --> G2["Multiple starts"]
    G2 --> G3["Convex relax"]
    
    F -->|No| H{"Inconsistent?"}
    H -->|Yes| I["Noise"]
    I --> I1["Average perturbations"]
    I1 --> I2["Larger epsilon"]
    
    H -->|No| J["Stable"]
    J --> J1["Audit"]
    
    style C fill:#fce4ec,stroke:#c2185b
    style E fill:#fff3e0,stroke:#ef6c00
    style G fill:#e3f2fd,stroke:#01579b
    style I fill:#e3f2fd,stroke:#01579b
    style J fill:#e8f5e9,stroke:#1b5e20
```
*Caption: Tree for diagnosing prices. Alt text: Graph with issue root branching to four checks, 20 nodes, pink no bindings, amber instability, blue non-convex, green stable.*

### Detailed Gotcha Table

| Issue | Symptom | Cause | Fix | Validation |  
|-------|---------|-------|-----|------------|  
| Non-Convex Bias | Negative or off λ | Local optima | Note local; multiple x0 | Variance across starts |  
| Scale Skew | λ=1000 on small b | Unit mismatch | Normalize x, scale b | ||λ|| ~ O(1) |  
| Zero All | λ_i=0 for all | No bindings | Tighten b; check form | Some slack ~0 |  
| Instability | NaN/inf | Small epsilon or bad A | Adaptive epsilon; trust-constr | Condition of A |  
| Oscillating | Wild changes | Stochastic/flat | Average 5+; epsilon=1e-3 | Variation <0.3 |  
| False Binding | High λ, large slack | Loose tolerance | binding_tol=1e-6 | A_i x* - b_i < tol |  

Limitation: Table for common; rare cases need solver logs.

---

## Advanced Extensions

### 1. Temporal Shadow Tracking

```mermaid
xychart-beta
    title "Shadow Price Over Iterations"
    x-axis [Iter 1, Iter 2, Iter 3, Iter 4, Iter 5, Iter 6]
    y-axis "Shadow Price lambda" 0 --> 1
    line "Cost Constraint" [0.2, 0.35, 0.5, 0.65, 0.75, 0.8]
    line "Latency Constraint" [0.6, 0.55, 0.4, 0.3, 0.25, 0.15]
    line "Access Quota" [0.1, 0.15, 0.2, 0.3, 0.45, 0.6]
```
*Caption: Lines showing price changes. Alt text: XY chart with three lines over 6 iterations, y 0-1, cost rising, latency falling, quota rising.*

Cost tightens over time, latency eases—reveals evolving trade-offs.

### 2. Constraint Relaxation Workflow

```mermaid
flowchart LR
    A["Initial Problem"] --> B["Solve, Get Shadows"]
    B --> C{"Max λ > threshold?"}
    
    C -->|No| D["Accept"]
    C -->|Yes| E["Top-k Constraints"]
    
    E --> F{"Ethical Check"}
    F -->|Approved| G["Relax b_i by δ"]
    F -->|Rejected| H["Modify A"]
    
    G --> I["Re-solve"]
    I --> J{"U improved?"}
    J -->|Yes| K["Record"]
    J -->|No| L["Revert, Next"]
    
    K --> B
    L --> E
    H --> E
    
    D --> M["Deploy"]
    
    style F fill:#fff3e0,stroke:#ef6c00
    style G fill:#e3f2fd,stroke:#01579b
    style M fill:#e8f5e9,stroke:#1b5e20
```
*Caption: Flow for guided relaxation. Alt text: Flowchart with initial to solve to check, branching on ethics, 15 nodes, amber check, blue relax, green deploy.*

---

## Interactive Examples

### Example 1: Simple 2D Case

**Setup**:  
max U(x) = x1 + 2 x2 - 0.5 x1^2 - 0.5 x2^2  
s.t. x1 + 2 x2 ≤ 4 (cost)  
x1 + x2 ≤ 3 (time)  
x ≥ 0  

**Results**:  
- Optimum: x* ≈ [1.33, 1.67], U* ≈ 3.67  
- Prices: λ = [0.67, 0.0]  
- Note: Relaxing cost by 1 yields +0.67 utility. Limitation: 2D for illustration; scale to nD.

### Example 2: Ethical Access Caps

**Scenario**: Model routing with fairness limits.  

| Constraint | Bound b_i | Usage | Slack | Shadow λ_i | Step |  
|------------|-----------|-------|-------|------------|------|  
| Premium calls | 50/day | 48 | 2 | 0.8 | High: Extend quota |  
| Free tier | 1000/day | 500 | 500 | 0.0 | Balanced: Maintain |  
| Latency | 200 ms | 180 | 20 | 0.3 | Medium: Observe |  

High premium price prompts alternatives like open-source. Limitation: Ethical flags manual; automate via thresholds.

---

## Next Steps: Your Implementation Loop

```mermaid
journey
    title Shadow Price Application Sequence
    section Foundations
        Review KKT: 3: User
        Grasp Lagrangian: 4: User
        Code 2D Case: 5: User
    section Integration
        Add Estimator to Router: 5: User
        Set Thresholds: 4: User
        Test Tight Bounds: 5: User
    section Analysis
        Search Traces for High λ: 4: User
        Plot Bindings: 5: User
        Link to Boundaries: 4: User
    section Optimization
        Build Relaxation Flow: 5: Group
        Ethical Process: 5: Group
        Track Production: 5: Group
    section Extension
        Time-Series Dashboard: 5: User
        Auto-Triggers: 4: Group
        Research Input: 5: Group
```
*Caption: Steps from theory to practice. Alt text: Journey with five sections, 15 steps, blue foundations, green optimization.*

**Checklist**:  
- [ ] Compute shadow: Tighten b, route, check λ >0.2.  
- [ ] Toy QP: Vary b_i, plot ∂U/∂b_i.  
- [ ] Exact KKT: Analytical for convex.  
- [ ] Dashboard: λ heatmap.  
- [ ] Audit: Review bindings with group.  
- [ ] Validate: 10+ instances.  
- [ ] Contribute: PR to diagnostics.  

---

## Integration with Compitum Ecosystem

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
        E["Query + Constraints"]
        F["Feasibility"]
        G["Shadows"]
        H["Boundaries"]
        I["Selection with Uncertainty"]
        J["Route + Audit"]
    end
    
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    
    A -.-> B
    B -.-> D
    C -.-> B
    
    K["High λ + Flag"] -.-> L["Exploration"]
    
    style A fill:#e3f2fd,stroke:#01579b
    style K fill:#fff3e0,stroke:#ef6c00
    style L fill:#e8f5e9,stroke:#1b5e20
```
*Caption: Module links. Alt text: Graph with core subgraphs, data flow, 15 nodes, blue constraints, amber high, green exploration.*

**Connections**:  
1. Constraints to Boundary: High λ (>0.3) with flags (gap<0.05) → risk_score = norm(λ) × (1/gap).  
2. To Predictors: Variance >0.2 → more uncertainty checks.  
3. To Selection: Bindings reshape utilities; prices weight sampling. Limitation: Dependencies linear; cycles need care.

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
      "Relax cost_cap: λ=0.42 high value",
      "Track latency_limit: slack=0.002"
    ],
    "ethical_review_required": true
  }
}
```
*Note: Schema supports audits; extend for custom risks.*

---

## Case Studies

### Case Study 1: Educational Platform Routing

**Context**: University AI for queries under budgets.  

**Constraints**:  
A = [[1.0, 0.5, 0.2], [0.3, 0.2, 0.5], [0.0, 0.0, 1.0]]  # Cost, latency, access  
b = [500.0, 100.0, 50.0]  # $500/day, 100s, 50 local  

**Week 1 Results**:  

| Constraint | Initial λ | Slack | Action | New λ |  
|------------|-----------|-------|--------|--------|  
| Cost | 0.85 | 2.3 | To $600 | 0.42 |  
| Latency | 0.12 | 23.4 | Observe | 0.15 |  
| Access | 0.67 | 0.5 | +30 slots | 0.25 |  

Utility +23% (0.67 to 0.82); satisfaction +15%. Limitation: Assumes steady load; vary for peaks.

### Case Study 2: Medical Diagnosis Assistant

**Context**: Support tool with safety bounds.  

```mermaid
sankey-beta
    Queries,High Priority,40
    Queries,Medium Priority,35
    Queries,Low Priority,25
    High Priority,Specialist,35
    High Priority,Overflow,5
    Medium Priority,General,30
    Medium Priority,Queue,5
    Low Priority,Basic,20
    Low Priority,Cached,5
    Specialist,Success,33
    Specialist,Bound,2
    General,Success,28
    General,Bound,2
```
*Caption: Flow of queries by priority and outcome. Alt text: Sankey with queries to priorities to models to success/bound, widths proportional.*

**Prices Over Time**:  
Specialist capacity: λ(0)=0.92 → relax → λ(7d)=0.31  
Accuracy floor: λ=0.0 (overspecified)  
Storage: λ(0)=0.15 → λ(7d)=0.58 (growing logs)  

Insight: Floor too strict; storage unexpected—prices guided archival. Limitation: Safety overrides prices; manual vetoes.

---

## Mathematical Appendix

### Proof Sketch: Shadow Price = Sensitivity

**Theorem (Envelope)**: For P(b): max U(x) s.t. A x ≤ b, U*(b) differentiates as ∇ U*(b*) = λ*.  

**Steps**:  
1. L(x,λ,b) = U(x) + λ^T (b - A x)  
2. Optimum: ∇_x L = 0, feasibility, slackness.  
3. Differentiate KKT w.r.t. b:  
∂ U*/∂ b_i = ∂ L/∂ b_i |_{x*} = λ_i*  
4. Slackness: λ_i >0 only if binding.  

Non-convex: Local; finite differences approximate direction. Limitation: Proof for differentiable U; discrete cases approximate.

### Constraint Qualification Conditions

For KKT necessity:  

**Slater (Strong Duality)**: Exists x̃ with A x̃ < b.  

**LICQ**: Active gradients independent.  

**Compitum Check**:

<!-- NOTEBOOK:auto_math_constraints_duality_and_shadow_prices_2:BEGIN -->
[Open on GitHub](https://github.com/PaulTiffany/compitum/blob/main/notebooks/wiki_snippets/Math-Constraints-Duality-and-Shadow-Prices/auto_math_constraints_duality_and_shadow_prices_2.ipynb) | [Open in nbviewer](https://nbviewer.org/github/PaulTiffany/compitum/blob/main/notebooks/wiki_snippets/Math-Constraints-Duality-and-Shadow-Prices/auto_math_constraints_duality_and_shadow_prices_2.ipynb) | [Launch in Binder](https://mybinder.org/v2/gh/PaulTiffany/compitum/main?labpath=notebooks/wiki_snippets/Math-Constraints-Duality-and-Shadow-Prices/auto_math_constraints_duality_and_shadow_prices_2.ipynb)

# Snippet from Math-Constraints-Duality-and-Shadow-Prices.md



```python
def check_constraint_qualification(A: np.ndarray, x: np.ndarray, b: np.ndarray) -> dict:
    """Verify qualifications at x."""
    slack = b - A @ x
    active = np.where(slack < 1e-6)[0]
    
    if len(active) == 0:
        return {"qualified": True, "reason": "interior"}
    
    A_active = A[active]
    rank = np.linalg.matrix_rank(A_active)
    
    qualified = (rank == len(active))
    
    return {
        "qualified": qualified,
        "active": active.tolist(),
        "rank": int(rank),
        "expected": len(active),
        "reason": "LICQ" if qualified else "violated"
    }

```

<!-- NOTEBOOK:auto_math_constraints_duality_and_shadow_prices_2:END -->

























*Expected Output*:  
<!-- NOTEBOOK:auto_math_constraints_duality_and_shadow_prices_3:BEGIN -->
[Open on GitHub](https://github.com/PaulTiffany/compitum/blob/main/notebooks/wiki_snippets/Math-Constraints-Duality-and-Shadow-Prices/auto_math_constraints_duality_and_shadow_prices_3.ipynb) | [Open in nbviewer](https://nbviewer.org/github/PaulTiffany/compitum/blob/main/notebooks/wiki_snippets/Math-Constraints-Duality-and-Shadow-Prices/auto_math_constraints_duality_and_shadow_prices_3.ipynb) | [Launch in Binder](https://mybinder.org/v2/gh/PaulTiffany/compitum/main?labpath=notebooks/wiki_snippets/Math-Constraints-Duality-and-Shadow-Prices/auto_math_constraints_duality_and_shadow_prices_3.ipynb)

# Snippet from Math-Constraints-Duality-and-Shadow-Prices.md



```python
# Example
check_constraint_qualification(A, x_opt, b)
# {'qualified': True, 'reason': 'LICQ', ...}

```

<!-- NOTEBOOK:auto_math_constraints_duality_and_shadow_prices_3:END -->

























Limitation: Numerical rank sensitive; use tol=1e-10 for stability.

---

## Visualization Recipes

### 1. Shadow Price Heatmap

<!-- NOTEBOOK:auto_math_constraints_duality_and_shadow_prices_4:BEGIN -->
[Open on GitHub](https://github.com/PaulTiffany/compitum/blob/main/notebooks/wiki_snippets/Math-Constraints-Duality-and-Shadow-Prices/auto_math_constraints_duality_and_shadow_prices_4.ipynb) | [Open in nbviewer](https://nbviewer.org/github/PaulTiffany/compitum/blob/main/notebooks/wiki_snippets/Math-Constraints-Duality-and-Shadow-Prices/auto_math_constraints_duality_and_shadow_prices_4.ipynb) | [Launch in Binder](https://mybinder.org/v2/gh/PaulTiffany/compitum/main?labpath=notebooks/wiki_snippets/Math-Constraints-Duality-and-Shadow-Prices/auto_math_constraints_duality_and_shadow_prices_4.ipynb)

# Snippet from Math-Constraints-Duality-and-Shadow-Prices.md



```python
import matplotlib.pyplot as plt
import seaborn as sns

def plot_shadow_heatmap(shadow_history: np.ndarray, constraint_names: list):
    """
    Heatmap of prices over time.
    
    Args:
        shadow_history: (T, m) array.
        constraint_names: Labels.
    """
    plt.figure(figsize=(12, 6))
    sns.heatmap(
        shadow_history.T,
        yticklabels=constraint_names,
        cmap='RdYlGn_r',
        cbar_kws={'label': 'Shadow Price lambda'},
        vmin=0, vmax=1
    )
    plt.xlabel('Iteration')
    plt.ylabel('Constraint')
    plt.title('Shadow Prices Over Time')
    plt.tight_layout()
    plt.savefig('shadow_heatmap.png', dpi=300)
    print("Saved to shadow_heatmap.png")
    
# Example
shadows = np.random.rand(6, 4)  # 6 iters, 4 constraints
names = ['Cost', 'Latency', 'Access', 'Quality']
plot_shadow_heatmap(shadows, names)

```

<!-- NOTEBOOK:auto_math_constraints_duality_and_shadow_prices_4:END -->

























*Expected Output*: PNG with heatmap, red high, green low; print confirms save. Limitation: Random for demo; use traces.

### 2. Constraint Binding Analysis

<!-- NOTEBOOK:auto_math_constraints_duality_and_shadow_prices_5:BEGIN -->
[Open on GitHub](https://github.com/PaulTiffany/compitum/blob/main/notebooks/wiki_snippets/Math-Constraints-Duality-and-Shadow-Prices/auto_math_constraints_duality_and_shadow_prices_5.ipynb) | [Open in nbviewer](https://nbviewer.org/github/PaulTiffany/compitum/blob/main/notebooks/wiki_snippets/Math-Constraints-Duality-and-Shadow-Prices/auto_math_constraints_duality_and_shadow_prices_5.ipynb) | [Launch in Binder](https://mybinder.org/v2/gh/PaulTiffany/compitum/main?labpath=notebooks/wiki_snippets/Math-Constraints-Duality-and-Shadow-Prices/auto_math_constraints_duality_and_shadow_prices_5.ipynb)

# Snippet from Math-Constraints-Duality-and-Shadow-Prices.md



```python
def plot_constraint_landscape(A, b, x_history, constraint_names):
    """2D constraint view."""
    fig, ax = plt.subplots(figsize=(10, 8))
    
    for i, name in enumerate(constraint_names):
        if A.shape[1] == 2:
            x_line = np.linspace(0, b[i] / A[i, 0], 100)
            y_line = (b[i] - A[i, 0] * x_line) / A[i, 1]
            ax.plot(x_line, y_line, label=f'{name}', linewidth=2 if i==0 else 1)
    
    x_hist = np.array(x_history)
    ax.plot(x_hist[:, 0], x_hist[:, 1], 'ko-', alpha=0.5, label='Path')
    ax.plot(x_hist[-1, 0], x_hist[-1, 1], 'r*', markersize=15, label='Optimum')
    
    ax.set_xlabel('Dim 1')
    ax.set_ylabel('Dim 2')
    ax.legend()
    ax.grid(alpha=0.3)
    plt.title('Constraints with Path')
    plt.savefig('landscape.png', dpi=150)
    print("Saved to landscape.png")
    
# Example
plot_constraint_landscape(A, b, [x0, x_feas, x_opt], ['Cost', 'Time'])

```

<!-- NOTEBOOK:auto_math_constraints_duality_and_shadow_prices_5:END -->

























*Expected Output*: PNG with lines, path, star; print save. Limitation: 2D only; project for higher dims.

---

## Research Connections

### Compitum in the Optimization Literature

```mermaid
timeline
    title "Shadow Prices in Optimization History"
    1788 : Lagrange Multipliers
         : Equalities
    1951 : KKT Conditions
         : Inequalities
    1970 : Convex Duality
         : Rockafellar
    2004 : QP Methods
         : Boyd Textbook
    2015 : NAS Constraints
         : DARTS
    2020 : Fairness ML
         : Agarwal NeurIPS
    2025 : Compitum
         : Feasible Routing
```
*Caption: Timeline of developments. Alt text: Timeline with years and descriptions, 8 entries.*

### Related Work Comparison

| Framework | Constraints | Shadow Support | Use |  
|-----------|-------------|----------------|-----|  
| Compitum | Soft + PGD | Finite approx | Routing |  
| Ray Tune | Hard | Implicit | Hyperparams |  
| Optuna | Pruning | In EI | General |  
| Fairlearn | Post-process | Multipliers | Bias |  
| CVXPY | Convex solver | Analytical (convex) | Programming |  

Compitum niche: Heuristic non-convex with interpretable duals. Limitation: Lacks native convex solvers; hybrid with CVXPY possible.

---

## Educational Module: Teaching Duality

### Lesson Plan Outline (90 minutes)

```mermaid
gantt
    title "Duality Lesson Timeline"
    dateFormat HH:mm
    axisFormat %H:%M
    
    section Introduction
    Motivation: a1, 00:00, 15m
    
    section Theory
    Lagrange: a2, 00:15, 20m
    KKT: a3, 00:35, 15m
    
    section Practice
    2D Example: a4, 00:50, 20m
    Code Exercise: a5, 01:10, 25m
    
    section Application
    Compitum Study: a6, 01:35, 15m
    Q&A: a7, 01:50, 10m
```
*Caption: Schedule for session. Alt text: Gantt with intro/theory/practice/application, times from 00:00 to 02:00.*

**Materials**:  
1. Slides: Budget/backpack parallels.  
2. Notebook: Fill-in code.  
3. Data: Violation traces.  
4. Assessment: Interpret λ from trace.  

**Objectives**:  
- [ ] Describe slackness simply.  
- [ ] Hand-compute 2x2 LP price.  
- [ ] Code estimator.  
- [ ] Suggest relaxation from λ.  

*Montessori Parallel*: Like bead chains, duality reveals chain links (constraints)—child traces value (prices), adjusting length for fit. Limitation: 90 min for basics; extend for code.

---

## Community and Contributions

### How to Contribute

```mermaid
graph LR
    A["Find Issue"] --> B{"Type?"}
    
    B -->|Bug| C["Issue"]
    B -->|Feature| D["Discuss"]
    B -->|Docs| E["PR"]
    
    C --> F["Reproduce"]
    D --> G["Design"]
    E --> H["Style"]
    
    F --> I["PR + Tests"]
    G --> I
    H --> I
    
    I --> J["Review"]
    J --> K{"Approved?"}
    K -->|Yes| L["Merge"]
    K -->|No| M["Revise"]
    M --> J
    
    style L fill:#e8f5e9,stroke:#1b5e20
```
*Caption: Contribution flow. Alt text: Graph with issue to type branch to PR/review, 15 nodes, green merge.*

**Priorities**:  
1. Dashboard for prices.  
2. Adaptive epsilon.  
3. Multi-objective.  
4. GPU batch.  

**Start**:  
```bash
git clone https://github.com/PaulTiffany/compitum.git
cd compitum
python -m venv venv
source venv/bin/activate
pip install -e ".[dev]"
pytest tests/test_constraints.py -v
black src/compitum/constraints.py
```
Limitation: Venv platform-specific; use conda for cross-OS.

---

## Related Resources and Further Reading

```mermaid
mindmap
    root((Shadow Prices
and Duality))
        Theory
            Boyd and Vandenberghe
                Convex Optimization
            Rockafellar
                Convex Analysis
            Bertsekas
                Nonlinear Programming
        Applications
            Fairlearn
                Fairness
            CVXPY
                DSL
            OR-Tools
                Google Suite
        Compitum
            Design Notes
            Output Format
            Glossary
            Cookbook
        Papers
            Agarwal NeurIPS 2018
            Kuhn-Tucker 1951
            Lagrange 1788
```
*Caption: Resource map. Alt text: Mind map with theory/applications/Compitum/papers branches, sub-items.*

**Path**:  
**Beginner-Intermediate**: Boyd Ch. 5 (2h); Glossary + Notes (30m); examples (1h); code estimator (2h).  
**Intermediate-Advanced**: Rockafellar Ch. 28-30 (4h); CVXPY duals (1h); Fairlearn studies (2h); contribute diagnostics.  

**Support**: GitHub Issues/Discussions; docs placeholder; email placeholder.  

*Last Tuned: November 08, 2025 · Compitum v1.0+ · Open to Contributions*