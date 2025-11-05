# Trust Regions and Optimization: Bounded Steps in Local Approximations
> **Quick-Scan Infobox**
> | Aspect | Details |
> |--------|---------|
> | **Target User** | Educators simulating safe explorations, developers constraining updates; opt basics assumed. |
> | **Core Goal** | Illuminate trust regions as adaptive bubbles—shrink on mismatches, expand on wins—for robust descent without overshoots. |
> | **Time to First Adjust** | 4 mins: Compute ρ=0.8 on toy step, update r_t=1.2*r. |
> | **Key Analogy** | Like a puppy on a leash: Region r as slack—shorten if it tugs wrong (bad ρ), lengthen for good pulls (actual > predicted). |
> | **Compitum Tie** | SRMF in `control.py`; caps metric/Lyapunov updates. |
---
## 🎯 Visual Overview: The Trust Region Cycle
```mermaid
graph TB
    A["Current Point x_k"] --> B["Build Quadratic Model<br/>m_k p = g^T p + 0.5 p^T B p"]
    B --> C["Solve Subproblem<br/>max m_k p s.t. ||p|| ≤ Δ_k"]
    C --> D["Compute Trial Step<br/>x_trial = x_k + p_k"]
    D --> E["Measure Actual Reduction<br/>actual = f x_k - f x_trial"]
    E --> F["Measure Predicted Reduction<br/>pred = m_k 0 - m_k p_k"]
    F --> G{"Compute ρ = actual/pred"}
   
    G -->|"ρ > 0.75<br/>Great match"| H["Accept Step<br/>Expand Δ: Δ_new = 2Δ"]
    G -->|"0.1 ≤ ρ ≤ 0.75<br/>Good match"| I["Accept Step<br/>Keep Δ: Δ_new = Δ"]
    G -->|"ρ < 0.1<br/>Poor match"| J["Reject Step<br/>Shrink Δ: Δ_new = Δ/2"]
   
    H --> K["x_k+1 = x_trial"]
    I --> K
    J --> L["x_k+1 = x_k"]
   
    K --> A
    L --> A
   
    style A fill:#e1f5ff
    style G fill:#fff4e1
    style H fill:#e1ffe1
    style I fill:#fffae1
    style J fill:#ffe1e1
```
---
## 🧭 Concept Map: Trust Region Optimization
```mermaid
mindmap
  root((Trust Regions))
    Historical Foundations
      Levenberg-Marquardt 1940s-60s
        Nonlinear least-squares
        Damped Newton
      Moré-Sorensen 1980s
        Generalized TR methods
        Global convergence
      Conn-Gould-Toint 2000
        Comprehensive theory
      Nocedal-Wright 2006
        Large-scale algorithms
    Core Mechanics
      Local Model
        Quadratic approximation
        Gradient g_k
        Hessian approx B_k
      Trust Radius Δ
        Step size bound
        Adaptive scaling
      Quality Ratio ρ
        Actual vs predicted
        Acceptance criterion
    Adaptation Strategy
      Expand: ρ > 0.75
        Double radius
      Maintain: 0.1 ≤ ρ ≤ 0.75
        Keep radius
      Shrink: ρ < 0.1
        Halve radius
    Compitum Integration
      SRMF Controller
        control.py
      Metric Updates
        metric.py refits
      Lyapunov Coupling
        ΔV ≤ 0 constraint
```
---
## Core Principles Layer (Technical Backbone)
Trust regions enforce local fidelity in optimization: Solve subproblems max m_k(p) (quadratic model of f at x_k) s.t. ||p|| ≤ Δ_k (trust radius), then accept if actual reduction f(x_k + p) - f(x_k) ≥ η predicted m_k(0) - m_k(p) (η∈(0,1)), adjusting Δ_{k+1} = γ Δ_k (γ>1 expand, <1 shrink) based on ρ = actual/predicted.
### 📊 The Adaptive Trust Cycle
```mermaid
stateDiagram-v2
    [*] --> BuildModel : "Start iteration k"
    BuildModel --> SolveSubproblem : "Model m_k at x_k"
    SolveSubproblem --> EvaluateStep : "Find p_k (||p|| ≤ Δ_k)"
    EvaluateStep --> ComputeRho : "Measure actual/predicted"
   
    ComputeRho --> Excellent : "ρ > 0.75"
    ComputeRho --> Good : "0.1 ≤ ρ ≤ 0.75"
    ComputeRho --> Poor : "ρ < 0.1"
   
    Excellent --> AcceptExpand : "x_k+1 = x_k + p_k<br/>Δ_k+1 = 2·Δ_k"
    Good --> AcceptMaintain : "x_k+1 = x_k + p_k<br/>Δ_k+1 = Δ_k"
    Poor --> RejectShrink : "x_k+1 = x_k<br/>Δ_k+1 = Δ_k/2"
   
    AcceptExpand --> BuildModel
    AcceptMaintain --> BuildModel
    RejectShrink --> BuildModel
   
    note right of ComputeRho
        ρ = (f(x_k) - f(x_k + p_k)) / (m_k(0) - m_k(p_k))
        Quality measure of local model
    end note
```
### Historical Evolution Timeline
```mermaid
timeline
    title Evolution of Trust Region Methods
    1940s-60s : Levenberg-Marquardt Algorithm
              : Damped Newton for nonlinear least-squares
              : Foundation of adaptive step control
    1963 : Marquardt's Landmark Paper
         : Introduced damping parameter
         : Blended gradient/Newton methods
    1978 : Moré's TR-SQP
         : Sequential Quadratic Programming
         : Trust region globalization
    1980s : Moré-Sorensen Generalization
          : Beyond least-squares
          : Theoretical convergence proofs
    2000 : Conn-Gould-Toint Survey
         : "Trust Region Methods" book
         : Comprehensive theoretical treatment
    2006 : Nocedal-Wright Textbook
         : "Numerical Optimization"
         : Canonical reference for practitioners
    2020s : Compitum SRMF Implementation
          : Coupled with Lyapunov stability
          : Manifold metric adaptation
```
### The Trust Region Landscape
```mermaid
graph LR
    subgraph "Trust Region Δ_k"
        direction TB
        C["Current Point<br/>x_k"]
        P1["Cauchy Point<br/>steepest descent"]
        P2["Newton Point<br/>if ||p|| ≤ Δ"]
        P3["Boundary<br/>||p|| = Δ"]
       
        C -.-> P1
        C -.-> P2
        C --> P3
    end
   
    subgraph "Outside Region"
        O1["Too Aggressive<br/>Model unreliable"]
    end
   
    P3 -.->|"Violates<br/>constraint"| O1
   
    style C fill:#fff4e1
    style P1 fill:#e1f5ff
    style P2 fill:#e1ffe1
    style P3 fill:#ffe1e1
    style O1 fill:#ffcccc
```
### Key Mathematical Results
- **Historical Anchor**: Marquardt's damped least-squares (1963); Moré's TR-SQP (1978). Conn et al. proved global convergence under line-search fallbacks; Nocedal-Wright detail Cauchy/steepest-descent solves for subproblems.
- **Key Result**: Sufficient decrease: ρ > η ensures descent; adaptive Δ yields superlinear rates near optima (O(Δ²) local). In quadratic spaces, TR bounds geodesics, preventing tears (cond jumps >10x). Low ρ<0.25 triggers halve Δ=Δ/2.
- **In Practice**: `control.py`'s `SRMFController`: Computes ρ from ΔE vs. predicted (quad approx); gates in `metric.py` refits: If ρ<0.1, reject and shrink.
*Why TR?* Local models lie globally—regions bound trust, emergent convergence from measured mismatches in observer updates.
---
## 🔬 Math Dive: TR Subproblem and ρ Adjustment
### The Optimization Framework
```mermaid
flowchart TD
    A["Problem: min f x"] --> B["At iteration k"]
    B --> C["Build Quadratic Model"]
    C --> D["m_k(p) = g_k^T p + 0.5 p^T B_k p"]
   
    D --> E["Constrained Subproblem"]
    E --> F["p_k = argmax m_k(p)"]
    E --> G["subject to: ||p|| ≤ Δ_k"]
   
    F --> H{"Solution Strategy"}
    H -->|"Unconstrained<br/>minimum inside"| I["Newton Step<br/>p = -B_k^{-1} g_k"]
    H -->|"Boundary<br/>solution"| J["Cauchy/Dogleg<br/>||p|| = Δ_k"]
   
    I --> K["Evaluate Quality"]
    J --> K
   
    K --> L["ρ_k = actual_red / pred_red"]
    L --> M{"Decision"}
    M -->|"ρ > η_1"| N["Accept & Expand"]
    M -->|"ρ ≤ η_1"| O["Reject & Shrink"]
   
    style A fill:#e1f5ff
    style D fill:#fff4e1
    style L fill:#ffe1f5
    style N fill:#e1ffe1
    style O fill:#ffe1e1
```
### Mathematical Formulation
**Subproblem:**
\[
p_k = \arg\max_p m_k(p) = g_k^T p + \frac{1}{2} p^T B_k p \quad \text{s.t.} \quad \|p\| \leq \Delta_k
\]
**Quality Ratio:**
\[
\rho_k = \frac{f(x_k) - f(x_k + p_k)}{m_k(0) - m_k(p_k)}
\]
**Radius Adjustment:**
```
If ρ_k ≥ η_1 (0.1): Δ_{k+1} = max(Δ_k, γ_1 ||p_k||) // Expand, γ_1=2
Else: Δ_{k+1} = Δ_k / 2 // Shrink
```
### Implementation Reference
```python
# From src/compitum/control.py (Snippet)
import numpy as np
def trust_step(g: np.ndarray, B: np.ndarray, Delta: float,
               eta1: float = 0.1, gamma1: float = 2.0) -> tuple:
    """Execute one trust region step with adaptive radius adjustment."""
   
    # Toy subprob: Steepest descent approx (Cauchy point)
    g_norm = np.linalg.norm(g)
    if g_norm == 0:
        return np.zeros_like(g), 1.0, Delta
   
    # Scale gradient to trust boundary
    p = -(Delta / g_norm) * g
   
    # Predicted reduction (quadratic model)
    m0 = 0
    m_p = g @ p + 0.5 * p @ B @ p
    pred_red = m0 - m_p
   
    # Actual reduction (in practice: route and measure ΔE)
    actual_red = 0.7 * pred_red # Toy: 70% match
   
    # Compute quality ratio
    rho = actual_red / pred_red if pred_red > 0 else -1
   
    # Accept/reject and adjust radius
    accept = rho > eta1
    if accept:
        Delta_new = min(gamma1 * Delta, 2 * np.linalg.norm(p))
    else:
        Delta_new = Delta / 2
   
    return p, rho, Delta_new
# Example: Gradient descent with TR
g = np.array([1.0, 0.5]) # Gradient
B = np.eye(2) * 0.1 # Hessian approximation
Delta = 1.0 # Initial trust radius
p, rho, Delta_new = trust_step(g, B, Delta)
print(f"ρ={rho:.2f}, Accept={rho > 0.1}, Δ_new={Delta_new:.2f}")
```
### The ρ Decision Tree
```mermaid
graph TD
    A["Compute ρ"] --> B{"ρ value?"}
   
    B -->|"ρ > 0.75<br/>Excellent"| C["Very Accurate Model"]
    B -->|"0.1 ≤ ρ ≤ 0.75<br/>Good"| D["Adequate Model"]
    B -->|"0 ≤ ρ < 0.1<br/>Poor"| E["Inaccurate Model"]
    B -->|"ρ < 0<br/>Terrible"| F["Worse Than Staying"]
   
    C --> G["Accept Step<br/>x_k+1 = x_k + p_k"]
    D --> G
    E --> H["Reject Step<br/>x_k+1 = x_k"]
    F --> H
   
    G --> I["Expand Trust<br/>Δ_k+1 = 2·Δ_k"]
    G --> J["Maintain Trust<br/>Δ_k+1 = Δ_k"]
    H --> K["Shrink Trust<br/>Δ_k+1 = Δ_k/2"]
   
    C --> I
    D --> J
    E --> K
    F --> K
   
    style C fill:#e1ffe1
    style D fill:#fffae1
    style E fill:#ffe1e1
    style F fill:#ffcccc
```
**Pro Tip:** For non-convex B, add λI dogleg; log ρ hist—<0.25 patterns flag model retunes.
---
## 🎓 Approachable Layer (Relatable Hooks for Educators)
Trust regions are the "trial run" buffer in your lesson pivots: Propose a big activity shift (p), check if payoff matches hype (ρ)—nail it, scale up next time; flop, dial back scope. In Compitum, SRMF's the coach: Measures ΔE as "actual learning," predicted from quad sketches—keeps metric evolutions steady, no wild swings.
### 🐕 The Puppy Leash Analogy
```mermaid
graph LR
    subgraph "Good Behavior ρ > 0.75"
        P1["Puppy"] -->|"Pulls correctly"| L1["Lengthen Leash<br/>Δ_new = 2Δ"]
        L1 --> R1["More exploration<br/>freedom"]
    end
   
    subgraph "Neutral Behavior 0.1 ≤ ρ ≤ 0.75"
        P2["Puppy"] -->|"Stays on path"| L2["Keep Leash<br/>Δ_new = Δ"]
        L2 --> R2["Steady progress"]
    end
   
    subgraph "Bad Behavior ρ < 0.1"
        P3["Puppy"] -->|"Tugs wrong way"| L3["Shorten Leash<br/>Δ_new = Δ/2"]
        L3 --> R3["Restricted<br/>movement"]
    end
   
    style R1 fill:#e1ffe1
    style R2 fill:#fffae1
    style R3 fill:#ffe1e1
```
### Teaching Applications Flow
```mermaid
flowchart TD
    A["Design Lesson Variation"] --> B["Predict Engagement Gain<br/>quadratic model"]
    B --> C["Implement with Scope Δ"]
    C --> D["Measure Actual Engagement<br/>student responses"]
    D --> E["Calculate ρ = actual/predicted"]
   
    E --> F{"Quality Check"}
    F -->|"ρ > 0.75<br/>Big success"| G["Expand Approach<br/>Next: Larger variation"]
    F -->|"ρ moderate<br/>Works well"| H["Maintain Approach<br/>Next: Same scale"]
    F -->|"ρ < 0.1<br/>Didn't work"| I["Reduce Scope<br/>Next: Smaller steps"]
   
    G --> J["Scale to full class"]
    H --> K["Continue with cohort"]
    I --> L["Test with subgroup"]
   
    J --> M["Document & Share"]
    K --> M
    L --> M
   
    style A fill:#e1f5ff
    style E fill:#fff4e1
    style G fill:#e1ffe1
    style H fill:#fffae1
    style I fill:#ffe1e1
```
### Classroom Scenarios
```mermaid
journey
    title Trust Region in Debate Expansion
    section Planning
      Predict engagement gain : 5 : Teacher
      Set scope Δ = medium : 4 : Teacher
    section Implementation
      Launch debate format : 3 : Teacher, Students
      Measure actual engagement : 4 : Teacher
    section Evaluation
      Compute ρ ratio : 5 : Teacher
      ρ = 0.3 (moderate) : 3 : Teacher
    section Adaptation
      Maintain scope for next : 4 : Teacher
      Document learnings : 5 : Teacher
```
- **Classroom Tie-In**: TR on debate expansions—predict "engagement red," measure post-vote; low ρ? Shrink to subgroups, teach adaptive bounding.
- **Analogy Echo**: γ expand as rewarding a good dog—more leash for trusted trots.
- **Common Hurdle**: Stale models? Refresh B every 5 steps—keeps ρ honest.
---
## 📚 Quick-Reference Toolkit (TR Essentials)
| Element | Definition | Key Param | Interpretation | Compitum Field |
|---------|------------|-----------|----------------|----------------|
| **Subproblem** | Max m_k(p) s.t. \|p\|≤Δ_k | B_k (Hess approx) | Local opt guess | Internal Cauchy solve |
| **Predicted Red** | m_k(0) - m_k(p_k) | g_k, B_k | Model gain | Quad ΔE approx |
| **ρ Ratio** | Actual / Predicted | η_1=0.1 thresh | Fidelity check | From ΔE / pred |
| **Radius Adjust** | Δ_{k+1} = γ Δ_k or /2 | γ_1=2 expand | Adaptive trust | SRMF r_t |
### Parameter Sensitivity Guide
```mermaid
graph TD
    subgraph "Trust Radius Δ"
        D1["Too Small<br/>Δ < 0.01"] --> DR1["Overly conservative<br/>Slow convergence"]
        D2["Sweet Spot<br/>0.1 ≤ Δ ≤ 10"] --> DR2["Balanced<br/>Good progress"]
        D3["Too Large<br/>Δ > 100"] --> DR3["Reckless<br/>Model unreliable"]
    end
   
    subgraph "Acceptance Threshold η"
        E1["Too Strict<br/>η > 0.5"] --> ER1["Reject too often<br/>Rarely expand"]
        E2["Recommended<br/>η = 0.1"] --> ER2["Balanced<br/>acceptance"]
        E3["Too Lenient<br/>η < 0.01"] --> ER3["Accept bad steps<br/>Poor convergence"]
    end
   
    subgraph "Expansion Factor γ"
        G1["Conservative<br/>γ = 1.2"] --> GR1["Slow growth<br/>Safe but slow"]
        G2["Recommended<br/>γ = 2.0"] --> GR2["Moderate growth<br/>Good balance"]
        G3["Aggressive<br/>γ > 3.0"] --> GR3["Fast growth<br/>Risk instability"]
    end
   
    style DR2 fill:#e1ffe1
    style ER2 fill:#e1ffe1
    style GR2 fill:#e1ffe1
    style DR1 fill:#ffe1e1
    style DR3 fill:#ffe1e1
    style ER1 fill:#ffe1e1
    style ER3 fill:#ffe1e1
    style GR1 fill:#fffae1
    style GR3 fill:#ffe1e1
```
---
## ⚠️ Gotchas & Debugging
```mermaid
graph TD
    A{"Trust Region<br/>Problem?"} --> B["Model Mismatch"]
    A --> C["Norm Incongruence"]
    A --> D["Stuck Small Δ"]
    A --> E["Explosive Blowup"]
   
    B --> B1["Symptom: ρ < 0 frequently"]
    B1 --> B2["Diagnosis: Stale Hessian<br/>or poor gradient"]
    B2 --> B3["Fix: Update B every 5 steps<br/>Add diagonal regularization"]
    B3 --> B4["Analogy: Bad map—<br/>recalibrate compass"]
   
    C --> C1["Symptom: Skewed ||p||<br/>inconsistent scaling"]
    C1 --> C2["Diagnosis: Mismatched<br/>parameter spaces"]
    C2 --> C3["Fix: Use Frobenius norm<br/>for matrices"]
    C3 --> C4["Analogy: Wrong tape—<br/>measure apples-to-apples"]
   
    D --> D1["Symptom: Δ never expands<br/>stuck at minimum"]
    D1 --> D2["Diagnosis: ρ barely > 0.1<br/>conservative γ"]
    D2 --> D3["Fix: γ_1=1.5 minimum<br/>force expand on ρ>0.75"]
    D3 --> D4["Analogy: Timid pup—<br/>gentle encouragement"]
   
    E --> E1["Symptom: Δ → ∞<br/>unbounded growth"]
    E1 --> E2["Diagnosis: No upper cap<br/>model too optimistic"]
    E2 --> E3["Fix: Cap Δ_max=10<br/>couple with Lyapunov"]
    E3 --> E4["Analogy: Loose leash snap—<br/>add collar constraint"]
   
    style B fill:#ffe1e1
    style C fill:#ffe1e1
    style D fill:#ffe1e1
    style E fill:#ffe1e1
    style B4 fill:#e1ffe1
    style C4 fill:#e1ffe1
    style D4 fill:#e1ffe1
    style E4 fill:#e1ffe1
```
### Detailed Debugging Reference
| Issue | Symptom | Fix | Analogy |
|-------|---------|-----|---------|
| **Model Mismatch** | ρ<0 often | Update B freq; add Hess diag | Bad map—recalibrate compass |
| **Norm Incongr** | Skewed \|p\| | Match to param space (Frob for mats) | Wrong tape—measure apples-apples |
| **Stuck Small Δ** | No expand | γ_1=1.5 min; force on ρ>0.75 | Timid pup—gentle encouragement |
| **Exp Blowup** | Δ→∞ | Cap Δ_max=10; couple Lyapunov | Loose leash snap—add collar |
### Diagnostic Flowchart
```mermaid
flowchart TD
    Start["Convergence Issues?"] --> Check1{"Check ρ history"}
   
    Check1 -->|"Many ρ < 0"| Fix1["Model Quality Problem"]
    Check1 -->|"Many ρ ≈ 0.1"| Fix2["Threshold Tuning Needed"]
    Check1 -->|"Good ρ but slow"| Fix3["Radius Too Conservative"]
    Check1 -->|"Unstable ρ"| Fix4["Normalization Issue"]
   
    Fix1 --> Sol1["• Update B more frequently<br/>• Check gradient accuracy<br/>• Add Hessian regularization"]
    Fix2 --> Sol2["• Lower η threshold to 0.05<br/>• Increase expansion factor γ<br/>• Review step acceptance"]
    Fix3 --> Sol3["• Increase initial Δ_0<br/>• More aggressive γ=2.5<br/>• Force expansion on high ρ"]
    Fix4 --> Sol4["• Match norm to param space<br/>• Scale variables consistently<br/>• Use preconditioner"]
   
    Sol1 --> Monitor["Monitor for 10 iterations"]
    Sol2 --> Monitor
    Sol3 --> Monitor
    Sol4 --> Monitor
   
    Monitor --> Better{"Improved?"}
    Better -->|Yes| Success["Continue with new settings"]
    Better -->|No| Check1
   
    style Start fill:#e1f5ff
    style Success fill:#e1ffe1
    style Fix1 fill:#ffe1e1
    style Fix2 fill:#ffe1e1
    style Fix3 fill:#ffe1e1
    style Fix4 fill:#ffe1e1
```
---
## 🔄 Integration Flow in Compitum
```mermaid
graph TB
    subgraph "SRMF Controller (control.py)"
        S1["Monitor ΔE"] --> S2["Build Quadratic Model"]
        S2 --> S3["Solve TR Subproblem"]
        S3 --> S4["Compute ρ ratio"]
        S4 --> S5["Adjust Trust Radius"]
    end
   
    subgraph "Metric Updates (metric.py)"
        M1["Proposed ΔL update"] --> M2{"Check ||ΔL||_F ≤ Δ"}
        M2 -->|Pass| M3["Apply Update"]
        M2 -->|Fail| M4["Reject & Shrink Δ"]
    end
   
    subgraph "Lyapunov Coupling"
        L1["Current V"] --> L2["Predicted ΔV"]
        L2 --> L3{"ΔV ≤ 0?"}
        L3 -->|Yes| L4["Stable: Proceed"]
        L3 -->|No| L5["Unstable: Reject"]
    end
   
    S5 --> M1
    M3 --> L1
    M4 --> S5
    L5 --> M4
    L4 --> Next["Next Iteration"]
   
    style S4 fill:#fff4e1
    style M2 fill:#ffe1f5
    style L3 fill:#e1f5ff
    style Next fill:#e1ffe1
```
### Multi-Scale Architecture
```mermaid
graph LR
    subgraph "Global Level"
        G1["Observer Position"] --> G2["Route Planning"]
    end
   
    subgraph "Metric Level"
        Met1["SPD Matrix M"] --> Met2["Low-Rank Factor L"]
        Met2 --> Met3["Trust Radius Δ_M"]
    end
   
    subgraph "Local Level"
        L1["Gradient g"] --> L2["Hessian B"]
        L2 --> L3["Step p"]
        L3 --> L4["Quality ρ"]
    end
   
    G2 --> Met1
    Met3 --> L1
    L4 --> Met3
    L4 --> G1
   
    style G1 fill:#e1f5ff
    style Met2 fill:#fff4e1
    style L4 fill:#ffe1f5
```
---
## 🚀 Next Steps: Your Learning Path
```mermaid
journey
    title Your Trust Region Mastery Journey
    section Foundations
      Understand ρ ratio : 5 : You
      Learn radius adjustment : 4 : You
      Study analogies : 5 : You
    section Hands-On
      Step a toy subproblem : 3 : You, Code
      Compute ρ manually : 4 : You, Code
      Adjust Δ iteratively : 4 : You, Code
    section Integration
      Vary η_1 threshold : 3 : You, Code
      Route with custom γ : 4 : You, Code
      Monitor convergence : 5 : You, Code
    section Advanced
      Implement dogleg : 3 : You, Code
      Couple with Lyapunov : 4 : You, Code
      Contribute to control.py : 5 : You, Community
```
### Quick Start Checklist
```mermaid
graph LR
    A["✓ Read Quick-Scan"] --> B["✓ Study Puppy Analogy"]
    B --> C["✓ Run Code Snippet"]
    C --> D["✓ Visualize ρ Decision"]
    D --> E["✓ Experiment with Δ"]
    E --> F["✓ Monitor in Compitum"]
    F --> G["✓ Tune Parameters"]
    G --> H["✓ Share Learnings"]
   
    style A fill:#e1ffe1
    style B fill:#e1ffe1
    style C fill:#fff4e1
    style D fill:#fff4e1
    style E fill:#ffe1f5
    style F fill:#ffe1f5
    style G fill:#e1f5ff
    style H fill:#e1f5ff
```
### Action Items
1. **Step a Subprob**: Toy g/B in [[Cookbook]]; compute ρ, adjust Δ
2. **Couple to SRMF**: Vary η_1 in config, route—higher accept rate?
3. **Extend**: Dogleg for better p_k; integrate to `control.py`
---
## 📖 References & Further Reading
```mermaid
mindmap
  root((Trust Region<br/>Resources))
    Foundational Papers
      Marquardt 1963
        Damped Least-Squares
      Moré 1978
        TR-SQP Methods
      Moré-Sorensen 1983
        Generalized Framework
    Comprehensive Texts
      Conn-Gould-Toint 2000
        Trust Region Methods
        Theoretical Foundations
      Nocedal-Wright 2006
        Numerical Optimization
        Practical Algorithms
    Implementation Guides
      Compitum Docs
        Design-Notes
        Output-Format
        Glossary
        Cookbook
      Code References
        control.py SRMF
        metric.py coupling
    Advanced Topics
      Dogleg Methods
      Subspace Techniques
      Riemannian Trust Regions
      Lyapunov Integration
```