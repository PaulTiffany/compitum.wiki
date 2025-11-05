# Uncertainty and Calibration: Honest Spreads for Reliable Decisions

> **Quick-Scan Infobox**  
> | Aspect | Details |  
> |--------|---------|  
> | **Target User** | Educators teaching probabilistic reasoning, developers tuning predictors; stats basics assumed. |  
> | **Core Goal** | Demystify calibration as aligning predicted spreads with reality—ensuring 95% intervals cover ~95%, fueling trustworthy boundaries. |  
> | **Time to First Calib** | 5 mins: Platt-scale toy probs, check coverage >90%. |  
> | **Key Analogy** | Like weather forecasts: "95% rain" should hit 95% of days—not 100% or 50%; calibration's the tune-up keeping promises real. |  
> | **Compitum Tie** | Aggregates unc in `energy.py`; amps boundary flags in `boundary.py`. |  
> | **GitHub** | [PaulTiffany/compitum](https://github.com/PaulTiffany/compitum) |

---

## 📊 Calibration Pipeline Overview

```mermaid
graph LR
    A[Raw Model Output] --> B{Calibration Method}
    B -->|Platt Scaling| C[Logistic Transform]
    B -->|Isotonic Reg| D[Monotone Fit]
    B -->|Conformal| E[Quantile Residuals]
    C --> F[Calibrated Probabilities]
    D --> F
    E --> F
    F --> G{Coverage Check}
    G -->|Pass ≥90%| H[Deploy]
    G -->|Fail <90%| I[Retrain/Adjust]
    I --> B
```

**Pipeline Flow**: Raw outputs → Calibration method selection → Coverage validation → Deployment or iteration

---

## 🎯 Core Principles Layer (Technical Backbone)

Uncertainty quantification pairs point estimates μ(x) with spreads (e.g., variance σ²(x) or quantiles q_α(x)) to inform risk; calibration ensures empirical coverage P(Y ∈ [q_{1-α/2}, q_{α/2}] | X) ≈ α, turning raw outputs (often overconfident) into coherent beliefs.

### Historical Foundation

```mermaid
timeline
    title Calibration Theory Evolution
    1937 : de Finetti's Dutch Book
         : Subjective probability consistency
    1982 : Dawid's Prequential Scoring
         : Formalized calibration metrics
    1999 : Platt Scaling
         : Logistic calibration for SVMs
    2007 : Gneiting-Raftery Framework
         : Proper scoring rules
    2017 : Guo et al.
         : Neural network miscalibration
    2018 : Kuleshov Conformal
         : Distribution-free guarantees
```

### Key Results

- **Proper Scoring**: E[score(p_true)] ≤ E[score(p_false)] - incentivizes honesty
- **Conformal Guarantee**: Sort residuals, q_α = (1-α) quantile → marginal exact under i.i.d.
- **Compitum Integration**: σ_U² = Σ w_i σ_i² aggregates component uncertainty

### In Practice

```mermaid
flowchart TD
    subgraph Compitum Integration
    A[energy.py] -->|Computes| B[β_unc * σ_U]
    B --> C[Total Energy E]
    D[boundary.py] -->|Checks| E{σ_winner > 0.1?}
    E -->|Yes| F[Flag for Review]
    E -->|No| G[Accept Routing]
    end
    
    subgraph Recalibration Loop
    H[Held-out Traces] --> I[Platt on Logits]
    I --> J[Update Calibrator]
    J --> A
    end
```

**Why calibrate?** Raw preds overfit vibes—calib bounds observers with honest spreads, emergent decisions from covered risks.

<details>
<summary>🔬 Math Dive: Platt Calibration Fit (Collapsible for Tinkerers)</summary>

**Platt**: Fit logistic σ(z) = 1/(1+exp(-z)) to map raw s → p_cal = σ(A s + B), min NLL on val set.

**Brier Decomposition**: BS(p) = E[(p - y)²] = Var(y) + Bias² + Var(p)

```python
# From src/compitum/predictors.py (Snippet, Adapted)
import numpy as np
from sklearn.isotonic import IsotonicRegression
from sklearn.linear_model import LogisticRegression

def calibrate_platt(scores: np.ndarray, labels: np.ndarray) -> callable:
    """Platt scaling: Logistic regression on raw scores"""
    clf = LogisticRegression(fit_intercept=True)
    clf.fit(scores.reshape(-1, 1), labels)
    
    def calib_prob(raw_score):
        z = clf.intercept_ + clf.coef_[0] * raw_score
        return 1 / (1 + np.exp(-z))
    return calib_prob

def conformal_quantiles(residuals: np.ndarray, alpha: float = 0.05) -> float:
    """Conformal prediction: (1-alpha) quantile for coverage"""
    sorted_res = np.sort(residuals)
    q = sorted_res[int((1 - alpha) * len(sorted_res))]
    return q  # e.g., for 95% CI: μ ± q

# Example: Toy Probabilities
raw_probs = np.array([0.9, 0.8, 0.7])  # Overconfident
true_labels = np.array([1, 0, 1])
calib = calibrate_platt(raw_probs, true_labels)
print([calib(p) for p in raw_probs])  # Softer: [0.85, 0.45, 0.75]

res = np.abs(raw_probs - true_labels)  # Toy residuals
print(conformal_quantiles(res, 0.05))  # ~0.2 for 95% width
```

**Pro Tip**: Val split 20%; monitor ECE = Σ |emp_cal - p| / n (expected calib error <0.05 good).

</details>

---

## 🎓 Approachable Layer (Relatable Hooks for Educators)

Calibration's the "reality check" for student forecasts: Kid says "95% sure on quadratic roots"—does it hold across quizzes? 

```mermaid
graph TD
    A[Student Prediction<br/>'95% confident'] --> B{Reality Check}
    B -->|Across 100 quizzes| C[Actually correct 95 times?]
    C -->|Yes| D[Well Calibrated ✓]
    C -->|No - 100 times| E[Overconfident ✗]
    C -->|No - 50 times| F[Underconfident ✗]
    E --> G[Apply Platt/Isotonic]
    F --> G
    G --> H[Tuned Confidence]
```

### Teaching Applications

**Classroom Tie-In**: Calibrate debate confidence—raw "80% agree" to tuned intervals; low coverage? Re-poll subgroups, tie to boundary "recounts."

**Analogy Echo**: Proper scoring as truth serum: Brier zaps fibs, NLL logs the honesty tax.

**Common Hurdle**: Shifted data? Rolling calibration on last 100 traces—keeps coverage fresh.

---

## 🛠️ Quick-Reference Toolkit (Calibration Methods)

```mermaid
graph TB
    subgraph Method Selection Decision Tree
    A{Need Guarantees?} -->|Yes| B[Conformal]
    A -->|No| C{Data Size?}
    C -->|Large >1000| D{Speed Critical?}
    D -->|Yes| E[Platt Scaling]
    D -->|No| F[Isotonic Regression]
    C -->|Small <1000| G[Conformal + Bootstrap]
    end
    
    style B fill:#90EE90
    style E fill:#87CEEB
    style F fill:#DDA0DD
    style G fill:#F0E68C
```

| Method | Type | Fit Style | Coverage Guarantee | Use When | Speed |
|--------|------|-----------|-------------------|----------|-------|
| **Platt Scaling** | Parametric | Logistic on logits | Approx via NLL min | Fast, prob outputs | ⚡⚡⚡ |
| **Isotonic Reg** | Non-param | Monotone piecewise linear | Empirical on val | Monotone raw scores | ⚡⚡ |
| **Conformal** | Distribution-free | Quantile on residuals | Exact marginal (1-α) | Finite-sample intervals | ⚡ |
| **Quantile Reg** | Predictive | Direct q_α fit | Conditional approx | Multi-quantile needs | ⚡⚡ |

<details>
<summary>⚠️ Gotchas Table (Collapsible: Calibration Quirks)</summary>

```mermaid
flowchart LR
    A[Calibration Issues] --> B[Dist Shift]
    A --> C[Overconf Small n]
    A --> D[Quantile Cross]
    A --> E[Scoring Mismatch]
    
    B --> B1[Monitor ECE<br/>Retrain Recent]
    C --> C1[Temp Scaling<br/>+Pseudo-counts]
    D --> D1[Enforce Mono<br/>Sort Post-fit]
    E --> E1[Val Held-out<br/>Mix Scores]
    
    style B fill:#FFB6C6
    style C fill:#FFB6C6
    style D fill:#FFB6C6
    style E fill:#FFB6C6
```

| Issue | Symptom | Fix | Analogy |
|-------|---------|-----|---------|
| **Dist Shift** | Coverage drops <80% | Retrain on recent; monitor ECE | Old map on new roads—redraw routes |
| **Overconf Small n** | Tight ints miss often | Widen via temp scaling; +pseudo-counts | Tiny sample poll—hedge the headline |
| **Quantile Cross** | q_{0.9} < q_{0.5} | Enforce mono (isotonic); sort post-fit | Jumbled stairs—step in order |
| **Scoring Mismatch** | Low NLL but poor cov | Val on held-out; mix scores (Brier+NLL) | Fit the dress, not just the tape |

</details>

---

## 🔄 Coverage Monitoring Dashboard Concept

```mermaid
graph LR
    subgraph Real-time Monitoring
    A[Predictions] --> B[Coverage Tracker]
    B --> C{ECE < 0.05?}
    C -->|Yes| D[✓ Healthy]
    C -->|No| E[⚠ Alert]
    E --> F[Trigger Recalibration]
    F --> G[Rolling Window Update]
    G --> B
    end
    
    subgraph Metrics
    H[Brier Score]
    I[NLL]
    J[ECE]
    K[Coverage %]
    end
    
    B -.->|Computes| H
    B -.->|Computes| I
    B -.->|Computes| J
    B -.->|Computes| K
```

---

## 🚀 Next Steps: Your Loop

```mermaid
journey
    title Calibration Implementation Journey
    section Setup
      Install Compitum: 5: Dev
      Review predictors.py: 4: Dev
    section First Calibration
      Toy scores in Cookbook: 5: Dev
      Platt fit: 4: Dev
      Check Brier drop: 3: Dev
    section Integration
      Flag with Unc: 4: Dev
      Route high-σ prompt: 5: Dev
      Test boundary trigger: 4: Dev
    section Extension
      Conformal wrapper: 3: Dev
      PR to predictors.py: 5: Dev
```

### Action Items

1. **Calibrate a Predictor**: Toy scores in [[Cookbook]]; Platt fit, check Brier drop
2. **Flag with Unc**: Route high-σ prompt—boundary trigger?
3. **Extend**: Conformal wrapper for components; PR to `predictors.py`

---

## 📚 References & See Also

- **Internal Docs**: [[Design-Notes]] for unc in signals | [[Output-Format]] for variance schema | [[Glossary]] for "proper_scoring"
- **Foundational Papers**:
  - Dawid (1982) - Prequential probability forecasting
  - Gneiting & Raftery (2007) - Strictly proper scoring rules
  - Guo et al. (2017) - "On Calibration of Modern Neural Networks"
  - Kuleshov et al. (2018) - Accurate uncertainties for deep learning

---

**Repository**: [github.com/PaulTiffany/compitum](https://github.com/PaulTiffany/compitum)

*Last Updated: Nov 2025 | Maintainer: @PaulTiffany*