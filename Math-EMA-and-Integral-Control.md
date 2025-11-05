# EMA and Integral Control: Smoothing Noisy Signals and Bounding Drift

> **🎯 Quick-Scan Infobox**  
> 
> | Aspect | Details |  
> |--------|---------|  
> | **Target User** | Educators modeling stability in loops, developers tuning controllers; control theory basics assumed |  
> | **Core Goal** | Grasp how EMA filters noise for responsive signals, while integral terms accumulate errors for steady-state fixes—key to trust radius stability |  
> | **Time to First Tune** | ⏱️ 5 mins: Set α=0.5 in config, route a noisy prompt, check radius decay |  
> | **Key Analogy** | 🚗 Like a car's cruise control: EMA smooths speed wobbles, integral nudges back from downhill drifts—without overshooting into spins |  
> | **Compitum Tie** | Powers `SRMFController` in `control.py`; adjusts trust radii from distance/EMA/integral signals |  

---

## 📊 System Overview

```mermaid
graph TD
    A[Noisy Distance Signal d_t] -->|α weighting| B[EMA Filter]
    B -->|Smoothed d̄_t| C[Error Calculator]
    A -->|Raw signal| C
    C -->|e_t = d_t - d̄_t| D[Integral Accumulator]
    D -->|I_t with decay ρ| E[Trust Radius Controller]
    B -->|d̄_t| E
    E -->|r_t+1 = clip exp ...| F[Bounded Trust Radius]
    F -->|Feeds| G[Metric Refits]
    
    style A fill:#ff9999
    style B fill:#99ccff
    style D fill:#99ff99
    style F fill:#ffcc99
    style G fill:#cc99ff
```

---

## 🎓 Core Principles Layer (Technical Backbone)

In Compitum's loops, raw signals (e.g., distance errors in metric space) jitter from predictor variance—EMA damps this for reliable feedback, while integral control sums persistent biases to enforce convergence, tempered by anti-windup to stay Lyapunov-stable.

### Control Flow Architecture

```mermaid
sequenceDiagram
    participant Query as Noisy Query
    participant EMA as EMA Filter (α=0.3)
    participant Integrator as Integral (γ=0.1, ρ=0.99)
    participant Controller as Trust Radius
    participant System as Metric Space
    
    Query->>EMA: d_t = 0.3
    EMA->>EMA: d̄_t = α·d_t + (1-α)·d̄_t-1
    EMA->>Integrator: Smoothed signal d̄_t
    Query->>Integrator: Raw signal d_t
    Integrator->>Integrator: e_t = d_t - d̄_t<br/>I_t = ρ·I_t-1 + γ·e_t
    Integrator->>Controller: Accumulated error I_t
    EMA->>Controller: Smoothed distance d̄_t
    Controller->>Controller: r_t+1 = clip(r_t·exp(-β·d̄_t - κ·I_t))
    Controller->>System: Updated radius r_t+1
    System-->>Query: Bounded updates ‖Δθ‖ ≤ r_t
```

### Historical Context

**EMA Origins**: Robert Brown (1950s) developed exponential smoothing for inventory forecasting
- **Key Insight**: Recent observations matter more than distant history
- **Mathematical Form**: Weighted recursive average with decay

**Integral Control**: Ziegler-Nichols (1942) empirical tuning rules for PID systems
- **Key Insight**: Accumulated error eliminates steady-state bias
- **Modern Evolution**: Åström & Murray (2008) state-space formulation with anti-windup

### Mathematical Framework

For trust radius evolution:

$$r_{t+1} = r_t \exp\left( -\beta (d_t - \bar{d}) - \kappa I_t \right)$$

Where:
- **d_t**: Distance signal at time t
- **β, κ**: Tunable gains (typically 0.5, 0.2)
- **d̄**: EMA-smoothed distance
- **I_t**: Integral accumulator

**Convergence Properties**:
- EMA lag: O(1/α) time steps
- Integral drives: $\lim_{t \to \infty} I_t \to -e_{ss}/\gamma$ (zero steady-state error)
- Bounded updates: $\|\Delta \theta\| \leq r_t$ in quadratic geometry

---

## 🔧 Implementation Deep Dive

### State Transition Diagram

```mermaid
stateDiagram-v2
    [*] --> Initialized: α, γ, ρ, β, κ
    Initialized --> Measuring: Receive d_t
    Measuring --> Filtering: Update EMA
    Filtering --> Integrating: Compute error e_t
    Integrating --> CheckWindup: Update I_t = ρ·I_t-1 + γ·e_t
    CheckWindup --> Clipping: |I_t| > I_max?
    Clipping --> Updating: Apply anti-windup
    CheckWindup --> Updating: Within bounds
    Updating --> RadiusCompute: r_t+1 = exp(...)
    RadiusCompute --> BoundCheck: Clip [r_min, r_max]
    BoundCheck --> [*]: Return r_t+1
    BoundCheck --> Measuring: Next signal
    
    note right of CheckWindup
        Anti-windup prevents
        saturation disasters
    end note
    
    note right of RadiusCompute
        Exponential decay keeps
        Lyapunov stable
    end note
```

### Code Implementation

```python
# From src/compitum/control.py (Enhanced with Annotations)
import numpy as np

class SRMFController:
    """Stabilized Radius Modulation with Filtered Control.
    
    Combines EMA filtering for noise rejection with leaky integration
    for bias correction, ensuring trust radius stays bounded and responsive.
    """
    
    def __init__(self, 
                 alpha: float = 0.3,    # EMA weight (higher = faster response)
                 gamma: float = 0.1,    # Integral gain (error sensitivity)
                 rho: float = 0.99,     # Integral leak (anti-windup)
                 beta: float = 0.5,     # EMA influence on radius
                 kappa: float = 0.2,    # Integral influence on radius
                 r_min: float = 0.1,    # Minimum trust radius
                 r_max: float = 2.0):   # Maximum trust radius
        self.alpha = alpha
        self.gamma = gamma
        self.rho = rho
        self.beta = beta
        self.kappa = kappa
        self.r_min, self.r_max = r_min, r_max
        
        # State variables
        self.d_bar = 0.0   # EMA-smoothed distance
        self.I = 0.0       # Accumulated integral error
        self.r = 1.0       # Current trust radius
        
    def update(self, d_t: float) -> float:
        """Process new distance signal and compute updated trust radius.
        
        Args:
            d_t: Raw distance measurement at time t
            
        Returns:
            Updated trust radius r_t+1
        """
        # Step 1: EMA filtering for noise rejection
        self.d_bar = self.alpha * d_t + (1 - self.alpha) * self.d_bar
        
        # Step 2: Compute tracking error
        e_t = d_t - self.d_bar
        
        # Step 3: Leaky integration with anti-windup
        self.I = self.rho * self.I + self.gamma * e_t
        
        # Step 4: Exponential radius modulation with clipping
        self.r = np.clip(
            self.r * np.exp(-self.beta * self.d_bar - self.kappa * self.I),
            self.r_min, 
            self.r_max
        )
        
        return self.r

# 📈 Example: Response to noisy signals
ctrl = SRMFController(alpha=0.5, gamma=0.1, rho=0.99)

print("Signal | Smoothed | Integral | Radius")
print("-------|----------|----------|-------")
for d in [0.2, 0.3, 0.1, 0.25, 0.22, 0.28, 0.15]:
    r = ctrl.update(d)
    print(f" {d:.2f}  |   {ctrl.d_bar:.3f}  |  {ctrl.I:+.3f}  | {r:.3f}")
```

**Expected Output Pattern**:
- Radius smoothly decays as EMA stabilizes
- Integral accumulates positive bias, accelerating decay
- Anti-windup (ρ < 1) prevents runaway

---

## 🎯 Approachable Layer (Educator's Guide)

### The Thermostat Analogy

```mermaid
graph LR
    A[🌡️ Classroom Temperature] -->|Noisy readings| B[EMA: Average last 3 polls]
    B -->|Smooth trend| C{Too hot?}
    C -->|Yes| D[Integral: Count minutes over target]
    C -->|No| E[Integral: Decay countdown]
    D -->|Accumulated heat minutes| F[🔧 Adjust AC power]
    E -->|Near zero| F
    F -->|Bounded adjustment| G[Comfortable Range]
    
    style A fill:#ffcccc
    style B fill:#cce5ff
    style D fill:#ccffcc
    style G fill:#ffffcc
```

### Classroom Application

**EMA for Student Feedback**:
- Poll quiz scores every class → EMA reveals learning trend
- α = 0.5: Balances recent performance with historical pattern
- Use case: "Class average rising but Sarah's EMA flat → intervention needed"

**Integral for Curriculum Drift**:
- Track cumulative gaps in understanding (e.g., geometry concepts)
- Integral accumulates unmet learning objectives
- Use case: "3 weeks of low scores → integral triggers review unit"

**Anti-Windup as Overcorrection Guard**:
- Don't schedule 5 makeup sessions if 1-2 suffice
- Decay (ρ = 0.95): Gradually forgive past deficits as new material improves

---

## 🛠️ Quick-Reference Toolkit

### Component Comparison

```mermaid
graph TD
    subgraph EMA["🔵 EMA Filter"]
        E1[Purpose: Noise Rejection]
        E2[Parameter: α ∈ 0.1, 1.0]
        E3[Lag: ~1/α steps]
        E4[Trade-off: Speed vs Smoothness]
    end
    
    subgraph INT["🟢 Integral Control"]
        I1[Purpose: Bias Elimination]
        I2[Parameters: γ gain, ρ leak]
        I3[Risk: Windup Saturation]
        I4[Trade-off: Correction vs Stability]
    end
    
    subgraph ANTI["🟡 Anti-Windup"]
        A1[Purpose: Prevent Runaway]
        A2[Methods: Decay ρ, Clipping]
        A3[Critical: Lyapunov Stability]
        A4[Trade-off: Safety vs Aggressiveness]
    end
    
    EMA -->|Feeds| CTRL[Trust Radius Controller]
    INT -->|Feeds| CTRL
    ANTI -->|Bounds| CTRL
    CTRL -->|Output| OUT[r_t ∈ r_min, r_max]
    
    style EMA fill:#cce5ff
    style INT fill:#ccffcc
    style ANTI fill:#ffffcc
    style OUT fill:#ffcccc
```

### Parameter Reference Table

| Component | Definition | Key Param | Typical Range | Role | Compitum Use |  
|-----------|------------|-----------|---------------|------|--------------|  
| **EMA** | Weighted recent avg | α (smoothing) | 0.1–0.7 | Noise filter | Smooths d_t for radius input |  
| **Integral** | Error accumulator | γ (gain) | 0.05–0.2 | Bias corrector | Sums e_t to drive r_t → 0 if drifting |  
| **Leak** | Integral decay | ρ (retention) | 0.95–0.999 | Anti-windup | Prevents exp blowup in saturation |  
| **Trust Radius** | Exp modulation | β, κ (weights) | β: 0.3–0.7<br>κ: 0.1–0.3 | Bound steps | r_t+1 = clip(r_t exp(-signals)) |  
| **Clipping** | Hard bounds | r_min, r_max | [0.05, 3.0] | Safety net | Prevents degenerate radii |  

---

## ⚠️ Common Gotchas & Solutions

### Troubleshooting Decision Tree

```mermaid
graph TD
    START[⚠️ Problem Detected] --> Q1{Radius oscillating?}
    Q1 -->|Yes| Q2{α > 0.5?}
    Q2 -->|Yes| FIX1[Lower α to 0.3<br>Increase smoothing]
    Q2 -->|No| Q3{β or κ too high?}
    Q3 -->|Yes| FIX2[Reduce β/κ by 50%<br>Less aggressive decay]
    Q3 -->|No| FIX3[Check noise variance<br>May need filtering]
    
    Q1 -->|No| Q4{Radius stuck at min/max?}
    Q4 -->|Yes| Q5{I_t saturated?}
    Q5 -->|Yes| FIX4[Decrease ρ to 0.95<br>Faster leak]
    Q5 -->|No| FIX5[Widen r_min/r_max bounds<br>Or check signal range]
    
    Q4 -->|No| Q6{Slow to adapt?}
    Q6 -->|Yes| FIX6[Increase α > 0.5<br>Faster response]
    Q6 -->|No| FIX7[System healthy!<br>Monitor drift]
    
    style START fill:#ff9999
    style FIX1 fill:#99ff99
    style FIX2 fill:#99ff99
    style FIX3 fill:#ffff99
    style FIX4 fill:#99ff99
    style FIX5 fill:#99ccff
    style FIX6 fill:#99ff99
    style FIX7 fill:#99ff99
```

### Detailed Gotchas Table

| Issue | Symptom | Root Cause | Fix | Analogy |  
|-------|---------|------------|-----|---------|  
| **EMA Lag** | Slow to detect new drifts | α too low (e.g., 0.1) | Raise α = 0.5–0.7; match to stride | Foggy rearview—clear the close lens 🔍 |  
| **Windup Runaway** | r_t → 0 or ∞ | ρ = 1.0 (no leak) or no clipping | Enforce ρ < 0.99, add clips; conditional integrate | Flooded engine—drain excess fuel ⛽ |  
| **Over-Damping** | Flat r_t, no adaptation | β/κ too high (>0.8) | Lower β/κ to 0.3–0.5; test on noisy traces | Snooze button loop—set louder alarm ⏰ |  
| **Param Fragility** | Oscillates post-tune | No systematic tuning | Ziegler-Nichols sim: Find K_u, P_u → set gains | Finicky radio—scan for station 📻 |  
| **Clipping Thrash** | Hits bounds repeatedly | Range [r_min, r_max] too narrow | Widen bounds 2x or scale signals | Tight shoes—get the right size 👟 |  

---

## 🎮 Interactive Tuning Guide

### Ziegler-Nichols Method (Simplified)

```mermaid
graph LR
    A[Set I_t = 0, D_t = 0] --> B[Increase β until oscillation]
    B --> C[Record: K_u critical gain, P_u period]
    C --> D[Calculate PI gains:<br>β = 0.45·K_u<br>κ = 0.54·K_u/P_u]
    D --> E[Test with noise]
    E --> F{Stable?}
    F -->|Yes| G[✅ Done]
    F -->|No| H[Reduce gains 20%]
    H --> E
    
    style A fill:#cce5ff
    style G fill:#99ff99
    style H fill:#ffcc99
```

### Tuning Cookbook

**Quick-Start Profiles**:

| Use Case | α | γ | ρ | β | κ | Notes |
|----------|---|---|---|---|---|-------|
| **High Noise** | 0.3 | 0.05 | 0.99 | 0.4 | 0.15 | Max smoothing, gentle correction |
| **Balanced** | 0.5 | 0.1 | 0.99 | 0.5 | 0.2 | Default Compitum settings |
| **Fast Response** | 0.7 | 0.15 | 0.95 | 0.6 | 0.25 | Quick adaptation, higher leak |
| **Research/Tuning** | 0.4 | 0.08 | 0.98 | 0.45 | 0.18 | Conservative for exploration |

**Step-by-Step Tuning**:
1. **Start conservative**: α=0.3, γ=0.05, ρ=0.99
2. **Run test batch**: 50+ queries with typical noise
3. **Check radius plots**: Should decay smoothly, no oscillation
4. **Iterate**:
   - If too slow → Increase α by 0.1
   - If oscillating → Decrease β/κ by 0.1
   - If saturating → Decrease ρ by 0.02
5. **Validate**: Compare against ground truth metrics

---

## 🚀 Next Steps: Your Loop

### Learning Path

```mermaid
journey
    title Control Mastery Journey
    section Basics
      Read This Doc: 5: You
      Set α=0.5 in Config: 4: You
      Run First Batch: 3: You
    section Tuning
      Plot Radius Traces: 4: You
      Compare Profiles: 3: You
      Find Sweet Spot: 5: You
    section Advanced
      Add Derivative Term: 3: You
      Fork control.py: 4: You
      Contribute to Compitum: 5: You, Community
```

### Action Items

- [ ] **Tune a Controller**: Vary α in `config.yaml`, route batch—observe smoother r_t on plots
- [ ] **Simulate PID**: Use cookbook toy loop with noisy d_t; watch I windup sans decay
- [ ] **Extend Derivative**: Add D_t term for predictive damping; see Åström & Murray Ch. 10
- [ ] **Benchmark**: Compare EMA vs simple moving average on your data
- [ ] **Contribute**: Submit tuning profiles to [Compitum repo](https://github.com/PaulTiffany/compitum)

---

## 📚 Additional Resources

### Related Documentation
- `[[Configuration]]` - Setting α, γ, ρ in YAML
- `[[Design-Notes]]` - Drift signal derivations
- `[[Output-Format]]` - Visualizing radius traces
- `[[Cookbook]]` - Toy loop examples
- `[[Glossary]]` - Lyapunov stability, anti-windup

### External References
- **Åström & Murray** (2008). *Feedback Systems: An Introduction for Scientists and Engineers*
- **Åström & Hägglund** (2006). *Advanced PID Control*
- **Brown** (1959). *Statistical Forecasting for Inventory Control*
- **Ziegler & Nichols** (1942). "Optimum Settings for Automatic Controllers"

### Community
- 💬 [Compitum Discussions](https://github.com/PaulTiffany/compitum/discussions)
- 🐛 [Issue Tracker](https://github.com/PaulTiffany/compitum/issues)
- 📖 [Full Documentation](https://github.com/PaulTiffany/compitum/wiki)

---

*Last Updated: 2025-11-03 | Version: 2.0 | Contributors: Compitum Team*