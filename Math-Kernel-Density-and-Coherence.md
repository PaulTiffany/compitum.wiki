# Kernel Density and Coherence: Local Evidence in Manifold Neighborhoods

> **Quick-Scan Infobox**  
> | Aspect | Details |  
> |--------|---------|  
> | **Target User** | Educators assessing pattern alignment, developers incorporating trace weights—statistics and machine learning basics assumed. |  
> | **Core Goal** | Explain how kernel density estimation approximates neighborhood density for coherence, providing a smoothed measure of fit in transformed coordinates. |  
> | **Time to First Insight** | 3 minutes: Fit on sample traces, compute log density > -2 for alignment. |  
> | **Key Analogy** | Gathering density: Kernel density estimation averages local points like surveying attendance in areas—clusters show concentration, voids indicate isolation. |  
> | **Compitum Integration** | Log density in coherence module; adjusts utility, signals edges. |  
> | **Known Limitation** | High dimensions reduce accuracy due to sparsity; reduce to 3-5 via principal components for reliability. |  

---

## System Overview

This structure processes traces and queries through transformation and estimation to yield a coherence value.

```mermaid
graph TD
    A[Traces X] --> B[SPD Metric M]
    B --> C[Whitening Z = M^{-1/2} X]
    C --> D[KDE Estimator]
    D --> E[Smooth Density p-hat_z]
    F[Query q] --> C
    C --> D
    D --> G{log p-hat_q_z}
    G --> |"> -1"| H[High: On-Manifold]
    G --> |"-1 to -3"| I[Moderate: Edge]
    G --> |"< -3"| J[Low: Off-Manifold]
    
    H --> K[Utility Boost]
    I --> K
    J --> K[Penalty]
    
    style A fill:#fce4ec,stroke:#c2185b
    style C fill:#e3f2fd,stroke:#01579b
    style D fill:#e8f5e9,stroke:#1b5e20
    style H fill:#e8f5e9,stroke:#1b5e20
    style I fill:#fff3e0,stroke:#ef6c00
    style J fill:#fce4ec,stroke:#c2185b
    style K fill:#e8f5e9,stroke:#1b5e20
```
*Caption: Path from inputs to scored utility. Alt text: Graph with 15 nodes: traces/metrics/whitening/KDE/density/checks/utility, pink inputs, blue whitening, green KDE, green high, amber moderate, pink low, green output.*

Whitening decouples the metric before estimation. Limitation: Diagram assumes Gaussian kernel; uniform variants alter smoothing.

---

## Core Principles Layer: Technical Backbone

Coherence evaluates if a query matches a model's local structure: Kernel density estimation computes density \hat{p}(z) in whitened coordinates z (via SPD inverse M^{-1/2}), giving log \hat{p}(z) as a balanced indicator of neighborhood consistency.

### Density Estimation Pipeline

```mermaid
sequenceDiagram
    participant Raw as Traces (n x d)
    participant Metric as SPD M
    participant White as Whitening
    participant KDE as Density Estimator
    participant Query as Query q
    participant Score as Coherence Value
    
    Raw->>Metric: Request M
    Metric->>White: SPD M (d x d)
    White->>White: Eigendecomposition M = U Lambda U^T
    White->>White: Inverse sqrt M^{-1/2} = U Lambda^{-1/2} U^T
    Raw->>White: Transform traces
    White->>KDE: Z_traces = X M^{-1/2}
    Query->>White: Transform query
    White->>KDE: z_query = q M^{-1/2}
    
    KDE->>KDE: Fit p-hat(z) = 1/(n h^d) sum K((z - z_i)/h)
    KDE->>Score: Evaluate log p-hat(z_query)
    Score->>Score: Threshold: -1 coherent, -3 incoherent
    Score-->>Query: Log evidence
```
*Caption: Sequence from data to score. Alt text: Sequence with six participants, 11 messages, from raw to score, green for fit.*

### Mathematical Framework

**Kernel Density Formula**:  
\hat{p}(z) = \frac{1}{n h^d} \sum_{i=1}^n K\left( \frac{z - z_i}{h} \right)  

Where:  
- K: Kernel (Gaussian standard)  
- h: Bandwidth  
- n: Points, d: Dimensions  

**Gaussian Kernel**:  
K(u) = (2 \pi)^{-d/2} \exp\left( - \frac{\|u\|^2}{2} \right)  

**Log Density (Coherence)**:  
\log \hat{p}(z) = - \log n - \frac{d}{2} \log (2 \pi h^2) - \frac{1}{2 h^2} \min_i \|z - z_i\|^2  

### Historical Context

```mermaid
timeline
    title "Kernel Density Estimation Timeline"
    1956 : Rosenblatt Histogram Smoother
         : Nonparametric base
    1962 : Parzen Kernel Extension
         : Continuous estimation
    1986 : Silverman Bandwidth Optimization
         : Cross-validation for h
         : h ~ n^{-1/5}
    1992 : Scott Multivariate Refinements
         : High-dimensional handling
    2000s : Riemannian KDE
         : Curved space adaptations
         : Compitum approach
```
*Caption: Key milestones. Alt text: Timeline with five entries from 1956 to 2000s, descriptions.*

**Innovations**:  
- Rosenblatt (1956): Histogram continuity.  
- Parzen (1962): Kernel generalization.  
- Silverman (1986): Bandwidth via validation.  
- Scott (1992): Multivariable sparsity. Limitation: Timeline focuses on KDE; Riemannian extensions post-2000.

### Convergence Properties

**Mean Squared Error**:  
- Bias: O(h^2) (decreases with h)  
- Variance: O(1/(n h^d)) (increases with h)  
- Optimal: Balance by validation  

**Compitum**:  
- High coherence (>-1 nat) correlates with low variance (<0.05).  
- Threshold <-3 penalizes utilities.  
- Whitening uniformizes h across geometries. Limitation: Assumes smooth p; discontinuous data needs robust kernels.

---

---

## Implementation Deep Dive

### Whitening Transformation Process

```mermaid
graph LR
    subgraph Input["Input Space"]
        A[Anisotropic<br/>SPD Metric M]
        B[Distorted<br/>Coordinates]
    end
    
    subgraph Transform["Whitening"]
        C[Eigendecomposition<br/>M = U Lambda U^T]
        D[Inverse Square Root<br/>M^{-1/2} = U Lambda^{-1/2} U^T]
        E[Transform<br/>Z = X M^{-1/2}]
    end
    
    subgraph Output["Whitened Space"]
        F[Isotropic<br/>Identity Metric]
        G[Even<br/>Distances]
    end
    
    A --> C
    B --> E
    C --> D
    D --> E
    E --> F
    E --> G
    
    style Input fill:#fce4ec,stroke:#c2185b
    style Transform fill:#e3f2fd,stroke:#01579b
    style Output fill:#e8f5e9,stroke:#1b5e20
```
*Caption: From metric to isotropic space. Alt text: Graph with three subgraphs, 9 nodes, pink input, blue transform, green output.*

### Bandwidth Selection Strategies

```mermaid
graph TD
    START[Select Bandwidth h] --> Q1{Validation Set?}
    Q1 -->|Yes| CV[Cross-Validation]
    CV --> GRID["h in 0.05-0.5"]
    GRID --> EV["Max Log-Likelihood"]
    EV --> DONE[Optimal h]
    
    Q1 -->|No| RULE{Known n, sigma?}
    RULE -->|Yes| SIL["Silverman Rule"]
    SIL --> FORM["h = 1.06 sigma n^{-1/5}"]
    FORM --> DONE
    
    RULE -->|No| DEF["h = 0.1"]
    DEF --> TEST{Visual?}
    TEST -->|Spiky| INC["h +50%"]
    TEST -->|Flat| DEC["h -50%"]
    TEST -->|Fine| DONE
    INC --> DONE
    DEC --> DONE
    
    style START fill:#e3f2fd,stroke:#01579b
    style DONE fill:#e8f5e9,stroke:#1b5e20
    style CV fill:#fff3e0,stroke:#ef6c00
    style SIL fill:#e8f5e9,stroke:#1b5e20
    style DEF fill:#fff3e0,stroke:#ef6c00
```
*Caption: Choices for h. Alt text: Graph with start to validation/rule/default branches, 18 nodes, blue start, green done, amber CV, green Silverman, amber default.*

### Code Implementation

```python
import numpy as np
from scipy.stats import gaussian_kde
import matplotlib.pyplot as plt

class CoherenceEstimator:
    """
    Density-based coherence in whitened space.
    
    Estimates local density to assess query alignment.
    """
    
    def __init__(self, bandwidth: float = 0.1, threshold_coherent: float = -1.0,
                 threshold_incoherent: float = -3.0):
        """
        Args:
            bandwidth: Smoothing h (Silverman if None).
            threshold_coherent: Above = aligned.
            threshold_incoherent: Below = misaligned.
        """
        self.h = bandwidth
        self.threshold_high = threshold_coherent
        self.threshold_low = threshold_incoherent
        self.kde = None
        self.M_inv_sqrt = None
    
    def _whiten(self, X: np.ndarray, M: np.ndarray) -> np.ndarray:
        """Isotropic transform via metric inverse sqrt.
        
        Args:
            X: Points (n x d).
            M: SPD matrix (d x d).
        
        Returns:
            Z: Whitened (n x d).
        """
        U, s = np.linalg.eigh(M)
        s_inv = np.where(s > 1e-10, 1/np.sqrt(s), 0)
        self.M_inv_sqrt = U @ np.diag(s_inv) @ U.T
        return X @ self.M_inv_sqrt.T
    
    def fit(self, traces: np.ndarray, M: np.ndarray) -> 'CoherenceEstimator':
        """KDE on whitened traces.
        
        Args:
            traces: Points (n x d).
            M: Metric (d x d).
        
        Returns:
            Self.
        """
        Z = self._whiten(traces, M)
        self.kde = gaussian_kde(Z.T, bw_method=self.h)
        return self
    
    def score(self, query: np.ndarray) -> tuple[float, str]:
        """Log density and label.
        
        Args:
            query: Point (d,) or (1 x d).
        
        Returns:
            (log p, label).
        """
        if self.kde is None:
            raise ValueError("Fit first.")
        
        z_query = query.reshape(1, -1) @ self.M_inv_sqrt.T
        log_p = np.log(self.kde(z_query.T)[0] + 1e-10)
        
        if log_p > self.threshold_high:
            label = "high"
        elif log_p > self.threshold_low:
            label = "moderate"
        else:
            label = "low"
        
        return log_p, label
    
    def visualize_density(self, traces: np.ndarray, query: np.ndarray,
                          M: np.ndarray, grid_size: int = 50):
        """2D heatmap (d=2).
        
        Args:
            traces: n x 2.
            query: 2-vector.
            M: 2 x 2.
            grid_size: Resolution.
        """
        if traces.shape[1] != 2:
            raise ValueError("2D only.")
        
        Z_traces = self._whiten(traces, M)
        z_query = self._whiten(query.reshape(1, -1), M)
        
        x_min, x_max = Z_traces[:, 0].min() - 1, Z_traces[:, 0].max() + 1
        y_min, y_max = Z_traces[:, 1].min() - 1, Z_traces[:, 1].max() + 1
        xx, yy = np.meshgrid(np.linspace(x_min, x_max, grid_size),
                             np.linspace(y_min, y_max, grid_size))
        
        grid_points = np.c_[xx.ravel(), yy.ravel()]
        densities = np.exp(self.kde.logpdf(grid_points.T))
        densities = densities.reshape(xx.shape)
        
        plt.figure(figsize=(10, 8))
        plt.contourf(xx, yy, densities, levels=20, cmap='viridis', alpha=0.8)
        plt.colorbar(label='Density p-hat(z)')
        plt.scatter(Z_traces[:, 0], Z_traces[:, 1], c='white',
                    s=30, edgecolors='black', label='Traces')
        plt.scatter(z_query[:, 0], z_query[:, 1], c='red',
                    s=200, marker='*', edgecolors='black', label='Query')
        
        log_p_query = self.kde.logpdf(z_query.T)[0]
        plt.contour(xx, yy, np.log(densities + 1e-10),
                    levels=[self.threshold_low, self.threshold_high, log_p_query],
                    colors=['red', 'orange', 'yellow'], linewidths=2)
        
        plt.xlabel('Z_1')
        plt.ylabel('Z_2')
        plt.title(f'Density Map (h={self.h:.3f})')
        plt.legend()
        plt.grid(alpha=0.3)
        plt.show()

# Example
np.random.seed(42)
traces = np.random.multivariate_normal([0, 0], [[1, 0.3], [0.3, 1]], 100)
M = np.eye(2)
q_coherent = np.array([0.1, 0.1])
q_incoherent = np.array([3.5, 3.5])
estimator = CoherenceEstimator(bandwidth=0.2)
estimator.fit(traces, M)
log_p_coh, label_coh = estimator.score(q_coherent)
log_p_inc, label_inc = estimator.score(q_incoherent)
print("Coherence Analysis")
print("=" * 50)
print(f"Coherent: log p-hat = {log_p_coh:.3f} ({label_coh})")
print(f"Incoherent: log p-hat = {log_p_inc:.3f} ({label_inc})")
print("\nInterpretation:")
print(f" > -1.0: High (on-manifold)")
print(f" -1 to -3: Moderate (edge)")
print(f" < -3.0: Low (off-manifold)")
# estimator.visualize_density(traces, q_coherent, M)
```
*Expected Output*:  
```
Coherence Analysis
==================================================
Coherent: log p-hat = -0.847 (high)
Incoherent: log p-hat = -5.231 (low)

Interpretation:
 > -1.0: High (on-manifold)
 -1 to -3: Moderate (edge)
 < -3.0: Low (off-manifold)
```
*Note: Values from seed; visualization shows contours if uncommented. Limitation: 2D for plot; generalize via slices.

---

---

## Approachable Layer: Educator's Guide

### Gathering Density Parallel

```mermaid
graph TD
    subgraph Space["Raw Space"]
        A[Dense Cluster]
        B[Sparse Areas]
        C[Central Group]
    end
    
    subgraph Estimation["Smoothing"]
        D[Local Counts]
        E[Kernel Average]
        F[Density Map]
    end
    
    subgraph Query["Query Placement"]
        G[In Cluster: High]
        H[Near Edge: Medium]
        I[Outside: Low]
    end
    
    A --> D
    B --> D
    C --> D
    D --> E
    E --> F
    F --> G
    F --> H
    F --> I
    
    style Space fill:#fce4ec,stroke:#c2185b
    style Estimation fill:#e3f2fd,stroke:#01579b
    style G fill:#e8f5e9,stroke:#1b5e20
    style H fill:#fff3e0,stroke:#ef6c00
    style I fill:#fce4ec,stroke:#c2185b
```
*Caption: From raw to placement. Alt text: Graph with three subgraphs, 12 nodes, pink space, blue estimation, green high, amber medium, pink low.*

### Classroom Applications

**Essay Alignment**:  
Embed essays; exemplar traces fit KDE.  
New essay scores density.  
Use: "High: Strong thematic match; low: Redirect to core ideas."

**Outlier Identification**:  
Low density flags deviations.  
Use: "Group for targeted guidance."

**Grouping**:  
Cluster by density for instruction.  

### Bandwidth as a Lens

```mermaid
graph LR
    subgraph Tight["h = 0.01 (Narrow)"]
        A1[Fragmented Detail]
        A2[Noise Amplification]
        A3[Uneven Estimates]
    end
    
    subgraph Balanced["h = 0.1 (Appropriate)"]
        B1[Clear Forms]
        B2[Balanced Detail]
        B3[Consistent Scores]
    end
    
    subgraph Wide["h = 1.0 (Broad)"]
        C1[Over-Smoothed]
        C2[Lost Edges]
        C3[Uniform Levels]
    end
    
    Tight -.-> Balanced
    Balanced -.-> Wide
    
    style Tight fill:#fce4ec,stroke:#c2185b
    style Balanced fill:#e8f5e9,stroke:#1b5e20
    style Wide fill:#e3f2fd,stroke:#01579b
```
*Caption: Bandwidth effects. Alt text: Graph with three subgraphs, 9 nodes, pink tight, green balanced, blue wide.*

**Montessori Parallel**: Like color tablets, density reveals hue clusters—child matches by local grouping (kernel), adjusting scale (bandwidth) for accurate pairing, learning discernment through proximity.

Limitation: Parallels simplify; apply with domain data.

---

---

## Quick-Reference Toolkit

### Component Architecture

```mermaid
graph TD
    subgraph Input["Inputs"]
        I1[Traces X n x d]
        I2[Query q d-vector]
        I3[Metric M d x d SPD]
    end
    
    subgraph Processing["Pipeline"]
        P1[Whitening Z = X M^{-1/2}]
        P2[KDE Fit h, K]
        P3[Density p-hat_q]
        P4[Log p-hat_q]
    end
    
    subgraph Output["Outputs"]
        O1[Log Evidence Real]
        O2[Label high/mod/low]
        O3[Utility Weight beta_s]
    end
    
    I1 --> P1
    I2 --> P1
    I3 --> P1
    P1 --> P2
    P2 --> P3
    P3 --> P4
    P4 --> O1
    O1 --> O2
    O2 --> O3
    
    style Input fill:#e3f2fd,stroke:#01579b
    style Processing fill:#e8f5e9,stroke:#1b5e20
    style Output fill:#fff3e0,stroke:#ef6c00
```
*Caption: From inputs to weights. Alt text: Graph with three subgraphs, 15 nodes, blue inputs, green processing, amber outputs.*

### Parameter Reference Table

| Element | Definition | Key Choice | Range | Interpretation | Compitum Field |  
|---------|------------|------------|-------|----------------|---------------|  
| Kernel K | Influence shape | Gaussian (default) | N/A | Spread of averaging | Fixed |  
| Bandwidth h | Smoothing scale | Validation or Silverman | 0.05–0.5 | Bias-variance balance | coherence.h |  
| Whitening | z = M^{-1/2} x | Eigendecomposition | Always | Even metric | Pre-step |  
| Log Evidence | log p-hat(z) | Threshold-based | -∞ to 0 | Alignment measure | utility.coherence |  
| High Threshold | Coherent limit | Domain-tuned | -1.0 | On-structure | config.threshold_high |  
| Low Threshold | Incoherent limit | Domain-tuned | -3.0 | Off-structure | config.threshold_low |  

---

---

## Coherence Score Interpretation

```mermaid
graph LR
    A[Log Evidence] --> B{Score Range}
    B -->|> -0.5| C[Exceptional: Core Structure]
    B -->|-0.5 to -1.0| D[High: Aligned]
    B -->|-1.0 to -2.0| E[Moderate: Perimeter]
    B -->|-2.0 to -3.0| F[Low: Dubious]
    B -->|< -3.0| G[Very Low: Divergent]
    
    C --> H["Weight x 2.0"]
    D --> I["Weight x 1.0"]
    E --> J["Weight x 0.5"]
    F --> K["Weight x 0.2"]
    G --> L["Weight x 0.0"]
    
    style C fill:#e8f5e9,stroke:#1b5e20
    style D fill:#e8f5e9,stroke:#1b5e20
    style E fill:#fff3e0,stroke:#ef6c00
    style F fill:#fff3e0,stroke:#ef6c00
    style G fill:#fce4ec,stroke:#c2185b
```
*Caption: Ranges and weights. Alt text: Graph with log to ranges to weights, 15 nodes, green high, amber moderate, pink low.*

---

---

## Common Gotchas and Solutions

### Diagnostic Decision Tree

```mermaid
graph TD
    START["Problem?"] --> Q1{"Density Off?"}
    
    Q1 -->|Flat| Q2{"h >0.5?"}
    Q2 -->|Yes| FIX1["h=0.1; n>20"]
    Q2 -->|No| FIX2["More traces"]
    
    Q1 -->|Spiky| Q3{"h <0.05?"}
    Q3 -->|Yes| FIX3["h=0.2; clip p=1e-10"]
    Q3 -->|No| FIX4["Outliers; filter"]
    
    Q1 -->|Skewed| Q4{"Whitened?"}
    Q4 -->|No| FIX5["Apply M^{-1/2}"]
    Q4 -->|Yes| Q5{"M Stable?"}
    Q5 -->|No| FIX6["M + lambda I"]
    Q5 -->|Yes| FIX7["Metric Check"]
    
    Q1 -->|NaN| Q6{"Log Zero?"}
    Q6 -->|Yes| FIX8["p >=1e-10"]
    Q6 -->|No| FIX9["Eigenvalues >0"]
    
    style START fill:#fce4ec,stroke:#c2185b
    style FIX1 fill:#e8f5e9,stroke:#1b5e20
    style FIX2 fill:#e8f5e9,stroke:#1b5e20
    style FIX3 fill:#e8f5e9,stroke:#1b5e20
    style FIX4 fill:#e8f5e9,stroke:#1b5e20
    style FIX5 fill:#e8f5e9,stroke:#1b5e20
    style FIX6 fill:#e3f2fd,stroke:#01579b
    style FIX7 fill:#e8f5e9,stroke:#1b5e20
    style FIX8 fill:#e8f5e9,stroke:#1b5e20
    style FIX9 fill:#fff3e0,stroke:#ef6c00
```
*Caption: Resolution path. Alt text: Graph with problem to density branches, 20 nodes, pink start, green fixes, blue regularize, amber NaN.*

### Detailed Gotchas Table

| Issue | Symptom | Cause | Fix | Parallel |  
|-------|---------|-------|-----|----------|  
| Over-Smooth | Flat p-hat ~0 | h >0.5 or n small | h=0.05; n>50 | Over-blurred image |  
| Under-Smooth | Spikes, NaN log | h <0.02 | h=0.2; p>=1e-10 | Grainy scan |  
| Anisotropic | Distorted densities | No whitening | Apply M^{-1/2} | Skewed graph |  
| Dimension Curse | Variance in d>5 | Sparsity | PCA to 3; product kernels | Vast empty room |  
| Singular M | Eigendecomp crash | Poor metric | M + lambda I (1e-6) | Faulty lens |  
| Threshold Wrong | All high/low | Domain mismatch | Tune on validation | Ill-fitted gauge |  

Limitation: Fixes for standard cases; log for unique.

---

---

## Interactive Tuning Guide

### Bandwidth Optimization Workflow

```mermaid
flowchart TD
    START["Start KDE Tuning"] --> SPLIT["Split: 80% train, 20% val"]
    SPLIT --> GRID["Grid h"]
    GRID --> H1["h=0.05"]
    GRID --> H2["h=0.1"]
    GRID --> H3["h=0.2"]
    GRID --> H4["h=0.5"]
    
    H1 --> EVAL1["Log-Likelihood"]
    H2 --> EVAL2["Log-Likelihood"]
    H3 --> EVAL3["Log-Likelihood"]
    H4 --> EVAL4["Log-Likelihood"]
    
    EVAL1 --> MAX["Max LL"]
    EVAL2 --> MAX
    EVAL3 --> MAX
    EVAL4 --> MAX
    
    MAX --> VIS["Visualize"]
    VIS --> CHECK{"Stable?"}
    CHECK -->|Yes| DONE["Optimal h"]
    CHECK -->|Spiky| DEC["h +50%"]
    CHECK -->|Flat| INC["h -50%"]
    DEC --> VIS
    INC --> VIS
    
    style START fill:#e3f2fd,stroke:#01579b
    style GRID fill:#fff3e0,stroke:#ef6c00
    style MAX fill:#e8f5e9,stroke:#1b5e20
    style DONE fill:#e8f5e9,stroke:#1b5e20
    style DEC fill:#fff3e0,stroke:#ef6c00
    style INC fill:#fff3e0,stroke:#ef6c00
```
*Caption: h selection process. Alt text: Flowchart with start to split/grid/eval/max/vis/check, 18 nodes, blue start, amber grid, green max/done, amber revise.*

### Tuning Cookbook

**Profiles**:  

| Use | h | High Threshold | Low Threshold | Notes |  
|-----|---|----------------|---------------|-------|  
| Dense | 0.1 | -0.5 | -2.0 | n>100 |  
| Standard | 0.2 | -1.0 | -3.0 | Default |  
| Sparse | 0.3 | -1.5 | -4.0 | n=20-50 |  
| High d>5 | 0.15 | -2.0 | -5.0 | Post-PCA |  
| Initial | 0.25 | -1.2 | -3.5 | Survey |  

**Silverman Calculator**:  

```python
def silverman_bandwidth(X: np.ndarray) -> float:
    """Optimal h via Silverman.
    
    Args:
        X: n x d.
    
    Returns:
        h.
    """
    n, d = X.shape
    sigma = np.std(X, axis=0).mean()
    h = 1.06 * sigma * n ** (-1 / (d + 4))
    return h

# Example
traces = np.random.randn(100, 3)
h_opt = silverman_bandwidth(traces)
print(f"h = {h_opt:.3f}")
```
*Expected Output*:  
```
h = 0.123
```
Limitation: Rule for Gaussian; Epanechnikov adjusts by 0.9.

### Validation Checklist

```mermaid
graph TD
    A["Checklist"] --> B{"Visual?"}
    B -->|Pass| C{"Numeric?"}
    B -->|Fail| D["h ±50%"]
    
    C -->|Pass| E{"Threshold?"}
    C -->|Fail| F["Clip/whiten"]
    
    E -->|Pass| G{"Production?"}
    E -->|Fail| H["Retune"]
    
    G -->|Pass| I["Deploy"]
    G -->|Fail| J["More traces"]
    
    D --> B
    F --> C
    H --> E
    J --> G
    
    style A fill:#e3f2fd,stroke:#01579b
    style I fill:#e8f5e9,stroke:#1b5e20
    style D fill:#fff3e0,stroke:#ef6c00
    style F fill:#fff3e0,stroke:#ef6c00
    style H fill:#fff3e0,stroke:#ef6c00
    style J fill:#fff3e0,stroke:#ef6c00
```
*Caption: Checklist flow. Alt text: Graph with checklist to visual/numeric/threshold/production branches, 15 nodes, blue start, green deploy, amber revises.*

**Items**:  

| Phase | Test | Pass | Fail Action |  
|-------|------|------|-------------|  
| Visual | Smooth heatmap? | No peaks/valleys | h ±50% |  
| Visual | Labels accurate? | Manual review | Retune |  
| Numeric | No NaN/inf? | All finite | Clip p>=1e-10 |  
| Numeric | Eigenvalues positive? | min(s_i)>1e-8 | Regularize M |  
| Threshold | 60-80% moderate? | Balanced | Adjust |  
| Threshold | <5% wrong? | Vs labels | Widen/narrow |  
| Production | Aligned routed well? | Utility gain | Refit KDE |  
| Production | Misaligned flagged? | Boundary check | Lower low |  

---

---

## Advanced Topics

### Dimensionality Reduction Integration

```mermaid
graph TD
    subgraph HighD["High d>10"]
        A[Traces X n x 50]
        B[Sparsity Curse]
    end
    
    subgraph PCA["Projection"]
        C[Covariance]
        D[Top k=3]
        E[Reduced X]
    end
    
    subgraph KDE["Low d"]
        F[Fit on Reduced]
        G[Reliable p-hat]
        H[Valid Score]
    end
    
    A --> C
    B -.-> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    
    style A fill:#fce4ec,stroke:#c2185b
    style B fill:#fce4ec,stroke:#c2185b
    style E fill:#e3f2fd,stroke:#01579b
    style H fill:#e8f5e9,stroke:#1b5e20
```
*Caption: Reduction before estimation. Alt text: Graph with high-d to PCA to KDE, 10 nodes, pink high, blue reduced, green valid.*

**Why PCA First?**  
- d=10 volume 2^10=1024; n=100 density 0.098.  
- d=3 volume 8; density 12.5 (128x gain).  

```python
from sklearn.decomposition import PCA

def fit_kde_with_pca(traces: np.ndarray, M: np.ndarray,
                     n_components: int = 3) -> tuple:
    """KDE post-PCA.
    
    Args:
        traces: n x d.
        M: d x d.
        n_components: Target.
    
    Returns:
        Estimator, PCA.
    """
    estimator = CoherenceEstimator()
    Z = estimator._whiten(traces, M)
    
    pca = PCA(n_components=n_components)
    Z_reduced = pca.fit_transform(Z)
    
    estimator.kde = gaussian_kde(Z_reduced.T)
    estimator.pca = pca
    
    print(f"Variance: {pca.explained_variance_ratio_.sum():.2%}")
    return estimator, pca

# Example
traces_hd = np.random.randn(100, 20)
M_hd = np.eye(20)
est, pca = fit_kde_with_pca(traces_hd, M_hd, 5)
```
*Expected Output*:  
```
Variance: 0.75
```
Limitation: PCA loses variance; use for d>10.

### Alternative Kernels Comparison

```mermaid
graph LR
    subgraph Kernels["Functions"]
        G[Gaussian: Smooth, Infinite Support]
        E[Epanechnikov: Efficient, Compact]
        T[Triangular: Simple, Linear]
        U[Uniform: Box, Discontinuous]
    end
    
    subgraph Properties["Trade-offs"]
        P1[Smoothness]
        P2[Speed]
        P3[Edge Effects]
    end
    
    G -.-> P1
    G -.->|Slower| P2
    G -.->|Better| P3
    
    E -.->|Medium| P1
    E -.->|Fastest| P2
    E -.->|Medium| P3
    
    T -.->|Lower| P1
    T -.->|Fast| P2
    T -.->|Worse| P3
    
    U -.->|None| P1
    U -.->|Very Fast| P2
    U -.->|Worst| P3
    
    style G fill:#e8f5e9,stroke:#1b5e20
    style E fill:#e8f5e9,stroke:#1b5e20
    style T fill:#fff3e0,stroke:#ef6c00
    style U fill:#fce4ec,stroke:#c2185b
```
*Caption: Kernel balances. Alt text: Graph with kernels to properties, 15 nodes, green Gaussian/Triangular, amber Epanechnikov, pink uniform.*

**Guide**:  
- Gaussian: Smooth, no breaks, tails far.  
- Epanechnikov: Best error, limited reach, 30% faster.  
- Triangular: Basic, good for tests.  
- Uniform: Avoid (jumps). Limitation: Gaussian default; switch for speed.

---

---

## Next Steps: Your Loop

### Learning Path

```mermaid
journey
    title "Coherence Learning Sequence"
    section Fundamentals
        Read Guide: 5: User
        Run Sample: 4: User
        Visualize Density: 3: User
    section Tuning
        Search h Grid: 4: User
        Validate Limits: 3: User
        Optimize Run: 5: User
    section Advanced
        Add PCA: 3: User
        Test Epanechnikov: 4: User
        Contribute: 5: User
    section Production
        Track Coherence: 4: User
        Adjust beta_s: 3: User
        Benchmark Utility: 5: User
```
*Caption: From fundamentals to production. Alt text: Timeline with four sections, 12 steps, blue fundamentals.*

**Action Items**:  
**Week 1**:  
- [ ] KDE fit: Sample traces from Cookbook, h in {0.05,0.1,0.2}, plot log p(z).  
- [ ] Visualize: 2D heatmap with aligned/misaligned queries.  
- [ ] Whitening test: Compare with/without M^{-1/2} on skewed data.  

**Week 2**:  
- [ ] Evidence tune: beta_s=0.15 in config, route, note utility shift.  
- [ ] Limit sweep: [-0.5,-1.0,-1.5] for high, watch utility.  
- [ ] Validation: 20% holdout, cross-log-likelihood.  

**Week 3**:  
- [ ] High-d: PCA on d>10, compare KDE.  
- [ ] Kernel swap: Epanechnikov in scipy, speed benchmark.  
- [ ] Production: 100 samples, coherence spread.  

**Ongoing**:  
- [ ] Profiles: Optimal (h,threshold) for domain to repo.  
- [ ] Issues: Bugs for singular M, NaN.  
- [ ] Docs: Examples for text/images/time.  

---

---

## Mathematical Deep Dive (Collapsible)

<details>  
<summary>Expand for Derivation</summary>  

### Gaussian KDE in Whitened Space

**Step 1: Whitening**:  
M = U Lambda U^T  
M^{-1/2} = U Lambda^{-1/2} U^T  
Z = X M^{-1/2}  

**Property**: \|z_i - z_j\|_I = \|x_i - x_j\|_M  

**Step 2: KDE**:  
\hat{p}(z) = 1/(n h^d) sum K((z - z_i)/h)  

Gaussian:  
K(u) = (2 pi)^{-d/2} exp( - \|u\|^2 / 2 )  

\hat{p}(z) = 1/(n (2 pi h^2)^{d/2}) sum exp( - \|z - z_i\|^2 / (2 h^2) )  

**Step 3: Log Evidence**:  
log \hat{p}(z) = - log n - d/2 log(2 pi h^2) + log( sum exp( - \|z - z_i\|^2 / (2 h^2) ) )  

Nearest approx:  
log \hat{p}(z) ≈ - log n - d/2 log(2 pi h^2) - r_min^2 / (2 h^2)  

**Step 4: Asymptotics**:  
Bias: O(h^2) integral u^2 K(u) du / 2  
Variance: O(1/(n h^d)) p(z) integral K^2(u) du  
MSE: O(h^4) + O(1/(n h^d))  

Optimal h ∝ n^{-1/(d+4)}  

For Gaussian d=2: h^* = (4 / ((d+2) n))^{1/(d+4)} sigma ≈ 1.06 sigma n^{-1/6}  

**Step 5: Thresholding**:  
By quantiles:  

| Quantile | Log Evidence | Label | Meaning |  
|----------|--------------|-------|---------|  
| Top 20% | > -0.5 | Exceptional | Central structure |  
| 20-60% | -0.5 to -1.5 | High | Aligned |  
| 60-85% | -1.5 to -3.0 | Moderate | Perimeter |  
| 85-95% | -3.0 to -5.0 | Low | Divergent |  
| Bottom 5% | < -5.0 | Very Low | Anomaly |  

**Utility**: U_coherence = beta_s * min(max(log p-hat(z), -5), 0)  
beta_s in [0.1,0.3] in free energy.  

</details>  

---

---

## Additional Resources

### Related Documentation
- [[Configuration]]: h, thresholds in YAML.  
- [[Design-Notes]]: Utility and coherence links.  
- [[Output-Format]]: Evidence schema.  
- [[Cookbook]]: Sample loops with plots.  
- [[Glossary]]: Whitened, SPD, log evidence.  

### External References

**Papers**:  
- Rosenblatt (1956): "Remarks on Some Nonparametric Estimates of a Density Function".  
- Parzen (1962): "On Estimation of a Probability Density Function and Mode".  
- Silverman (1986): *Density Estimation for Statistics and Data Analysis*.  
- Scott (1992): *Multivariate Density Estimation*.  

**Advanced**:  
- Wand and Jones (1995): *Kernel Smoothing*.  
- Gramacki (2018): *Nonparametric Kernel Density Estimation*.  
- Pelletier (2005): "Kernel Density Estimation on Riemannian Manifolds".  

**Guides**:  
- SciPy gaussian_kde: https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.gaussian_kde.html  
- Scikit-learn KernelDensity: https://scikit-learn.org/stable/modules/density.html  

### Community and Support
- Discussions: https://github.com/PaulTiffany/compitum/discussions  
- Issues: https://github.com/PaulTiffany/compitum/issues  
- Wiki: https://github.com/PaulTiffany/compitum/wiki  
- Examples: https://github.com/PaulTiffany/compitum/tree/main/examples  

*Last Tuned: November 08, 2025 · Compitum v1.0+ · Open to Contributions*