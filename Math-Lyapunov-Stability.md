# Lyapunov Stability: Ensuring Non-Increasing "Energy" in Bounded Loops

> **Quick-Scan Infobox**  
> | Aspect | Details |  
> |--------|---------|  
> | **Target User** | Educators framing reliable systems, developers guarding updates; dynamics basics assumed. |  
> | **Core Goal** | Decode Lyapunov's scalar V for stability checks—gate steps to keep trajectories descending, preventing blowups. |  
> | **Time to First Gate** | 4 mins: Compute ΔV on toy trajectory, reject if >0. |  
> | **Key Analogy** | 🏔️ Like a ball in a valley: V as height—rolls down (ΔV<0) stays stable; uphill steps? Roll back or shrink the push. |  
> | **Compitum Tie** | Free energy as V; SRMF gates via `control.py`. |  
> | **Repository** | [PaulTiffany/compitum](https://github.com/PaulTiffany/compitum) |

---

## 📊 System Overview: Lyapunov Control Flow

```mermaid
graph TD
    A[Query Input] --> B[Compute Free Energy E_t]
    B --> C{Route within Trust Radius r_t?}
    C -->|Yes| D[Execute Update → E_t+1]
    C -->|No| E[Reject: Outside Safe Zone]
    D --> F{Check ΔV = E_t+1 - E_t}
    F -->|ΔV ≤ 0| G[✓ Accept: Stable Descent]
    F -->|ΔV > 0| H[✗ Reject: Energy Increase]
    G --> I[Maintain/Expand r_t+1]
    H --> J[Shrink r_t+1 = r_t × 0.5]
    I --> K[Log Success]
    J --> L[Log Violation]
    K --> M[Next Iteration]
    L --> M
    
    style G fill:#90EE90
    style H fill:#FFB6C1
    style I fill:#87CEEB
    style J fill:#FFA07A
```

---

## 🎯 Core Principles Layer (Technical Backbone)

Lyapunov stability certifies local attractors: A scalar **V(x) ≥ 0** (V=0 at equilibrium) must satisfy:

- **Continuous**: V̇ ≤ 0  
- **Discrete**: ΔV = V(x_{t+1}) - V(x_t) ≤ 0

Non-increasing along flows ensures boundedness, with ΔV < 0 off-equilibrium yielding asymptotic stability.

```mermaid
sequenceDiagram
    participant State as System State x_t
    participant Energy as V(x_t)
    participant Gate as Lyapunov Gate
    participant Control as SRMF Controller
    
    State->>Energy: Compute V(x_t)
    State->>State: Propose x_t+1
    State->>Energy: Compute V(x_t+1)
    Energy->>Gate: ΔV = V(x_t+1) - V(x_t)
    
    alt ΔV ≤ 0
        Gate->>Control: ✓ Accept Update
        Control->>State: Apply x_t+1
        Control->>Control: r_t+1 = r_t (hold/expand)
    else ΔV > 0
        Gate->>Control: ✗ Reject Update
        Control->>State: Revert to x_t
        Control->>Control: r_t+1 = r_t × β (shrink)
    end
```

### Historical Foundation

| Era | Contribution | Key Figure | Impact |
|-----|--------------|------------|--------|
| **1892** | Direct method for stability without solving ODEs | A.M. Lyapunov | Foundation for nonlinear analysis |
| **1959** | Barbalat's lemma: uniform continuity → convergence | I. Barbalat | Handles non-uniform descent |
| **1960s** | Invariance principle for ultimate boundedness | J.P. LaSalle | Relaxes strict decrease requirement |
| **1991** | Robotics applications | Slotine & Li | Practical adaptive control |
| **2002** | Comprehensive synthesis | H.K. Khalil | Standard reference |

### Mathematical Framework

```mermaid
graph LR
    A[Equilibrium Point x*] --> B[Lyapunov Function V]
    B --> C{Properties}
    C --> D[V=x ≥ 0]
    C --> E[V=x* = 0]
    C --> F[V̇=x ≤ 0]
    
    F --> G{Strength}
    G --> H[V̇=x < 0: Asymptotic Stability]
    G --> I[V̇=x = 0: Marginal Stability]
    
    H --> J[Region of Attraction]
    I --> K[LaSalle Invariance Set]
    
    style A fill:#FFE4B5
    style H fill:#98FB98
    style I fill:#F0E68C
```

---

## 🔬 Discrete Lyapunov Gate Implementation

### Algorithm Flow

```mermaid
flowchart TD
    START([Start: State x_t]) --> COMPUTE[Compute E_t = V=x_t]
    COMPUTE --> PROPOSE[Propose Update → x_t+1]
    PROPOSE --> ENERGY[Compute E_t+1 = V=x_t+1]
    ENERGY --> DELTA[ΔV = E_t+1 - E_t]
    DELTA --> CHECK{ΔV > threshold?}
    
    CHECK -->|Yes: Violation| REJECT[Reject Update]
    CHECK -->|No: Safe| ACCEPT[Accept Update]
    
    REJECT --> SHRINK[r_t+1 = r_t × β]
    ACCEPT --> EXPAND[r_t+1 = r_t × α]
    
    SHRINK --> LOG1[Log: Violation]
    EXPAND --> LOG2[Log: Success]
    
    LOG1 --> EMA1[Update EMA: δ̄ = λΔV + =1-λ δ̄]
    LOG2 --> EMA2[Update EMA: δ̄ = λΔV + =1-λ δ̄]
    
    EMA1 --> NEXT([Next Iteration t+1])
    EMA2 --> NEXT
    
    style REJECT fill:#FF6B6B
    style ACCEPT fill:#51CF66
    style SHRINK fill:#FFA94D
    style EXPAND fill:#74C0FC
```

### Python Implementation

```python
# From src/compitum/control.py (Enhanced Snippet)
import numpy as np
from typing import Tuple, Optional

class LyapunovController:
    """SRMF Controller with Lyapunov-based gating."""
    
    def __init__(
        self,
        initial_radius: float = 1.0,
        shrink_factor: float = 0.5,
        expand_factor: float = 1.1,
        ema_alpha: float = 0.2,
        threshold: float = 0.0
    ):
        self.r_t = initial_radius
        self.beta = shrink_factor
        self.alpha = expand_factor
        self.lambda_ema = ema_alpha
        self.threshold = threshold
        self.delta_ema = 0.0
        self.history = []
    
    def lyapunov_gate(
        self, 
        E_t: float, 
        E_tp1: float
    ) -> Tuple[float, bool, dict]:
        """
        Gate update based on Lyapunov criterion.
        
        Args:
            E_t: Current free energy (Lyapunov function value)
            E_tp1: Proposed free energy after update
            
        Returns:
            (new_radius, accept_flag, metrics_dict)
        """
        delta_V = E_tp1 - E_t
        
        # Update EMA for smoothed drift signal
        self.delta_ema = (
            self.lambda_ema * delta_V + 
            (1 - self.lambda_ema) * self.delta_ema
        )
        
        # Gate decision
        if delta_V > self.threshold:
            # Violation: energy increase
            r_new = self.r_t * self.beta
            accept = False
            status = "REJECT"
        else:
            # Safe: energy decrease or stable
            r_new = min(self.r_t * self.alpha, 2.0)  # Cap expansion
            accept = True
            status = "ACCEPT"
        
        # Update trust radius
        self.r_t = max(r_new, 0.01)  # Floor at 1% of initial
        
        # Log metrics
        metrics = {
            "delta_V": delta_V,
            "delta_ema": self.delta_ema,
            "radius": self.r_t,
            "status": status,
            "threshold": self.threshold
        }
        self.history.append(metrics)
        
        return self.r_t, accept, metrics

# Example Usage: Trajectory Validation
def validate_trajectory():
    """Demonstrate Lyapunov gating on a noisy descent."""
    
    # Simulated free energy trajectory
    E_trajectory = [
        1.00,  # Initial
        0.75,  # Good descent
        0.60,  # Continued descent
        0.65,  # Small increase (noise)
        0.50,  # Recovery descent
        0.55,  # Another violation
        0.40,  # Strong descent
        0.35   # Convergence
    ]
    
    controller = LyapunovController(
        initial_radius=1.0,
        shrink_factor=0.5,
        expand_factor=1.05,
        ema_alpha=0.3
    )
    
    print("=" * 60)
    print("Lyapunov Trajectory Validation")
    print("=" * 60)
    
    for t in range(1, len(E_trajectory)):
        E_t = E_trajectory[t-1]
        E_tp1 = E_trajectory[t]
        
        r_new, accepted, metrics = controller.lyapunov_gate(E_t, E_tp1)
        
        symbol = "✓" if accepted else "✗"
        print(f"\nStep {t}: {symbol} {metrics['status']}")
        print(f"  E_t={E_t:.3f} → E_t+1={E_tp1:.3f}")
        print(f"  ΔV={metrics['delta_V']:+.3f} (EMA: {metrics['delta_ema']:+.3f})")
        print(f"  Trust Radius: r={metrics['radius']:.3f}")
    
    print("\n" + "=" * 60)
    print("Summary Statistics")
    print("=" * 60)
    
    accepts = sum(1 for h in controller.history if h['status'] == 'ACCEPT')
    rejects = len(controller.history) - accepts
    final_radius = controller.history[-1]['radius']
    
    print(f"Accepted: {accepts}/{len(controller.history)} ({100*accepts/len(controller.history):.1f}%)")
    print(f"Rejected: {rejects}/{len(controller.history)} ({100*rejects/len(controller.history):.1f}%)")
    print(f"Final Radius: {final_radius:.3f}")
    print(f"Final EMA Drift: {controller.delta_ema:+.4f}")

if __name__ == "__main__":
    validate_trajectory()
```

### Output Example

```
============================================================
Lyapunov Trajectory Validation
============================================================

Step 1: ✓ ACCEPT
  E_t=1.000 → E_t+1=0.750
  ΔV=-0.250 (EMA: -0.075)
  Trust Radius: r=1.050

Step 2: ✓ ACCEPT
  E_t=0.750 → E_t+1=0.600
  ΔV=-0.150 (EMA: -0.097)
  Trust Radius: r=1.103

Step 3: ✗ REJECT
  E_t=0.600 → E_t+1=0.650
  ΔV=+0.050 (EMA: -0.053)
  Trust Radius: r=0.551

Step 4: ✓ ACCEPT
  E_t=0.650 → E_t+1=0.500
  ΔV=-0.150 (EMA: -0.082)
  Trust Radius: r=0.579
```

---

## 🎓 Approachable Layer: The Energy Budget Analogy

### The Ball-in-Valley Metaphor

```mermaid
graph TD
    subgraph "Stability Landscape"
        A[High Energy State] -->|ΔV < 0| B[Medium Energy]
        B -->|ΔV < 0| C[Low Energy]
        C -->|ΔV ≈ 0| D[Equilibrium ⚖️]
        
        A -.ΔV > 0 REJECTED.-> E[❌ Uphill Step Blocked]
        B -.ΔV > 0 REJECTED.-> E
        
        E -.Shrink Radius.-> F[Smaller Trust Region]
        F --> B
    end
    
    style D fill:#90EE90,stroke:#228B22,stroke-width:3px
    style E fill:#FFB6C1,stroke:#DC143C,stroke-width:2px
    style F fill:#FFD700,stroke:#FF8C00,stroke-width:2px
```

### Classroom Application: Group Task Energy

Think of classroom dynamics where **V represents cognitive load** or **task fatigue**:

1. **Initial State** (V=1.0): Fresh start, high energy reserve
2. **Good Steps** (ΔV<0): Tasks that reduce confusion, build understanding
3. **Bad Steps** (ΔV>0): Activities that increase frustration or cognitive overload
4. **Lyapunov Gate**: Veto activities that spike load; adjust difficulty (trust radius)

```mermaid
journey
    title Student Learning Journey with Lyapunov Control
    section Morning Lesson
      Warm-up Activity: 5: Low Load
      Core Concept: 3: Medium Load
      Practice Problems: 4: Managed Load
    section Afternoon Session
      Complex Task Proposed: 1: High Load Risk
      Gate Triggers: 1: ΔV > 0 Detected
      Simplified Alternative: 4: Load Reduced
    section End of Day
      Review & Reflect: 5: Stable Convergence
```

### Key Pedagogical Insights

| Concept | Learning Application | Compitum Parallel |
|---------|---------------------|-------------------|
| **V(x)** | Cognitive load metric | Free energy E |
| **ΔV ≤ 0** | Tasks don't overwhelm | Safe query routing |
| **Trust Radius** | Difficulty zone of proximal dev. | Adaptive step size |
| **Rejection** | Scaffold down when stuck | Fallback to simpler model |
| **EMA Smoothing** | Assess trends not moments | Rolling performance window |

---

## 📐 Quick-Reference Toolkit

### Essential Definitions

| Element | Mathematical Form | Condition | Interpretation | Compitum Field |
|---------|------------------|-----------|----------------|----------------|
| **Lyapunov Function** | V: ℝⁿ → ℝ₊ | V(x) ≥ 0, V(x*)=0 | "Energy" proxy | `free_energy` |
| **Stability** | ΔV ≤ 0 | Non-increasing | Trajectories bounded | `drift_signal ≤ 0` |
| **Asymptotic** | ΔV < 0 ∀x≠x* | Strictly decreasing | Converges to equilibrium | `avg(ΔE) < -0.01` |
| **Region of Attraction** | Ω_c = {x \| V(x)≤c} | Level set | Safe neighborhood | `r_t` scales c |
| **Trust Radius** | r_t ∈ (0, r_max] | Adaptive bound | Step size limiter | `control.radius` |

### State Transition Matrix

```mermaid
stateDiagram-v2
    [*] --> Stable: Initialize V(x₀)
    
    Stable --> Descending: ΔV < -ε
    Stable --> Marginal: ΔV ≈ 0
    Stable --> Unstable: ΔV > 0
    
    Descending --> Converging: |x_t - x*| → 0
    Descending --> Stable: ΔV ≥ -ε
    
    Marginal --> Descending: Perturbation
    Marginal --> Unstable: External shock
    
    Unstable --> Rejected: Gate activates
    Rejected --> Stable: Radius shrink + revert
    
    Converging --> [*]: Equilibrium reached
    
    note right of Converging
        Asymptotic Stability
        ΔV < 0 consistently
    end note
    
    note right of Rejected
        Safety mechanism
        r_t+1 = β × r_t
    end note
```

---

## ⚠️ Common Pitfalls & Solutions

| Issue | Symptom | Root Cause | Fix | Analogy |
|-------|---------|------------|-----|---------|
| **Aggressive Steps** | Frequent ΔV>0 | Learning rate too high | Lower η; reduce r_t=0.5 | 🏃 Big leaps off cliff—tiptoe instead |
| **Noisy Signals** | Erratic ΔV signs | Stochastic gradients | EMA smoothing (λ=0.2) | 🌪️ Windy hike—average gusts |
| **Local Minima** | V plateaus, not at x* | Non-convex landscape | LaSalle invariance check | 🏔️ Valley escape—scout horizons |
| **No Valid V** | Can't construct ≥0 function | Complex dynamics | Quadratic form x^T Px (LMI) | 🗺️ No map—draw contours |
| **Radius Collapse** | r_t → 0, no progress | Too many rejections | Increase threshold; reset r_t | 🐌 Paralysis—restart with confidence |

### Debugging Decision Tree

```mermaid
flowchart TD
    START{Stability Issue?} --> CHECK1{Many ΔV > 0?}
    
    CHECK1 -->|Yes| FIX1[Reduce Learning Rate η]
    CHECK1 -->|No| CHECK2{V Oscillating?}
    
    CHECK2 -->|Yes| FIX2[Enable EMA Smoothing]
    CHECK2 -->|No| CHECK3{Stuck at Local Min?}
    
    CHECK3 -->|Yes| FIX3[Apply LaSalle Principle]
    CHECK3 -->|No| CHECK4{r_t Too Small?}
    
    CHECK4 -->|Yes| FIX4[Reset Radius + Adjust β]
    CHECK4 -->|No| CHECK5{V Not Well-Defined?}
    
    CHECK5 -->|Yes| FIX5[Redesign V=x as x<sup>T</sup>Px]
    CHECK5 -->|No| SOLVED[System Stable ✓]
    
    FIX1 --> TEST[Test & Monitor]
    FIX2 --> TEST
    FIX3 --> TEST
    FIX4 --> TEST
    FIX5 --> TEST
    
    TEST --> START
    
    style SOLVED fill:#90EE90
    style FIX1 fill:#FFE4B5
    style FIX2 fill:#FFE4B5
    style FIX3 fill:#FFE4B5
    style FIX4 fill:#FFE4B5
    style FIX5 fill:#FFE4B5
```

---

## 🚀 Next Steps: Your Implementation Roadmap

```mermaid
gantt
    title Lyapunov Stability Implementation Timeline
    dateFormat  YYYY-MM-DD
    section Phase 1: Foundations
    Read Documentation           :done,    des1, 2025-01-01, 1d
    Install Compitum            :done,    des2, after des1, 1d
    Run Toy Example             :active,  des3, after des2, 2d
    
    section Phase 2: Integration
    Implement Basic Gate        :         des4, after des3, 3d
    Add EMA Smoothing           :         des5, after des4, 2d
    Tune Hyperparameters        :         des6, after des5, 3d
    
    section Phase 3: Validation
    Test on Real Trajectories   :         des7, after des6, 4d
    Profile Performance         :         des8, after des7, 2d
    Document Findings           :         des9, after des8, 2d
    
    section Phase 4: Advanced
    LaSalle Invariance Check    :         des10, after des9, 3d
    Multi-Scale V Functions     :         des11, after des10, 4d
    Production Deployment       :         des12, after des11, 5d
```

### Hands-On Exercises

1. **Gate a Step (15 min)**
   - Create energy sequence: `[1.0, 0.8, 0.9, 0.7, 0.6]`
   - Implement gate, track rejections
   - Plot r_t evolution

2. **Tune SRMF Controller (30 min)**
   - Vary β ∈ {0.3, 0.5, 0.7, 0.9} in config
   - Measure acceptance rate
   - Find optimal shrink factor

3. **LaSalle Simulation (45 min)**
   - Build 2D nonlinear system
   - Compute invariant set where V̇=0
   - Visualize trajectories converging to set

---

## 🔬 Advanced Topics

### Region of Attraction Analysis

The **region of attraction** (ROA) is the set of initial conditions from which trajectories converge to equilibrium:

```mermaid
graph TD
    subgraph "2D Phase Space"
        A((x*<br/>Equilibrium)) 
        B[Level Set V=0.5] 
        C[Level Set V=1.0]
        D[Level Set V=2.0]
        E[Boundary of ROA]
        
        B --> A
        C --> B
        D --> C
        E -.unstable.-> F[Divergence]
        
        G[Initial State x₀] --> C
        H[Safe x₁] --> B
        I[Risky x₂] --> D
        J[Outside x₃] --> F
    end
    
    style A fill:#32CD32,stroke:#228B22,stroke-width:4px
    style B fill:#98FB98,stroke:#228B22,stroke-width:2px
    style C fill:#F0E68C,stroke:#DAA520,stroke-width:2px
    style D fill:#FFB6C1,stroke:#DC143C,stroke-width:2px
    style F fill:#FF6347,stroke:#8B0000,stroke-width:2px
```

**Key Properties:**
- **Sublevel sets**: Ω_c = {x | V(x) ≤ c} are forward invariant if V̇ ≤ 0 on boundary
- **Largest estimate**: ROA ⊆ Ω_c for largest c where V̇ < 0 strictly
- **Trust radius connection**: r_t dynamically bounds exploration within estimated ROA

### LaSalle's Invariance Principle

When V̇ = 0 along trajectories (not strictly decreasing), **LaSalle's theorem** identifies ultimate convergence:

```mermaid
flowchart LR
    A[System Trajectory] --> B{V̇ ≤ 0?}
    B -->|Yes| C[Find Set E: V̇=0]
    C --> D[Identify Largest<br/>Invariant Set M ⊆ E]
    D --> E[Trajectories → M<br/>as t → ∞]
    
    B -->|No| F[Standard Lyapunov<br/>Asymptotic Stability]
    
    style C fill:#FFE4B5
    style D fill:#87CEEB
    style E fill:#90EE90
    style F fill:#98FB98
```

**Example**: Pendulum with friction
- V = kinetic + potential energy
- V̇ = -c·(angular velocity)² ≤ 0
- E = {(θ, ω) | ω = 0} (all positions, zero velocity)
- M = {(0, 0)} (only downward equilibrium is invariant)

### Barbalat's Lemma Application

**Barbalat's Lemma**: If f(t) has finite limit as t→∞ and f is uniformly continuous, then ḟ(t) → 0.

**Usage in adaptive control**:
```mermaid
sequenceDiagram
    participant V as Lyapunov Function V(t)
    participant Integral as ∫V̇(τ)dτ
    participant Derivative as V̇(t)
    participant Convergence as Parameter Error
    
    V->>Integral: V bounded below (≥0)
    V->>Integral: V̇ ≤ 0 (non-increasing)
    Integral->>Integral: ∫₀^∞ V̇ < ∞ (finite)
    Note over Integral: V has limit (exists)
    
    Derivative->>Derivative: V̈ bounded (uniform cont.)
    Derivative->>Convergence: By Barbalat: V̇ → 0
    Convergence->>Convergence: Tracking error → 0
```

### Practical Design Patterns

#### Pattern 1: Quadratic Lyapunov for Linear Systems

For linear system ẋ = Ax, use V = x^T P x where P solves:
```
A^T P + P A = -Q  (Lyapunov equation)
```
with Q > 0 (positive definite).

```python
import numpy as np
from scipy.linalg import solve_continuous_lyapunov

# System matrix
A = np.array([[-1, 2], [-3, -2]])

# Choose Q (typically identity)
Q = np.eye(2)

# Solve for P
P = solve_continuous_lyapunov(A.T, -Q)

def lyapunov_quadratic(x):
    """Quadratic Lyapunov function."""
    return x.T @ P @ x

def lyapunov_derivative(x):
    """Time derivative along trajectories."""
    return x.T @ (A.T @ P + P @ A) @ x  # Should equal -x.T @ Q @ x
```

#### Pattern 2: Energy Shaping for Mechanical Systems

For Hamiltonian systems (robots, vehicles):
```
V = (KE - KE_desired) + (PE - PE_desired) + cross_terms
```

```mermaid
graph LR
    A[Desired Energy] --> B[Shape V as<br/>Energy Error]
    B --> C[Damping Injection<br/>ensures V̇ < 0]
    C --> D[Passive Control Law]
    
    E[Actual State] --> F[Compute Energy Gap]
    F --> B
    
    style A fill:#FFE4B5
    style D fill:#90EE90
```

#### Pattern 3: Multiple Lyapunov Functions (Switching)

For hybrid systems or multi-model scenarios:

```mermaid
stateDiagram-v2
    [*] --> Model1: Init
    
    Model1 --> Model2: V₁ increases
    Model2 --> Model3: V₂ increases
    Model3 --> Model1: V₃ increases
    
    Model1 --> Converged: V₁ small & stable
    Model2 --> Converged: V₂ small & stable
    Model3 --> Converged: V₃ small & stable
    
    Converged --> [*]
    
    note right of Model1
        V₁: Fast dynamics
        Tight trust radius
    end note
    
    note right of Model2
        V₂: Medium dynamics
        Moderate radius
    end note
    
    note right of Model3
        V₃: Slow dynamics
        Wide radius
    end note
```

**Switching logic**:
```python
def select_lyapunov(state, models):
    """Choose Lyapunov function with smallest value."""
    values = [V_i(state) for V_i in models]
    return np.argmin(values), min(values)
```

---

## 🎯 Compitum-Specific Integration

### Architecture Overview

```mermaid
graph TB
    subgraph "User Layer"
        Q[Query Input]
    end
    
    subgraph "Routing Layer"
        R[Router]
        TRB[Trust Region<br/>Boundary Check]
    end
    
    subgraph "Energy Layer"
        E1[Free Energy E_t<br/>Computation]
        E2[Projected E_t+1<br/>Estimation]
    end
    
    subgraph "Control Layer"
        LG[Lyapunov Gate]
        RM[Radius Manager]
        EMA[EMA Smoother]
    end
    
    subgraph "Execution Layer"
        U[Update Executor]
        L[Logger]
    end
    
    Q --> R
    R --> TRB
    TRB -->|Within r_t| E1
    TRB -->|Outside r_t| REJECT[Reject: OOB]
    
    E1 --> E2
    E2 --> LG
    
    LG -->|ΔV ≤ 0| U
    LG -->|ΔV > 0| RM
    
    RM --> EMA
    EMA --> TRB
    
    U --> L
    RM --> L
    
    style LG fill:#87CEEB,stroke:#4682B4,stroke-width:3px
    style REJECT fill:#FFB6C1
    style U fill:#90EE90
```

### Configuration Parameters

```yaml
# config/lyapunov.yaml (Example)
lyapunov:
  controller:
    initial_radius: 1.0
    shrink_factor: 0.5        # β: reduce on violations
    expand_factor: 1.05       # α: grow on success
    min_radius: 0.01          # Floor to prevent collapse
    max_radius: 2.0           # Ceiling for safety
    
  gating:
    threshold: 0.0            # ΔV tolerance
    strict_mode: false        # If true, reject ΔV ≥ 0
    
  smoothing:
    ema_alpha: 0.2           # λ: weight for new observations
    window_size: 10          # Rolling statistics window
    
  monitoring:
    log_violations: true
    alert_threshold: 0.3     # Fraction of rejections
    save_history: true
    
  advanced:
    use_lasalle: false       # Enable invariance checks
    adaptive_threshold: true # Adjust threshold based on noise
    multi_scale: false       # Multiple V functions
```

### Metrics Dashboard Schema

```json
{
  "session_id": "abc123",
  "timestamp": "2025-11-03T14:23:45Z",
  "lyapunov_metrics": {
    "energy": {
      "current": 0.45,
      "previous": 0.52,
      "delta": -0.07,
      "delta_ema": -0.05
    },
    "trust_radius": {
      "current": 0.85,
      "change": -0.15,
      "history": [1.0, 0.95, 0.85]
    },
    "gate_decision": {
      "accepted": true,
      "threshold": 0.0,
      "margin": -0.07
    },
    "stability_indicators": {
      "consecutive_descents": 8,
      "acceptance_rate": 0.89,
      "convergence_score": 0.76
    }
  }
}
```

---

## 🧪 Interactive Examples

### Example 1: Noisy Gradient Descent

Simulate Lyapunov-gated optimization with stochastic gradients:

```python
import numpy as np
import matplotlib.pyplot as plt

def rosenbrock(x, y):
    """Rosenbrock function (non-convex test)."""
    return (1 - x)**2 + 100*(y - x**2)**2

def noisy_gradient(x, y, noise_std=0.1):
    """Gradient with additive noise."""
    grad = np.array([
        -2*(1 - x) - 400*x*(y - x**2),
        200*(y - x**2)
    ])
    noise = np.random.randn(2) * noise_std
    return grad + noise

# Initialize
x_traj = [np.array([-0.5, 2.0])]  # Start away from minimum
controller = LyapunovController(initial_radius=0.5, ema_alpha=0.3)
learning_rate = 0.001

for step in range(200):
    x = x_traj[-1]
    E_t = rosenbrock(x[0], x[1])  # Current energy
    
    # Propose step
    grad = noisy_gradient(x[0], x[1])
    x_proposal = x - learning_rate * grad
    E_tp1 = rosenbrock(x_proposal[0], x_proposal[1])
    
    # Gate
    r_new, accept, metrics = controller.lyapunov_gate(E_t, E_tp1)
    
    if accept:
        x_traj.append(x_proposal)
    else:
        x_traj.append(x)  # Stay put
        learning_rate *= 0.9  # Reduce step size

# Visualization code would plot trajectory overlaid on Rosenbrock contours
```

### Example 2: Classroom Task Sequencing

Model cognitive load for educational content:

```python
class TaskSequencer:
    """Lyapunov-based adaptive task difficulty manager."""
    
    def __init__(self):
        self.controller = LyapunovController(initial_radius=1.0)
        self.student_load = 0.5  # Initial cognitive load
        
    def assess_load(self, task_complexity: float, student_state: dict) -> float:
        """Estimate cognitive load for proposed task."""
        base_load = task_complexity
        fatigue_factor = student_state.get('fatigue', 0)
        confidence_bonus = student_state.get('confidence', 0.5)
        
        return base_load * (1 + fatigue_factor) * (2 - confidence_bonus)
    
    def propose_task(self, task_pool: list, student_state: dict) -> dict:
        """Select next task using Lyapunov stability."""
        current_load = self.student_load
        
        for task in sorted(task_pool, key=lambda t: t['complexity']):
            proposed_load = self.assess_load(task['complexity'], student_state)
            
            r, accept, metrics = self.controller.lyapunov_gate(
                current_load, 
                proposed_load
            )
            
            if accept:
                self.student_load = proposed_load
                return {
                    'task': task,
                    'expected_load': proposed_load,
                    'gate_decision': metrics
                }
        
        # If all rejected, return recovery task
        return {
            'task': {'name': 'Review', 'complexity': 0.1},
            'expected_load': 0.1,
            'gate_decision': {'status': 'RECOVERY'}
        }

# Usage
sequencer = TaskSequencer()
tasks = [
    {'name': 'Basic Algebra', 'complexity': 0.3},
    {'name': 'Word Problems', 'complexity': 0.6},
    {'name': 'Proof Writing', 'complexity': 0.9}
]
student = {'fatigue': 0.2, 'confidence': 0.7}

next_task = sequencer.propose_task(tasks, student)
print(f"Assigned: {next_task['task']['name']}")
```

---

## 📊 Performance Characteristics

### Computational Complexity

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| V(x) computation | O(n) | O(1) | Linear in state dimension |
| ΔV calculation | O(1) | O(1) | Simple subtraction |
| EMA update | O(1) | O(1) | Fixed memory |
| Gate decision | O(1) | O(1) | Threshold comparison |
| History logging | O(1) | O(T) | T = trajectory length |

### Scalability Analysis

```mermaid
graph LR
    subgraph "State Dimension n"
        A[n < 10] --> B[Real-time: <1ms]
        C[10 ≤ n < 100] --> D[Interactive: <10ms]
        E[n ≥ 100] --> F[Batch: <100ms]
    end
    
    subgraph "Trajectory Length T"
        G[T < 1000] --> H[In-memory]
        I[1000 ≤ T < 10⁶] --> J[Streaming]
        K[T ≥ 10⁶] --> L[Checkpointing]
    end
    
    style B fill:#90EE90
    style D fill:#F0E68C
    style F fill:#FFB6C1
```

### Accuracy vs. Responsiveness Tradeoff

```mermaid
graph TD
    A[EMA Alpha λ] --> B{λ → 0}
    A --> C{λ → 1}
    
    B --> D[Smooth, Slow Response]
    C --> E[Noisy, Fast Response]
    
    D --> F[Good for:<br/>- Stable environments<br/>- Long-term trends]
    E --> G[Good for:<br/>- Rapid changes<br/>- Reactive control]
    
    H[Sweet Spot:<br/>λ ≈ 0.2-0.3] --> I[Balanced:<br/>- Filters noise<br/>- Tracks dynamics]
    
    style H fill:#FFD700,stroke:#FF8C00,stroke-width:3px
    style I fill:#90EE90
```

---

## 📚 References & Further Reading

### Primary Sources

- **Lyapunov, A.M. (1892)**: "The General Problem of the Stability of Motion" — Original dissertation establishing direct method
- **LaSalle, J.P. (1960)**: "Some Extensions of Liapunov's Second Method" — Invariance principle for non-strict Lyapunov functions
- **Barbalat, I. (1959)**: "Systèmes d'équations différentielles d'oscillations non linéaires" — Lemma for uniform continuity

### Modern Texts

- **Khalil, H.K. (2002)**: *Nonlinear Systems* (3rd ed.) — Comprehensive reference, Chapters 4-5
- **Slotine, J.J.E. & Li, W. (1991)**: *Applied Nonlinear Control* — Robotics applications, adaptive control
- **Sastry, S. (1999)**: *Nonlinear Systems: Analysis, Stability, and Control* — Geometric perspective

### Compitum Resources

```mermaid
mindmap
  root((Compitum Docs))
    Control Module
      control.py
      SRMF Algorithm
      Trust Radius Logic
    Energy Computation
      energy.py
      Free Energy E
      Distance Metrics
    Routing
      router.py
      Feasibility Checks
      Logging
    Design Philosophy
      Design-Notes.md
      Drift Signals
      Stability Guarantees
    API Reference
      Output-Format.md
      ΔE Schema
      Metrics Tracking
    Glossary
      trust_region
      lyapunov_function
      region_of_attraction
```

### External Links

- 📦 **Repository**: [github.com/PaulTiffany/compitum](https://github.com/PaulTiffany/compitum)
- 📖 **Wiki Home**: Navigate to `/wiki` for full documentation tree
- 🧪 **Cookbook**: See `examples/lyapunov_demo.py` for runnable examples
- 💬 **Discussions**: [GitHub Discussions](https://github.com/PaulTiffany/compitum/discussions) for Q&A

---

## ❓ Frequently Asked Questions

<details>
<summary><strong>Q: How do I choose the right Lyapunov function V for my system?</strong></summary>

**A:** Selection strategy by system type:

```mermaid
flowchart TD
    START{System Type?} --> LINEAR{Linear?}
    START --> MECHANICAL{Mechanical?}
    START --> CUSTOM{Custom/Complex?}
    
    LINEAR --> QUAD[Quadratic: V = x^T P x]
    QUAD --> SOLVE[Solve Lyapunov Equation:<br/>A^T P + PA = -Q]
    
    MECHANICAL --> ENERGY[Natural Energy:<br/>V = KE + PE]
    ENERGY --> SHAPE[Add Shaping Terms if Needed]
    
    CUSTOM --> TRY1[Try: Sum of Squares]
    TRY1 --> TRY2[Try: Weighted Norm]
    TRY2 --> TRY3[Try: LMI Optimization]
    TRY3 --> VERIFY{V̇ ≤ 0?}
    
    VERIFY -->|Yes| DONE[✓ Valid Function]
    VERIFY -->|No| ITERATE[Adjust Weights/Terms]
    ITERATE --> TRY1
    
    style DONE fill:#90EE90
    style ITERATE fill:#FFE4B5
```

**For Compitum**: Free energy E serves as natural V due to optimization structure.

</details>

<details>
<summary><strong>Q: What if my system has multiple equilibria?</strong></summary>

**A:** Use **local Lyapunov analysis** for each equilibrium separately, or employ **multiple Lyapunov functions** with switching logic:

```python
def multi_equilibrium_control(state, equilibria, V_functions):
    """Handle multiple attractors."""
    distances = [np.linalg.norm(state - eq) for eq in equilibria]
    nearest_idx = np.argmin(distances)
    
    # Use Lyapunov function associated with nearest equilibrium
    V = V_functions[nearest_idx]
    return V(state), nearest_idx
```

**Visualization**:
```mermaid
graph TD
    A[Global State Space] --> B[Basin 1<br/>Equilibrium x₁*]
    A --> C[Basin 2<br/>Equilibrium x₂*]
    A --> D[Basin 3<br/>Equilibrium x₃*]
    
    B --> E[V₁: Lyapunov for x₁*]
    C --> F[V₂: Lyapunov for x₂*]
    D --> G[V₃: Lyapunov for x₃*]
    
    style B fill:#98FB98
    style C fill:#87CEEB
    style D fill:#FFB6C1
```

</details>

<details>
<summary><strong>Q: How do I tune β (shrink factor) and α (expand factor)?</strong></summary>

**A:** Tuning guide based on system characteristics:

| System Property | Recommended β | Recommended α | Rationale |
|----------------|---------------|---------------|-----------|
| **High noise** | 0.7-0.9 | 1.01-1.05 | Gentle adjustments |
| **Low noise** | 0.3-0.5 | 1.1-1.2 | Aggressive recovery |
| **Slow dynamics** | 0.5-0.7 | 1.05-1.1 | Moderate adaptation |
| **Fast dynamics** | 0.3-0.6 | 1.1-1.3 | Quick response |
| **Safety-critical** | 0.8-0.95 | 1.01-1.03 | Conservative |

**Empirical tuning loop**:
```python
def auto_tune_factors(trajectory_data):
    """Find optimal β, α from historical data."""
    best_acceptance = 0
    best_params = None
    
    for beta in [0.3, 0.5, 0.7, 0.9]:
        for alpha in [1.01, 1.05, 1.1, 1.2]:
            controller = LyapunovController(
                shrink_factor=beta,
                expand_factor=alpha
            )
            acceptance_rate = simulate(controller, trajectory_data)
            
            if 0.7 <= acceptance_rate <= 0.9:  # Target range
                if acceptance_rate > best_acceptance:
                    best_acceptance = acceptance_rate
                    best_params = (beta, alpha)
    
    return best_params
```

</details>

<details>
<summary><strong>Q: Can Lyapunov methods guarantee global stability?</strong></summary>

**A:** **Local vs. Global Stability**:

```mermaid
graph LR
    A[Lyapunov Function V] --> B{Properties?}
    
    B --> C[V̇ < 0 locally<br/>+ V bounded below]
    C --> D[Local Asymptotic<br/>Stability]
    
    B --> E[V̇ < 0 globally<br/>+ V radially unbounded]
    E --> F[Global Asymptotic<br/>Stability]
    
    D --> G[Limited ROA]
    F --> H[All trajectories<br/>converge]
    
    style F fill:#90EE90,stroke:#228B22,stroke-width:3px
    style D fill:#F0E68C
```

**Global conditions require**:
1. V(x) → ∞ as ||x|| → ∞ (radially unbounded)
2. V̇(x) < 0 for all x ≠ x* (not just locally)
3. Single equilibrium point

**Compitum context**: Provides local stability within trust region; global convergence not guaranteed due to multi-modal loss landscapes.

</details>

<details>
<summary><strong>Q: What's the difference between Lyapunov stability and bounded stability?</strong></summary>

**A:** **Stability Hierarchy**:

```mermaid
graph TD
    A[Lyapunov Stable] --> B[Trajectories stay<br/>in neighborhood]
    A --> C[V̇ ≤ 0]
    
    D[Asymptotically Stable] --> E[Trajectories<br/>converge to x*]
    D --> F[V̇ < 0 off equilibrium]
    D --> A
    
    G[Exponentially Stable] --> H[Convergence with<br/>exponential rate]
    G --> I[V̇ ≤ -αV]
    G --> D
    
    J[Bounded Stability] --> K[Trajectories<br/>stay within bound]
    J -.weaker.-> A
    
    style D fill:#90EE90
    style G fill:#32CD32
    style A fill:#F0E68C
    style J fill:#FFB6C1
```

**Key distinctions**:
- **Lyapunov**: Formally certified via V function
- **Bounded**: Empirical observation, no certificate
- **Asymptotic**: Adds convergence guarantee
- **Exponential**: Adds rate guarantee

</details>

<details>
<summary><strong>Q: How does EMA smoothing affect stability guarantees?</strong></summary>

**A:** **Tradeoff Analysis**:

| Aspect | Raw ΔV | EMA-smoothed δ̄ |
|--------|---------|----------------|
| **Stability Certificate** | ✓ Rigorous | ⚠️ Approximate |
| **Noise Robustness** | ✗ Sensitive | ✓ Filtered |
| **Reaction Speed** | ✓ Immediate | ⚠️ Delayed (λ-dependent) |
| **Practical Use** | Research | Production |

**Theoretical note**: EMA introduces lag, so formal Lyapunov theorem doesn't strictly apply to gating decisions based on δ̄. However, if δ̄ < 0 consistently, underlying ΔV trends negative.

**Safety approach**:
```python
def conservative_gate(E_t, E_tp1, delta_ema, strict_mode=False):
    """Dual-criterion gating."""
    delta_V = E_tp1 - E_t
    
    if strict_mode:
        # Require BOTH raw and smoothed descent
        return (delta_V <= 0) and (delta_ema <= 0)
    else:
        # Allow EMA override for noise tolerance
        return delta_ema <= 0
```

</details>

---

## 🎨 Visual Playground: Interactive Concepts

### Concept 1: Energy Landscape Navigator

**Scenario**: 2D quadratic bowl with noisy steps

```mermaid
graph TD
    subgraph "Energy Contours (Bird's Eye View)"
        A((x* = Origin<br/>V=0))
        B[V = 0.25]
        C[V = 1.0]
        D[V = 2.25]
        E[V = 4.0]
        
        B -.Descent.-> A
        C -.Descent.-> B
        D -.Descent.-> C
        E -.Descent.-> D
        
        F[Step 1: -0.3] --> C
        G[Step 2: -0.5] --> B
        H[Step 3: +0.1<br/>❌ REJECTED] -.Shrink r.-> C
        I[Step 4: -0.2] --> B
    end
    
    style A fill:#32CD32,stroke:#228B22,stroke-width:4px
    style H fill:#FF6347
```

**Interpretation**: Each rejected step (uphill) triggers radius reduction, constraining future steps to safer neighborhoods.

### Concept 2: Trust Radius Evolution

**Dynamic adaptation over 100 iterations**:

```
Iteration    0:  r = 1.00  [■■■■■■■■■■]
Iteration   10:  r = 0.85  [■■■■■■■■▫▫]  (Few violations)
Iteration   25:  r = 0.45  [■■■■▫▫▫▫▫▫]  (High noise period)
Iteration   50:  r = 0.68  [■■■■■■▫▫▫▫]  (Recovery)
Iteration   75:  r = 0.92  [■■■■■■■■■▫]  (Stable descent)
Iteration  100:  r = 1.15  [■■■■■■■■■■■] (Expansion phase)
```

### Concept 3: Multi-Modal Landscape (LaSalle Application)

```mermaid
graph TD
    subgraph "Non-Convex Energy Surface"
        A[Local Min 1<br/>V = 0.1]
        B[Local Min 2<br/>V = 0.15]
        C[Saddle Point<br/>V̇ = 0]
        D[Global Min<br/>V = 0]
        
        E[Trajectory α] --> C
        C --> D
        
        F[Trajectory β] --> A
        G[Trajectory γ] --> B
        
        H[LaSalle Set:<br/>V̇ = 0] --> I{Invariant?}
        I -->|Yes| A
        I -->|Yes| B
        I -->|Yes| D
        I -->|No| C
    end
    
    style D fill:#32CD32,stroke:#228B22,stroke-width:4px
    style A fill:#F0E68C
    style B fill:#F0E68C
    style C fill:#FFB6C1
```

**Key Insight**: Without strict V̇ < 0, LaSalle identifies where trajectories ultimately settle (local minima are invariant; saddles are not).

---

## 🛠️ Practical Workflow Templates

### Template 1: New System Integration

```mermaid
flowchart LR
    A[Define State Space] --> B[Identify Equilibrium x*]
    B --> C[Choose/Design V=x]
    C --> D[Verify V=x* = 0]
    D --> E[Compute/Estimate V̇]
    
    E --> F{V̇ ≤ 0?}
    F -->|No| G[Redesign V or<br/>Constrain Domain]
    G --> C
    
    F -->|Yes| H[Set Initial r₀]
    H --> I[Configure β, α, λ]
    I --> J[Implement Gate Loop]
    
    J --> K[Test on Toy Data]
    K --> L{Acceptance<br/>70-90%?}
    
    L -->|No| M[Tune Parameters]
    M --> I
    
    L -->|Yes| N[Deploy to Production]
    N --> O[Monitor Metrics]
    O --> P[Adjust as Needed]
    
    style N fill:#90EE90,stroke:#228B22,stroke-width:3px
```

### Template 2: Debugging Workflow

```mermaid
flowchart TD
    START[Stability Issue Detected] --> Q1{Symptom?}
    
    Q1 -->|Too many rejections| A1[Check: ΔV distribution]
    A1 --> A2{Most ΔV > 0?}
    A2 -->|Yes| A3[Reduce learning rate η]
    A2 -->|No| A4[Increase threshold or λ]
    
    Q1 -->|No convergence| B1[Check: V trajectory]
    B1 --> B2{V plateauing?}
    B2 -->|Yes| B3[Apply LaSalle analysis]
    B2 -->|No| B4[Increase iterations]
    
    Q1 -->|r_t → 0| C1[Check: β too aggressive]
    C1 --> C2[Increase β or reset r]
    
    Q1 -->|Oscillations| D1[Enable EMA smoothing]
    D1 --> D2[Lower λ for more damping]
    
    A3 --> RETEST[Retest System]
    A4 --> RETEST
    B3 --> RETEST
    B4 --> RETEST
    C2 --> RETEST
    D2 --> RETEST
    
    RETEST --> SOLVED{Resolved?}
    SOLVED -->|Yes| END[✓ Stable]
    SOLVED -->|No| START
    
    style END fill:#90EE90
    style START fill:#FFB6C1
```

---

## 🔗 Cross-References

- [[Design-Notes]]: Drift signal architecture and philosophical motivation
- [[Output-Format]]: Schema for ΔE logging and metric serialization  
- [[Glossary]]: Formal definitions of `trust_region`, `free_energy`, `drift_signal`
- [[Cookbook]]: Step-by-step tutorials with code examples
- [[API-Reference]]: Function signatures and parameter specifications

---

<div align="center">

**Navigation**

[← Previous: Energy Computation](Energy-Computation.md) | [Home](README.md) | [Next: SRMF Controller →](SRMF-Controller.md)

---

## 📋 Quick Implementation Checklist

```mermaid
graph LR
    A[☐ Read Docs] --> B[☐ Install Compitum]
    B --> C[☐ Run Example]
    C --> D[☐ Design V=x]
    D --> E[☐ Configure Params]
    E --> F[☐ Implement Gate]
    F --> G[☐ Test & Tune]
    G --> H[☐ Deploy]
    H --> I[☑ Production Ready!]
    
    style I fill:#32CD32,stroke:#228B22,stroke-width:3px
```

### Essential Steps Checklist

- [ ] **Understand theory**: Read Core Principles & watch Mermaid flows
- [ ] **Set up environment**: Clone repo, install dependencies
- [ ] **Run toy example**: Execute `examples/lyapunov_demo.py`
- [ ] **Define your V(x)**: Choose appropriate Lyapunov function
- [ ] **Configure control.yaml**: Set β, α, λ, thresholds
- [ ] **Integrate gate**: Add to your control loop
- [ ] **Validate on test set**: Check acceptance rate 70-90%
- [ ] **Monitor in production**: Log ΔV, r_t, violations
- [ ] **Iterate & tune**: Adjust based on real-world performance

---

## 🎓 Learning Path Recommendations

```mermaid
mindmap
  root((Lyapunov<br/>Mastery))
    Beginner
      Ball-in-Valley Analogy
      Single Toy Example
      Basic Gate Implementation
      Acceptance Rate Monitoring
    Intermediate
      EMA Smoothing
      Parameter Tuning
      Multiple Equilibria
      Energy Landscape Viz
    Advanced
      LaSalle Invariance
      Barbalat's Lemma
      Multi-Scale V Functions
      Hybrid System Switching
    Expert
      Custom V Design
      LMI Optimization
      Formal Verification
      Distributed Systems
```

**Recommended Timeline**:
- **Week 1**: Beginner topics + run examples (4-6 hours)
- **Week 2-3**: Intermediate tuning + integrate with your system (10-15 hours)
- **Month 2**: Advanced topics + optimize for production (15-20 hours)
- **Ongoing**: Expert topics as needed for specific challenges

---

## 🏆 Success Criteria

Your Lyapunov implementation is **production-ready** when:

| Metric | Target | Status |
|--------|--------|--------|
| **Acceptance Rate** | 70-90% | ☐ |
| **Convergence** | ΔV < 0 on average | ☐ |
| **Stability** | No divergence over 1000 steps | ☐ |
| **Robustness** | Handles 20% noise in gradients | ☐ |
| **Efficiency** | Gate decision <1ms | ☐ |
| **Monitoring** | Dashboard with real-time metrics | ☐ |

---

## 📞 Support & Community

```mermaid
graph TD
    A[Need Help?] --> B{Type of Issue?}
    
    B --> C[Bug/Error]
    C --> D[GitHub Issues]
    D --> E[github.com/PaulTiffany/compitum/issues]
    
    B --> F[Question/Discussion]
    F --> G[GitHub Discussions]
    G --> H[github.com/PaulTiffany/compitum/discussions]
    
    B --> I[Feature Request]
    I --> D
    
    B --> J[Documentation]
    J --> K[Wiki Pages]
    K --> L[github.com/PaulTiffany/compitum/wiki]
    
    B --> M[Examples]
    M --> N[Cookbook]
    N --> O[examples/ directory]
    
    style E fill:#87CEEB
    style H fill:#98FB98
    style L fill:#FFE4B5
    style O fill:#DDA0DD
```

**Contributing**: We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

*Last Updated: November 2025 | Compitum v0.2.0*  
*Maintained by: [PaulTiffany](https://github.com/PaulTiffany) | License: MIT*  
*Built with ❤️ for stable AI systems*

</div>

---

## 📄 Document Metadata

```yaml
title: "Lyapunov Stability for Bounded Loops"
version: "2.0-enhanced"
last_updated: "2025-11-03"
authors: ["PaulTiffany", "Claude"]
tags: 
  - stability-theory
  - control-systems
  - lyapunov-functions
  - compitum
  - srmf
category: "Core Concepts"
difficulty: "Intermediate"
estimated_read_time: "25 minutes"
interactive_elements:
  - mermaid_diagrams: 15
  - code_examples: 8
  - tables: 12
prerequisites:
  - Basic calculus (derivatives, integrals)
  - Linear algebra (vectors, matrices)
  - Python programming
  - Understanding of gradient descent
related_docs:
  - "Energy-Computation.md"
  - "SRMF-Controller.md"
  - "Design-Notes.md"
  - "Cookbook.md"
```