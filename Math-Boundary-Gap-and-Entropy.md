# Boundary: Gap and Entropy in Decision Margins

> **Quick-Scan Infobox**  
> | Aspect | Details |  
> |--------|---------|  
> | **Target User** | Educators teaching ambiguity in models, developers tuning diagnostics; stats/ML basics assumed. |  
> | **Core Goal** | Decode how small utility gaps and high softmax entropy flag decision boundaries—mechanistic uncertainty checks. |  
> | **Time to First Flag** | 3 mins: Route a tie-prone prompt, grep trace for "boundary: true". |  
> | **Key Analogy** | Like a close election: Razor-thin margins (gap) or scattered votes (entropy) scream "recount"—don't rush the call. |  
> | **Compitum Tie** | Flags in `boundary.py`; surfaces in certs for auditable reroutes. |  

---

## 🎯 Conceptual Flow: From Utilities to Boundary Flags

```mermaid
graph TD
    A[Input: Utility Vector U] --> B{Sort Descending}
    B --> C[Compute Gap<br/>g = U₁ - U₂]
    B --> D[Apply Softmax<br/>p = exp⁡τU / Σexp⁡τU]
    D --> E[Calculate Entropy<br/>H = -Σ pᵢ log pᵢ]
    C --> F{Gap < δg?}
    E --> G{H > δh OR<br/>unc_winner > 0.1?}
    F --> H{Boundary Check}
    G --> H
    H -->|Both TRUE| I[🚩 FLAG: Boundary Detected]
    H -->|Otherwise| J[✓ Clear Decision]
    I --> K[Trigger Exploration<br/>Thompson Sample / Reroute]
    J --> L[Proceed with Top Choice]
    
    style I fill:#ff6b6b,stroke:#c92a2a,color:#fff
    style J fill:#51cf66,stroke:#2f9e44,color:#fff
    style K fill:#ffd43b,stroke:#fab005
    style A fill:#e7f5ff,stroke:#339af0
```

---

## 📊 Decision Landscape Visualization

```mermaid
graph LR
    subgraph Clear Decision Space
        A1[U₁ = 0.95] -.->|Large Gap| A2[U₂ = 0.60]
        A3[Low Entropy<br/>H ≈ 0.4]
    end
    
    subgraph Boundary Region
        B1[U₁ = 0.80] -.->|Small Gap 0.05| B2[U₂ = 0.75]
        B3[High Entropy<br/>H ≈ 1.2]
        B4[🚩 Exploration Needed]
    end
    
    subgraph Uniform Ambiguity
        C1[U₁ = 0.70] 
        C2[U₂ = 0.69]
        C3[U₃ = 0.68]
        C4[Max Entropy<br/>H ≈ log k]
        C5[🚩🚩 High Alert]
    end
    
    style Clear fill:#e7f5ff,stroke:#339af0
    style Boundary fill:#fff3bf,stroke:#fab005
    style Uniform fill:#ffe3e3,stroke:#c92a2a
```

---

## 🔬 Core Principles Layer (Technical Backbone)

Boundaries emerge at optima where utilities cluster, signaling ambiguity in selection: A small gap between top candidates risks misrouting, while high entropy in the softmax distribution indicates dispersed probabilities—both proxies for predictive uncertainty in bounded observers.

### Mathematical Foundation

```mermaid
flowchart TB
    subgraph SVM Heritage
        A1[Margin γ = 2/‖w‖]
        A2[Maximize Separation]
        A3[→ Robustness]
    end
    
    subgraph Info Theory
        B1[Entropy H = -Σ pᵢ log pᵢ]
        B2[Average Surprise]
        B3[→ Uncertainty Quantification]
    end
    
    subgraph Compitum Implementation
        C1[Gap g = U₁ - U₂]
        C2[Softmax p = exp⁡τU / Z]
        C3[Combined Heuristic]
        C4[Flag: g < δg AND H > δh]
    end
    
    A3 -.->|Inspires| C1
    B3 -.->|Quantifies| C2
    C1 --> C3
    C2 --> C3
    C3 --> C4
    
    style C4 fill:#ffd43b,stroke:#fab005,stroke-width:3px
```

**Formal Definition:**
- Utilities: **U** = [U₁ ≥ U₂ ≥ ... ≥ Uₖ]
- Gap: g = U₁ - U₂
- Probabilities: pᵢ = exp(τUᵢ) / Σⱼ exp(τUⱼ)  (τ = temperature, typically 1)
- Entropy: H(**p**) = -Σᵢ pᵢ log pᵢ
- **Flag Condition:** g < δ_g AND (H > δ_h OR unc_winner > 0.1)

### Historical Anchors
- **Cortes & Vapnik (1995)**: SVM margins γ = 2/‖w‖ → larger margins boost generalization
- **Shannon (1948)**: H = -Σ pᵢ log₂ pᵢ bits → quantifying information needs

### Key Results
- In quadratic spaces, boundaries cluster near constraint facets {x | Ax = b}
- High H correlates with shadow variance > 0.1
- Integration with predictor uncertainty amplifies flag reliability

---

## 🎓 Approachable Layer (Educator Hooks)

### The Close Election Analogy

```mermaid
stateDiagram-v2
    [*] --> Vote_Count
    Vote_Count --> Close_Race: Gap < 2%
    Vote_Count --> Clear_Winner: Gap > 10%
    
    Close_Race --> Recount: High Uncertainty
    Close_Race --> Manual_Review: Split Opinions
    
    Clear_Winner --> Certify: Low Uncertainty
    
    Recount --> Further_Analysis
    Manual_Review --> Further_Analysis
    Further_Analysis --> Boundary_Flag
    
    Certify --> Accept_Result
    
    note right of Close_Race
        Small gap between candidates
        High entropy in voter distribution
        = BOUNDARY CONDITION
    end note
    
    note right of Clear_Winner
        Large margin of victory
        Concentrated support
        = CLEAR DECISION
    end note
```

**Classroom Applications:**
1. **Debate Routing**: Use high-H prompts to assign peer evaluations
2. **Teachable Moments**: Flag boundaries as "uncertainty opportunities"
3. **Visual Learning**: Show entropy as "room buzz" — uniform = max chatter, peaked = consensus

### Common Patterns

| Scenario | Gap | Entropy | Flag? | Teaching Moment |
|----------|-----|---------|-------|-----------------|
| Clear leader | 0.35 | 0.6 | ❌ | Consensus building works |
| Tight race | 0.03 | 1.4 | ✅ | Explore alternatives |
| Scattered votes | 0.15 | 1.8 | ✅ | Need focus/constraints |
| Close but certain | 0.04 | 0.7, unc=0.02 | ❌ | "Solid close call" |

---

## 🛠️ Implementation Deep Dive

### Code Structure

```mermaid
sequenceDiagram
    participant Router
    participant Selector
    participant Boundary
    participant Predictor
    participant Explorer
    
    Router->>Selector: Compute utilities U
    Selector->>Boundary: Check boundary(U, unc)
    Boundary->>Boundary: Calculate gap & entropy
    
    alt Gap < δg AND H > δh
        Boundary->>Predictor: Get winner uncertainty
        Predictor-->>Boundary: unc_winner
        
        alt unc_winner > 0.1
            Boundary-->>Selector: 🚩 Boundary = TRUE
            Selector->>Explorer: Trigger exploration
            Explorer-->>Router: Thompson sample / reroute
        else
            Boundary-->>Selector: Boundary = FALSE (low unc)
        end
    else
        Boundary-->>Selector: Boundary = FALSE (clear)
    end
    
    Selector-->>Router: Final selection + metadata
```

### Python Implementation

```python
# From src/compitum/boundary.py (Enhanced)
import numpy as np
from scipy.special import softmax, entr

def boundary_flag(
    utilities: np.ndarray, 
    unc_winner: float, 
    delta_gap: float = 0.05, 
    delta_h: float = 1.0,
    tau: float = 1.0
) -> dict:
    """
    Flag decision boundaries via gap and entropy analysis.
    
    Args:
        utilities: Sorted utility vector (descending)
        unc_winner: Epistemic uncertainty of top candidate
        delta_gap: Gap threshold (default: 0.05)
        delta_h: Entropy threshold in nats (default: 1.0)
        tau: Softmax temperature (default: 1.0)
    
    Returns:
        dict with gap, entropy, flag, and reason
    """
    # Gap computation
    gap = utilities[0] - utilities[1] if len(utilities) > 1 else float('inf')
    
    # Softmax probabilities
    p = softmax(tau * utilities)
    
    # Entropy in nats
    H = np.sum(entr(p))
    
    # Combined flag logic
    is_boundary = (gap < delta_gap) and (H > delta_h or unc_winner > 0.1)
    
    reason = "clear"
    if is_boundary:
        if H > delta_h and unc_winner > 0.1:
            reason = "high_entropy_high_uncertainty"
        elif H > delta_h:
            reason = "high_entropy"
        else:
            reason = "high_uncertainty"
    
    return {
        "gap": float(gap),
        "entropy": float(H),
        "unc_winner": float(unc_winner),
        "flag": bool(is_boundary),
        "reason": reason,
        "metadata": {
            "tau": tau,
            "delta_gap": delta_gap,
            "delta_h": delta_h,
            "n_candidates": len(utilities)
        }
    }

# Example Usage
if __name__ == "__main__":
    # Tie scenario
    U_tie = np.array([0.80, 0.75, 0.60])
    print("Tie:", boundary_flag(U_tie, unc_winner=0.05))
    
    # Clear winner
    U_clear = np.array([0.95, 0.60, 0.50])
    print("Clear:", boundary_flag(U_clear, unc_winner=0.02))
    
    # High uncertainty override
    U_uncertain = np.array([0.85, 0.80, 0.65])
    print("Uncertain:", boundary_flag(U_uncertain, unc_winner=0.15))
```

---

## 📈 Quick-Reference Toolkit

### Metrics Dashboard

| Metric | Formula | Threshold | Interpretation | Compitum Field |  
|--------|---------|-----------|----------------|----------------|  
| **Gap** | g = U₁ - U₂ | < 0.05 | Razor-thin lead—risky pick | `boundary.gap` |  
| **Softmax Entropy** | H = -Σ pᵢ log pᵢ | > 1.0 (k=5) | Dispersed probs—high surprise | `boundary.entropy` |  
| **Uncertainty Mod** | Std from predictors | > 0.1 | Epistemic doubt amplifies flag | `boundary.unc_winner` |  
| **Flag Heuristic** | AND(gap, H or unc) | TRUE → Explore | Combined caution signal | `boundary.flag` |  

### Entropy Reference Scale (k=5 candidates)

```mermaid
graph LR
    A["H = 0.00<br/>Single Winner<br/>p=[1,0,0,0,0]"] 
    B["H = 1.15<br/>Dominant Leader<br/>p=[0.6,0.2,0.1,0.07,0.03]"]
    C["H = 1.41<br/>⚠️ Threshold<br/>p=[0.4,0.25,0.2,0.1,0.05]"]
    D["H = 1.59<br/>🚩 High Scatter<br/>p=[0.25,0.22,0.2,0.18,0.15]"]
    E["H = 1.61<br/>Maximum<br/>p=[0.2,0.2,0.2,0.2,0.2]"]
    
    A -->|Clear| B
    B -->|Leaning Clear| C
    C -->|Ambiguous| D
    D -->|Very Ambiguous| E
    
    style A fill:#51cf66,stroke:#2f9e44
    style B fill:#94d82d,stroke:#5c940d
    style C fill:#ffd43b,stroke:#fab005
    style D fill:#ff8787,stroke:#fa5252
    style E fill:#ff6b6b,stroke:#c92a2a
```

---

## ⚠️ Common Gotchas & Solutions

```mermaid
mindmap
    root((Boundary<br/>Pitfalls))
        Temperature Drift
            Symptom: H jumps with τ changes
            Fix: Lock τ=1 in config
            Analogy: Thermostat whims
        Low Candidate Bias
            Symptom: H always low k less than 3
            Fix: Normalize H/log k
            Analogy: Small jury
        Ignored Uncertainty
            Symptom: Flags on clear low-unc gaps
            Fix: Threshold unc greater than 0.05
            Analogy: Gut over data
        Over-Flagging
            Symptom: Every route boundaries
            Fix: Raise δg=0.1, monitor shadows
            Analogy: Chicken Little skies
```

### Detailed Troubleshooting

| Issue | Symptom | Root Cause | Fix | Validation |
|-------|---------|------------|-----|------------|
| **Temp Drift** | H varies across runs | Inconsistent τ | Set `tau=1.0` globally | Compare H on same U |
| **Low k Bias** | Rarely flags k<3 | Insufficient candidates | Min k=3 or normalize | Check H/log(k) |
| **Unc Ignored** | Flags clear winners | Missing unc check | Add `unc > 0.05` gate | Audit traces |
| **Over-Flag** | >50% routes flagged | Tight thresholds | Raise δg=0.1, δh=1.2 | Monitor flag rate |

---

## 🚀 Next Steps: Your Loop

```mermaid
journey
    title Your Boundary Exploration Path
    section Test
        Route ambiguous prompt: 5: You
        Inspect trace for H>1: 4: You
        Compare with clear case: 3: You
    section Tune
        Fork boundary.py: 5: You
        Vary δh thresholds: 4: You
        Re-evaluate on corpus: 3: You
    section Extend
        Add temporal KDE on U: 5: You
        Track boundary drift: 4: You
        Submit PR: 5: You, Team
    section Deploy
        Update docs: 4: You
        Train team: 5: You, Team
        Monitor production: 5: Team
```

### Action Items

1. **Test a Boundary**
   - Route: "Best quadratic approximation for [ambiguous spec]?"
   - Check: `grep "boundary.*true" trace.json`
   - Validate: H > 1.0 and gap < 0.05?

2. **Tune Thresholds**
   - Clone: `git clone https://github.com/PaulTiffany/compitum`
   - Modify: `src/compitum/boundary.py` δ_h values
   - Benchmark: Run test suite, compare flag rates

3. **Extend Capabilities**
   - Add KDE: Temporal entropy tracking over U-history
   - Visualize: Plot gap vs H scatter for trace analysis
   - Contribute: PR to `diagnostics/` with new metrics

---

## 🔗 Related Resources

```mermaid
graph TD
    A[Boundary Gap & Entropy] --> B[Design Notes]
    A --> C[Output Format]
    A --> D[Glossary]
    A --> E[Historical Papers]
    
    B --> B1[Selection Tie-Breaking]
    C --> C1[Boundary Schema]
    D --> D1[Shadow Price Definition]
    
    E --> E1[Cortes & Vapnik 1995<br/>SVM Theory]
    E --> E2[Shannon 1948<br/>Information Theory]
    
    A --> F[GitHub Repo]
    F --> F1[github.com/PaulTiffany/compitum]
    
    style A fill:#4c6ef5,stroke:#364fc7,color:#fff
    style F1 fill:#37b24d,stroke:#2b8a3e,color:#fff
```

### Further Reading
- [[Design-Notes]]: Selection tie handling strategies
- [[Output-Format]]: Boundary certificate schema
- [[Glossary]]: Shadow price, epistemic uncertainty definitions
- [Compitum GitHub](https://github.com/PaulTiffany/compitum): Source code and examples
- Cortes & Vapnik (1995): "Support-Vector Networks"
- Shannon (1948): "A Mathematical Theory of Communication"

---

*Last Updated: 2025-11-03 | Compitum v0.x | [Contribute](https://github.com/PaulTiffany/compitum/issues)*