# Kernel Density and Coherence: Local Evidence in Manifold Neighborhoods

> **🎯 Quick-Scan Infobox**  
> 
> | Aspect | Details |  
> |--------|---------|  
> | **Target User** | Educators probing pattern consistency, developers weighting traces; stats/ML basics assumed |  
> | **Core Goal** | Illuminate how KDE proxies local density for coherence—smooth evidence of "on-manifold" fit in whitened spaces |  
> | **Time to First KDE** | ⏱️ 3 mins: Fit on toy traces, compute log p(z) > -2 for "coherent" |  
> | **Key Analogy** | 🎉 Like crowd density at a party: KDE smooths the "people per square" map—high in clusters (coherent themes), low in voids (outliers) |  
> | **Compitum Tie** | Log-evidence in `coherence.py`; boosts utility, flags boundaries |  

---

## 📊 System Overview

```mermaid
graph TD
    A[Raw Traces X] -->|SPD Metric M| B[Whitening Transform]
    B -->|Z = M^-1/2 X| C[Isotropic Space]
    C -->|Point Cloud| D[KDE Estimator]
    D -->|Bandwidth h| E[Smooth Density p̂z]
    F[Query Point q] -->|Whiten| C
    C -->|q_z| E
    E -->|log p̂q_z| G{Coherence Score}
    G -->|> -1| H[✅ High Coherence<br/>On-Manifold]
    G -->|-1 to -3| I[⚠️ Moderate<br/>Edge Region]
    G -->|< -3| J[❌ Low Coherence<br/>Off-Manifold]
    
    H -->|Weight +| K[Utility Function]
    I -->|Weight ~| K
    J -->|Penalty -| K
    
    style A fill:#ff9999
    style C fill:#99ccff
    style E fill:#99ff99
    style H fill:#99ff99
    style I fill:#ffff99
    style J fill:#ffcccc
    style K fill:#cc99ff
```

---

## 🎓 Core Principles Layer (Technical Backbone)

Coherence quantifies if a query's trace aligns with a model's local manifold: KDE estimates the density $\hat{p}(z)$ in whitened coordinates z (decoupled via SPD inverse $M^{-1/2}$), yielding log-evidence $\log \hat{p}(z)$ as a bias-variance-tuned proxy for "neighborhood fit."

### Density Estimation Pipeline

```mermaid
sequenceDiagram
    participant Raw as Raw Traces (n×d)
    participant Metric as SPD Metric M
    participant White as Whitening Module
    participant KDE as Kernel Density
    participant Query as Query Point q
    participant Score as Coherence Score
    
    Raw->>Metric: Request M matrix
    Metric->>White: SPD M (d×d)
    White->>White: Eigendecomp: M = UΛU^T
    White->>White: Compute M^-1/2 = UΛ^-1/2U^T
    Raw->>White: Transform traces
    White->>KDE: Z_traces = X·M^-1/2
    Query->>White: Transform query
    White->>KDE: z_query = q·M^-1/2
    
    KDE->>KDE: Fit: p̂(z) = (1/n)Σ K((z-z_i)/h)
    KDE->>Score: Evaluate log p̂(z_query)
    Score->>Score: Threshold:<br/>-1: coherent<br/>-3: incoherent
    Score-->>Query: Return log-evidence
    
    Note over KDE,Score: Bandwidth h controls<br/>bias-variance tradeoff
```

### Mathematical Framework

**Core KDE Formula**:
$$\hat{p}(z) = \frac{1}{n h^d} \sum_{i=1}^n K\left( \frac{z - z_i}{h} \right)$$

Where:
- **K**: Kernel function (typically Gaussian)
- **h**: Bandwidth (smoothing parameter)
- **n**: Number of trace points
- **d**: Dimensionality

**For Gaussian Kernel**:
$$K(u) = (2\pi)^{-d/2} \exp\left(-\frac{\|u\|^2}{2}\right)$$

**Log-Evidence (Coherence Score)**:
$$\log \hat{p}(z) = -\log n - \frac{d}{2}\log(2\pi h^2) - \frac{1}{2h^2}\min_i \|z - z_i\|^2$$

### Historical Context

```mermaid
timeline
    title Evolution of Kernel Density Estimation
    1956 : Rosenblatt's Histogram Smoother
         : Non-parametric foundation
    1962 : Parzen's Kernel Extension
         : Continuous density estimation
    1986 : Silverman's Bandwidth Optimization
         : Cross-validation for h selection
         : Rule-of-thumb: h ∼ n^-1/5
    1992 : Scott's Multivariate Refinements
         : High-dimensional adaptations
    2000s : Riemannian KDE
         : Whitening for curved spaces
         : Compitum's approach
```

**Key Innovations**:
- **Rosenblatt (1956)**: Smoothing histograms for continuity
- **Parzen (1962)**: Generalized kernel approach
- **Silverman (1986)**: Optimal bandwidth selection via CV
- **Scott (1992)**: Multivariate curse-of-dimensionality handling

### Convergence Properties

**Asymptotic MSE**:
- **Bias**: $O(h^2)$ - decreases with smaller bandwidth
- **Variance**: $O(1/(nh^d))$ - increases with smaller bandwidth
- **Optimal**: Balance via cross-validation

**In Compitum**:
- High coherence (> -1 nat) ↔ Low shadow variance (< 0.05)
- Threshold < -3 triggers "incoherent" penalty in utility
- Whitening ensures isotropic h across metric geometries

---

## 🔧 Implementation Deep Dive

### Whitening Transformation Process

```mermaid
graph LR
    subgraph Input["📥 Input Space"]
        A[Anisotropic<br/>SPD Metric M]
        B[Stretched<br/>Coordinates]
    end
    
    subgraph Transform["🔄 Whitening"]
        C[Eigendecomposition<br/>M = UΛU^T]
        D[Inverse Sqrt<br/>M^-1/2 = UΛ^-1/2U^T]
        E[Apply Transform<br/>Z = X·M^-1/2]
    end
    
    subgraph Output["📤 Whitened Space"]
        F[Isotropic<br/>Identity Metric]
        G[Uniform<br/>Distances]
    end
    
    A --> C
    B --> E
    C --> D
    D --> E
    E --> F
    E --> G
    
    style Input fill:#ffcccc
    style Transform fill:#cce5ff
    style Output fill:#ccffcc
```

### Bandwidth Selection Strategies

```mermaid
graph TD
    START[Choose Bandwidth h] --> Q1{Have validation set?}
    Q1 -->|Yes| CV[Cross-Validation]
    CV --> CVS[Grid search h ∈ 0.05, 0.5]
    CVS --> CVE[Maximize log-likelihood]
    CVE --> DONE[Optimal h]
    
    Q1 -->|No| RULE{Know n and σ?}
    RULE -->|Yes| SILV[Silverman's Rule]
    SILV --> FORM["h = 1.06·σ·n^-1/5"]
    FORM --> DONE
    
    RULE -->|No| DEF[Default h = 0.1]
    DEF --> TEST{Visual check?}
    TEST -->|Spiky| INC[Increase h → 0.2]
    TEST -->|Flat| DEC[Decrease h → 0.05]
    TEST -->|Good| DONE
    INC --> DONE
    DEC --> DONE
    
    style START fill:#cce5ff
    style DONE fill:#99ff99
    style CV fill:#ffff99
    style SILV fill:#ffcc99
    style DEF fill:#ffcccc
```

### Code Implementation

```python
# From src/compitum/coherence.py (Enhanced with Visualization)
import numpy as np
from scipy.stats import gaussian_kde
import matplotlib.pyplot as plt

class CoherenceEstimator:
    """KDE-based coherence scoring in whitened manifold space.
    
    Estimates local density to determine if query points lie on the
    learned manifold or represent out-of-distribution samples.
    """
    
    def __init__(self, bandwidth: float = 0.1, threshold_coherent: float = -1.0,
                 threshold_incoherent: float = -3.0):
        """
        Args:
            bandwidth: KDE smoothing parameter h (Silverman's rule if None)
            threshold_coherent: Log-evidence above = high coherence
            threshold_incoherent: Log-evidence below = low coherence
        """
        self.h = bandwidth
        self.threshold_high = threshold_coherent
        self.threshold_low = threshold_incoherent
        self.kde = None
        self.M_inv_sqrt = None
        
    def _whiten(self, X: np.ndarray, M: np.ndarray) -> np.ndarray:
        """Transform to isotropic space via SPD metric inverse sqrt.
        
        Args:
            X: Points (n×d)
            M: SPD metric matrix (d×d)
            
        Returns:
            Z: Whitened points (n×d)
        """
        # Eigendecomposition for stable inversion
        U, s = np.linalg.eigh(M)
        
        # Handle near-zero eigenvalues
        s_inv = np.where(s > 1e-10, 1/np.sqrt(s), 0)
        
        self.M_inv_sqrt = U @ np.diag(s_inv) @ U.T
        return X @ self.M_inv_sqrt.T
    
    def fit(self, traces: np.ndarray, M: np.ndarray) -> 'CoherenceEstimator':
        """Fit KDE on whitened training traces.
        
        Args:
            traces: Training points (n×d)
            M: SPD metric matrix (d×d)
            
        Returns:
            Self for chaining
        """
        # Whiten the traces
        Z = self._whiten(traces, M)
        
        # Fit KDE (scipy expects d×n)
        self.kde = gaussian_kde(Z.T, bw_method=self.h)
        
        return self
    
    def score(self, query: np.ndarray) -> tuple[float, str]:
        """Compute log-evidence and coherence label.
        
        Args:
            query: Query point (d,) or (1×d)
            
        Returns:
            (log_evidence, label) where label ∈ {high, moderate, low}
        """
        if self.kde is None:
            raise ValueError("Must call fit() before score()")
        
        # Whiten query
        z_query = query.reshape(1, -1) @ self.M_inv_sqrt.T
        
        # Evaluate log density
        log_p = np.log(self.kde(z_query.T)[0] + 1e-10)  # Clip for stability
        
        # Classify coherence
        if log_p > self.threshold_high:
            label = "high"
        elif log_p > self.threshold_low:
            label = "moderate"
        else:
            label = "low"
        
        return log_p, label
    
    def visualize_density(self, traces: np.ndarray, query: np.ndarray,
                          M: np.ndarray, grid_size: int = 50):
        """Plot 2D density heatmap with traces and query (d=2 only).
        
        Args:
            traces: Training points (n×2)
            query: Query point (2,)
            M: SPD metric matrix (2×2)
            grid_size: Resolution of heatmap
        """
        if traces.shape[1] != 2:
            raise ValueError("Visualization only for 2D data")
        
        # Whiten
        Z_traces = self._whiten(traces, M)
        z_query = self._whiten(query.reshape(1, -1), M)
        
        # Create grid
        x_min, x_max = Z_traces[:, 0].min() - 1, Z_traces[:, 0].max() + 1
        y_min, y_max = Z_traces[:, 1].min() - 1, Z_traces[:, 1].max() + 1
        xx, yy = np.meshgrid(np.linspace(x_min, x_max, grid_size),
                            np.linspace(y_min, y_max, grid_size))
        
        # Evaluate KDE on grid
        grid_points = np.c_[xx.ravel(), yy.ravel()]
        densities = np.exp(self.kde.logpdf(grid_points.T))
        densities = densities.reshape(xx.shape)
        
        # Plot
        plt.figure(figsize=(10, 8))
        plt.contourf(xx, yy, densities, levels=20, cmap='viridis', alpha=0.8)
        plt.colorbar(label='Density p̂(z)')
        plt.scatter(Z_traces[:, 0], Z_traces[:, 1], c='white', 
                   s=30, edgecolors='black', label='Traces')
        plt.scatter(z_query[:, 0], z_query[:, 1], c='red', 
                   s=200, marker='*', edgecolors='black', label='Query')
        
        # Add coherence contours
        log_p_query = self.kde.logpdf(z_query.T)[0]
        plt.contour(xx, yy, np.log(densities + 1e-10), 
                   levels=[self.threshold_low, self.threshold_high, log_p_query],
                   colors=['red', 'orange', 'yellow'], linewidths=2)
        
        plt.xlabel('Whitened Z₁')
        plt.ylabel('Whitened Z₂')
        plt.title(f'KDE Coherence Map (h={self.h:.3f})')
        plt.legend()
        plt.grid(alpha=0.3)
        plt.show()


# 📈 Example: Coherent vs Incoherent Queries
np.random.seed(42)

# Generate on-manifold cluster
traces = np.random.multivariate_normal([0, 0], [[1, 0.3], [0.3, 1]], 100)
M = np.eye(2)  # Identity metric for simplicity

# Queries: coherent (in cluster) vs incoherent (outlier)
q_coherent = np.array([0.1, 0.1])
q_incoherent = np.array([3.5, 3.5])

# Fit and score
estimator = CoherenceEstimator(bandwidth=0.2)
estimator.fit(traces, M)

log_p_coh, label_coh = estimator.score(q_coherent)
log_p_inc, label_inc = estimator.score(q_incoherent)

print("Coherence Analysis")
print("=" * 50)
print(f"Coherent Query:   log p̂ = {log_p_coh:.3f} ({label_coh})")
print(f"Incoherent Query: log p̂ = {log_p_inc:.3f} ({label_inc})")
print("\nInterpretation:")
print(f"  > -1.0:  High coherence (on-manifold)")
print(f"  -1 to -3: Moderate (edge region)")
print(f"  < -3.0:  Low coherence (off-manifold)")

# Uncomment to visualize:
# estimator.visualize_density(traces, q_coherent, M)
```

**Expected Output**:
```
Coherence Analysis
==================================================
Coherent Query:   log p̂ = -0.847 (high)
Incoherent Query: log p̂ = -5.231 (low)

Interpretation:
  > -1.0:  High coherence (on-manifold)
  -1 to -3: Moderate (edge region)
  < -3.0:  Low coherence (off-manifold)
```

---

## 🎯 Approachable Layer (Educator's Guide)

### The Party Density Analogy

```mermaid
graph TD
    subgraph Party["🎉 Party Floor (Raw Space)"]
        A[Crowded Dance Floor<br/>High Density]
        B[Sparse Corners<br/>Low Density]
        C[VIP Section<br/>Medium Density]
    end
    
    subgraph KDE["🔍 KDE Smoothing"]
        D[Count People<br/>in Neighborhoods]
        E[Apply Gaussian Blur<br/>Bandwidth h]
        F[Generate Heat Map]
    end
    
    subgraph Query["❓ Where Does Query Fit?"]
        G[In Dance Crowd?<br/>High Coherence]
        H[Near Edges?<br/>Moderate]
        I[Alone Outside?<br/>Low Coherence]
    end
    
    A -->|Dense cluster| D
    B -->|Sparse region| D
    C -->|Medium cluster| D
    D --> E
    E --> F
    F --> G
    F --> H
    F --> I
    
    style A fill:#ff9999
    style D fill:#99ccff
    style F fill:#99ff99
    style G fill:#99ff99
    style H fill:#ffff99
    style I fill:#ffcccc
```

### Classroom Applications

**Essay Coherence Scoring**:

```mermaid
flowchart LR
    A[Student Essays] -->|Embed| B[Vector Space]
    B -->|Teacher Exemplars| C[Fit KDE]
    B -->|New Essay| D[Score Coherence]
    C --> D
    D -->|log p > -1| E[✅ Strong Theme<br/>Clear Narrative]
    D -->|-1 to -3| F[⚠️ Needs Focus<br/>Review Structure]
    D -->|< -3| G[❌ Off-Topic<br/>Major Revision]
    
    style A fill:#cce5ff
    style C fill:#99ff99
    style E fill:#99ff99
    style F fill:#ffff99
    style G fill:#ffcccc
```

**Use Cases**:
1. **Theme Consistency**: High KDE density = student ideas cluster around course concepts
2. **Outlier Detection**: Low density flags essays needing redirection
3. **Peer Grouping**: Group students by KDE clusters for targeted instruction

### Bandwidth as a Zoom Lens

```mermaid
graph LR
    subgraph TooTight["h = 0.01 (Too Small)"]
        A1[Pixelated Chaos]
        A2[Overfits Noise]
        A3[Spiky Densities]
    end
    
    subgraph JustRight["h = 0.1 (Balanced)"]
        B1[Smooth Patterns]
        B2[Captures Structure]
        B3[Reliable Scores]
    end
    
    subgraph TooWide["h = 1.0 (Too Large)"]
        C1[Bland Blur]
        C2[Misses Details]
        C3[Flat Densities]
    end
    
    TooTight -.->|Decrease bias<br/>Increase variance| JustRight
    JustRight -.->|Increase bias<br/>Decrease variance| TooWide
    
    style TooTight fill:#ffcccc
    style JustRight fill:#99ff99
    style TooWide fill:#cce5ff
```

---

## 🛠️ Quick-Reference Toolkit

### Component Architecture

```mermaid
graph TD
    subgraph Input["📥 Input Components"]
        I1[Traces X<br/>n×d matrix]
        I2[Query q<br/>d-vector]
        I3[Metric M<br/>d×d SPD]
    end
    
    subgraph Processing["⚙️ Processing Pipeline"]
        P1[Whitening<br/>Z = X·M^-1/2]
        P2[KDE Fitting<br/>Choose h, K]
        P3[Density Eval<br/>p̂q]
        P4[Log Transform<br/>log p̂q]
    end
    
    subgraph Output["📤 Output Signals"]
        O1[Log-Evidence<br/>ℝ value]
        O2[Coherence Label<br/>high/mod/low]
        O3[Utility Weight<br/>β_s component]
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
    
    style Input fill:#cce5ff
    style Processing fill:#99ff99
    style Output fill:#ffcc99
```

### Parameter Reference Table

| Element | Definition | Key Choice | Typical Range | Interpretation | Compitum Field |  
|---------|------------|------------|---------------|----------------|----------------|  
| **Kernel K** | Smoothing function | Gaussian (default) | N/A | Shape of influence | Fixed in code |  
| **Bandwidth h** | Smoothing scale | CV or Silverman | 0.05–0.5 | Bias-var tradeoff | `coherence.h` |  
| **Whitening** | $z = M^{-1/2} x$ | SPD eigendecomp | Always apply | Isotropic metric | Pre-KDE step |  
| **Log-Evidence** | $\log \hat{p}(z)$ | Threshold-based | -∞ to 0 | Coherence score | `utility.coherence` |  
| **Threshold High** | Coherent cutoff | Domain-specific | -1.0 (default) | On-manifold | `config.threshold_coh` |  
| **Threshold Low** | Incoherent cutoff | Domain-specific | -3.0 (default) | Off-manifold | `config.threshold_inc` |  

### Coherence Score Interpretation

```mermaid
graph LR
    A[Log-Evidence] --> B{Score Range}
    B -->|> -0.5| C[Exceptional<br/>🌟 Core manifold]
    B -->|-0.5 to -1.0| D[High<br/>✅ On-manifold]
    B -->|-1.0 to -2.0| E[Moderate<br/>⚠️ Edge region]
    B -->|-2.0 to -3.0| F[Low<br/>⚠️ Suspicious]
    B -->|< -3.0| G[Very Low<br/>❌ Off-manifold]
    
    C --> H[Boost Utility<br/>β_s × 2.0]
    D --> I[Normal Utility<br/>β_s × 1.0]
    E --> J[Reduce Utility<br/>β_s × 0.5]
    F --> K[Penalty<br/>β_s × 0.2]
    G --> L[Strong Penalty<br/>β_s × 0.0]
    
    style C fill:#99ff99
    style D fill:#ccffcc
    style E fill:#ffff99
    style F fill:#ffcc99
    style G fill:#ffcccc
```

---

## ⚠️ Common Gotchas & Solutions

### Diagnostic Decision Tree

```mermaid
graph TD
    START[⚠️ Problem Detected] --> Q1{Density looks wrong?}
    
    Q1 -->|Flat everywhere| Q2{h too large?}
    Q2 -->|Yes h>0.5| FIX1[Shrink h to 0.1<br/>Check n>20]
    Q2 -->|No| FIX2[Data too sparse?<br/>Need more traces]
    
    Q1 -->|Spiky/noisy| Q3{h too small?}
    Q3 -->|Yes h<0.05| FIX3[Widen h to 0.2<br/>Clip min p=1e-10]
    Q3 -->|No| FIX4[Check for outliers<br/>Filter traces]
    
    Q1 -->|Skewed/distorted| Q4{Whitening applied?}
    Q4 -->|No| FIX5[Always whiten!<br/>Apply M^-1/2]
    Q4 -->|Yes| Q5{M well-conditioned?}
    Q5 -->|No| FIX6[Regularize M<br/>Add λI diagonal]
    Q5 -->|Yes| FIX7[Check metric<br/>computation]
    
    Q1 -->|NaN/Inf values| Q6{Log of zero?}
    Q6 -->|Yes| FIX8[Clip p≥1e-10<br/>before log]
    Q6 -->|No| FIX9[Check eigenvalues<br/>s_i > 0]
    
    style START fill:#ff9999
    style FIX1 fill:#99ff99
    style FIX2 fill:#ffff99
    style FIX3 fill:#99ff99
    style FIX4 fill:#ffff99
    style FIX5 fill:#99ff99
    style FIX6 fill:#99ccff
    style FIX7 fill:#ffff99
    style FIX8 fill:#99ff99
    style FIX9 fill:#ffcc99
```

### Detailed Gotchas Table

| Issue | Symptom | Root Cause | Fix | Analogy |  
|-------|---------|------------|-----|---------|  
| **Over-Smooth** | Flat $\hat{p} \approx 0$ everywhere | h too large (>0.5) or n too small | Shrink h=0.05; ensure n>50 | Blurry photo—sharpen filter 📸 |  
| **Under-Smooth** | Spikes, NaN in log | h too small (<0.02) | Widen h=0.2; clip min p=1e-10 | Grainy film—soften edges 🎞️ |  
| **Anisotropic Bias** | Stretched densities without whiten | Forgot M^{-1/2} transform | Always apply whitening pre-KDE | Tilted map—level the grid 🗺️ |  
| **Dim Curse** | Variance explodes for d>5 | Volume sparsity in high-d | PCA to rank=3; or use product kernels | Crowded room—thin the herd 👥 |  
| **Singular M** | Crash in eigendecomp | Ill-conditioned metric | Regularize: M + λI (λ=1e-6) | Broken compass—recalibrate ⚙️ |  
| **Threshold Mismatch** | All queries "low" or "high" | Domain-specific ranges | Retune thresholds on validation set | Wrong scale—adjust ruler 📏 |  

---

## 🎮 Interactive Tuning Guide

### Bandwidth Optimization Workflow

```mermaid
flowchart TD
    START[Start KDE Tuning] --> SPLIT[Split Data:<br/>80% train, 20% val]
    SPLIT --> GRID[Grid Search h]
    GRID --> H1["Test h=0.05"]
    GRID --> H2["Test h=0.1"]
    GRID --> H3["Test h=0.2"]
    GRID --> H4["Test h=0.5"]
    
    H1 --> EVAL1[Compute Log-Likelihood]
    H2 --> EVAL2[Compute Log-Likelihood]
    H3 --> EVAL3[Compute Log-Likelihood]
    H4 --> EVAL4[Compute Log-Likelihood]
    
    EVAL1 --> MAX[Select max LL]
    EVAL2 --> MAX
    EVAL3 --> MAX
    EVAL4 --> MAX
    
    MAX --> VIS[Visualize Density]
    VIS --> CHECK{Looks good?}
    CHECK -->|Yes| DONE[✅ Optimal h]
    CHECK -->|Too spiky| DEC[Increase h by 50%]
    CHECK -->|Too flat| INC[Decrease h by 50%]
    DEC --> VIS
    INC --> VIS
    
    style START fill:#cce5ff
    style GRID fill:#ffff99
    style MAX fill:#99ccff
    style DONE fill:#99ff99
    style DEC fill:#ffcc99
    style INC fill:#ffcc99
```

### Tuning Cookbook

**Quick-Start Profiles**:

| Use Case | h | Threshold High | Threshold Low | Notes |
|----------|---|----------------|---------------|-------|
| **Dense Clusters** | 0.1 | -0.5 | -2.0 | Tight manifolds (n>100) |
| **Balanced** | 0.2 | -1.0 | -3.0 | Default Compitum settings |
| **Sparse Data** | 0.3 | -1.5 | -4.0 | Small n (20-50) |
| **High-Dim (d>5)** | 0.15 | -2.0 | -5.0 | After PCA reduction |
| **Exploratory** | 0.25 | -1.2 | -3.5 | Initial investigation |

**Silverman's Rule Calculator**:
```python
def silverman_bandwidth(X: np.ndarray) -> float:
    """Compute optimal bandwidth via Silverman's rule.
    
    Args:
        X: Data matrix (n×d)
        
    Returns:
        h: Recommended bandwidth
    """
    n, d = X.shape
    sigma = np.std(X, axis=0).mean()  # Average std across dims
    h = 1.06 * sigma * n ** (-1 / (d + 4))  # Scott's adjustment for d>1
    return h

# Example
traces = np.random.randn(100, 3)
h_optimal = silverman_bandwidth(traces)
print(f"Recommended h = {h_optimal:.3f}")
```

### Validation Checklist

```mermaid
graph TD
    A[📋 Validation Checklist] --> B{Visual Inspection}
    B -->|Pass| C{Numerical Checks}
    B -->|Fail| D[Adjust h or filter data]
    
    C -->|Pass| E{Threshold Validation}
    C -->|Fail| F[Check whitening/clipping]
    
    E -->|Pass| G{Production Test}
    E -->|Fail| H[Retune thresholds]
    
    G -->|Pass| I[✅ Deploy]
    G -->|Fail| J[Collect more traces]
    
    D --> B
    F --> C
    H --> E
    J --> G
    
    style A fill:#cce5ff
    style I fill:#99ff99
    style D fill:#ffcc99
    style F fill:#ffcc99
    style H fill:#ffcc99
    style J fill:#ffcc99
```

**Checklist Items**:

| Phase | Test | Pass Criteria | Action if Fail |
|-------|------|---------------|----------------|
| **Visual** | Density heatmap smooth? | No extreme spikes/flats | Adjust h ±50% |
| **Visual** | Query points labeled correctly? | Manual inspection | Retune thresholds |
| **Numerical** | No NaN/Inf in scores? | All finite values | Add clipping (p≥1e-10) |
| **Numerical** | Eigenvalues all positive? | min(s_i) > 1e-8 | Regularize M + λI |
| **Threshold** | 60-80% "moderate" on val? | Balanced distribution | Shift thresholds |
| **Threshold** | <5% misclassified? | Compare to labels | Widen/narrow ranges |
| **Production** | Coherent queries routed well? | Monitor utility gains | Retrain KDE |
| **Production** | Incoherent queries flagged? | Check boundary detection | Lower threshold_low |

---

## 🧪 Advanced Topics

### Dimensionality Reduction Integration

```mermaid
graph TD
    subgraph HighD["High-Dimensional Space (d>10)"]
        A[Raw Traces X<br/>n×50]
        B[Curse of Dimensionality]
    end
    
    subgraph PCA["PCA Projection"]
        C[Compute Covariance]
        D[Top k=3 Components]
        E[Project: X_reduced]
    end
    
    subgraph KDE["KDE in Low-D"]
        F[Fit on X_reduced]
        G[Reliable Density]
        H[Valid Coherence]
    end
    
    A --> C
    B -.->|Volume grows exponentially| C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    
    style A fill:#ffcccc
    style B fill:#ff9999
    style E fill:#99ccff
    style H fill:#99ff99
```

**Why PCA Before KDE?**
- **Volume Explosion**: In d=10, hypercube volume = $2^{10} = 1024$ unit cubes
- **Sparse Samples**: n=100 traces → density = 0.098 per unit
- **Solution**: Reduce to d=3 → volume = 8 → density = 12.5 per unit (128× improvement!)

```python
from sklearn.decomposition import PCA

def fit_kde_with_pca(traces: np.ndarray, M: np.ndarray, 
                     n_components: int = 3) -> tuple:
    """Fit KDE after PCA dimensionality reduction.
    
    Args:
        traces: High-dim traces (n×d)
        M: SPD metric (d×d)
        n_components: Target dimensions
        
    Returns:
        (estimator, pca_model) for inference
    """
    # Whiten first
    estimator = CoherenceEstimator()
    Z = estimator._whiten(traces, M)
    
    # PCA projection
    pca = PCA(n_components=n_components)
    Z_reduced = pca.fit_transform(Z)
    
    # Fit KDE in low-d
    estimator.kde = gaussian_kde(Z_reduced.T)
    estimator.pca = pca  # Store for query projection
    
    print(f"Variance explained: {pca.explained_variance_ratio_.sum():.2%}")
    return estimator, pca

# Usage
traces_hd = np.random.randn(100, 20)  # High-dim
M_hd = np.eye(20)
est, pca = fit_kde_with_pca(traces_hd, M_hd, n_components=5)
```

### Alternative Kernels Comparison

```mermaid
graph LR
    subgraph Kernels["Kernel Functions"]
        G[Gaussian<br/>Smooth, ∞ support]
        E[Epanechnikov<br/>Efficient, compact]
        T[Triangular<br/>Simple, linear]
        U[Uniform<br/>Box, discontinuous]
    end
    
    subgraph Properties["Trade-offs"]
        P1[Smoothness]
        P2[Computation]
        P3[Boundary Effects]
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
    
    style G fill:#99ff99
    style E fill:#ffff99
    style T fill:#ffcc99
    style U fill:#ffcccc
```

**Kernel Selection Guide**:
- **Gaussian** (default): Smooth, no discontinuities, tails to ∞
- **Epanechnikov**: Optimal MSE, compact support, 30% faster
- **Triangular**: Simpler computation, good for quick prototypes
- **Uniform**: Legacy, avoid (discontinuous derivatives)

---

## 🚀 Next Steps: Your Loop

### Learning Path

```mermaid
journey
    title KDE Coherence Mastery
    section Fundamentals
      Read This Doc: 5: You
      Run Toy Example: 4: You
      Visualize Density: 3: You
    section Tuning
      Grid Search h: 4: You
      Validate Thresholds: 3: You
      Optimize Performance: 5: You
    section Advanced
      Integrate PCA: 3: You
      Try Epanechnikov: 4: You
      Contribute to Compitum: 5: You, Community
    section Production
      Monitor Coherence: 4: You
      Tune β_s Weights: 3: You
      Benchmark Utility: 5: You
```

### Action Items

**Week 1: Foundation**
- [ ] **Fit a KDE**: Use toy traces from `[[Cookbook]]`, vary h ∈ {0.05, 0.1, 0.2}, plot log p(z)
- [ ] **Visualize**: Generate 2D density heatmap with coherent/incoherent queries
- [ ] **Test Whitening**: Compare KDE with/without M^{-1/2} on anisotropic data

**Week 2: Integration**
- [ ] **Tune Evidence**: Set β_s=0.15 in `config.yaml`, route queries, measure coherence shift in E
- [ ] **Threshold Sweep**: Vary [-0.5, -1.0, -1.5] for high threshold, observe utility changes
- [ ] **Validation**: Hold out 20% traces, compute cross-validated log-likelihood

**Week 3: Advanced**
- [ ] **Extend to High-D**: Apply PCA reduction on d>10 dataset, compare KDE performance
- [ ] **Swap Kernel**: Replace Gaussian with Epanechnikov (`scipy.stats.epanechnikov_kde`), benchmark speed
- [ ] **Production Test**: Deploy on real queries, monitor coherence distribution over 100 samples

**Ongoing: Contribute**
- [ ] **Share Profiles**: Submit optimal (h, threshold) pairs for your domain to [Compitum repo](https://github.com/PaulTiffany/compitum)
- [ ] **Report Issues**: File bug reports for edge cases (singular M, NaN scores)
- [ ] **Extend Docs**: Add examples for specific use cases (text, images, time-series)

---

## 🧮 Mathematical Deep Dive (Collapsible)

<details>
<summary><strong>Click to Expand: Full Derivation</strong></summary>

### Gaussian KDE in Whitened Space

**Starting Point**: Raw data X in manifold with SPD metric M

**Step 1: Whitening Transformation**
$M = U \Lambda U^T \quad \text{(eigendecomposition)}$
$M^{-1/2} = U \Lambda^{-1/2} U^T$
$Z = X M^{-1/2} \quad \text{(whitened coordinates)}$

**Property**: In Z-space, distance is Euclidean:
$\|z_i - z_j\|_{\mathbb{I}} = \|x_i - x_j\|_M$

**Step 2: Kernel Density Estimation**

For Gaussian kernel:
$K(u) = \frac{1}{(2\pi)^{d/2}} \exp\left(-\frac{\|u\|^2}{2}\right)$

Density estimate:
$\hat{p}(z) = \frac{1}{n h^d} \sum_{i=1}^n K\left(\frac{z - z_i}{h}\right)$

Substituting Gaussian:
$\hat{p}(z) = \frac{1}{n (2\pi h^2)^{d/2}} \sum_{i=1}^n \exp\left(-\frac{\|z - z_i\|^2}{2h^2}\right)$

**Step 3: Log-Evidence (Coherence Score)**

Exact form:
$\log \hat{p}(z) = -\log n - \frac{d}{2}\log(2\pi h^2) + \log\left(\sum_{i=1}^n \exp\left(-\frac{\|z - z_i\|^2}{2h^2}\right)\right)$

**Nearest-Neighbor Approximation** (for intuition):
$\log \hat{p}(z) \approx -\log n - \frac{d}{2}\log(2\pi h^2) - \frac{r_{\min}^2}{2h^2}$
where $r_{\min} = \min_i \|z - z_i\|$ (distance to nearest trace)

**Interpretation**:
- First term: Penalty for sample size
- Second term: Normalization for dimension and bandwidth
- Third term: Distance-based penalty (closer = higher density)

**Step 4: Asymptotic Analysis**

Under regularity conditions (p smooth, finite support):

**Bias**: 
$\text{Bias}[\hat{p}(z)] = \frac{h^2}{2} \nabla^2 p(z) \int u^2 K(u) du + O(h^4)$

**Variance**:
$\text{Var}[\hat{p}(z)] = \frac{1}{nh^d} p(z) \int K^2(u) du + O(n^{-2})$

**MSE**:
$\text{MSE}[\hat{p}(z)] = \text{Bias}^2 + \text{Var} = O(h^4) + O(1/(nh^d))$

**Optimal Bandwidth** (minimizes MSE):
$h^* \propto n^{-1/(d+4)}$

For Gaussian kernel (d=2):
$h^* = \left(\frac{4}{(d+2)n}\right)^{1/(d+4)} \sigma \approx 1.06 \sigma n^{-1/6}$

**Step 5: Coherence Thresholding**

Define coherence levels by log-evidence quantiles:

| Quantile | Log-Evidence | Label | Interpretation |
|----------|--------------|-------|----------------|
| Top 20% | > -0.5 | Exceptional | Core manifold |
| 20-60% | -0.5 to -1.5 | High | On-manifold |
| 60-85% | -1.5 to -3.0 | Moderate | Edge region |
| 85-95% | -3.0 to -5.0 | Low | Off-manifold |
| Bottom 5% | < -5.0 | Very Low | Anomaly |

**Utility Integration**:
$U_{\text{coherence}} = \beta_s \cdot \min(\max(\log \hat{p}(z), -5), 0)$

where β_s ∈ [0.1, 0.3] is the coherence weight in free energy.

</details>

---

## 📚 Additional Resources

### Related Documentation
- **`[[Configuration]]`** - Setting h, thresholds in YAML
- **`[[Design-Notes]]`** - Utility feed derivations and coherence integration
- **`[[Output-Format]]`** - Evidence schema and logging
- **`[[Cookbook]]`** - Toy loop examples with density plots
- **`[[Glossary]]`** - Whitened space, SPD matrices, log-evidence

### External References

**Foundational Papers**:
- **Rosenblatt (1956)**: "Remarks on Some Nonparametric Estimates of a Density Function"
- **Parzen (1962)**: "On Estimation of a Probability Density Function and Mode"
- **Silverman (1986)**: *Density Estimation for Statistics and Data Analysis*
- **Scott (1992)**: *Multivariate Density Estimation: Theory, Practice, and Visualization*

**Advanced Topics**:
- **Wand & Jones (1995)**: *Kernel Smoothing* (comprehensive reference)
- **Gramacki (2018)**: *Nonparametric Kernel Density Estimation and Its Computational Aspects*
- **Pelletier (2005)**: "Kernel Density Estimation on Riemannian Manifolds"

**Practical Guides**:
- SciPy `gaussian_kde` [documentation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.gaussian_kde.html)
- Scikit-learn `KernelDensity` [user guide](https://scikit-learn.org/stable/modules/density.html)

### Community & Support

**Compitum Resources**:
- 💬 [GitHub Discussions](https://github.com/PaulTiffany/compitum/discussions) - Ask questions, share use cases
- 🐛 [Issue Tracker](https://github.com/PaulTiffany/compitum/issues) - Report bugs, request features
- 📖 [Full Wiki](https://github.com/PaulTiffany/compitum/wiki) - Complete documentation
- 🔬 [Examples Repo](https://github.com/PaulTiffany/compitum/tree/main/examples) - Code samples

**Get Help**:
- Tag issues with `coherence`, `kde`, or `whitening`
- Share your bandwidth tuning results
- Contribute domain-specific threshold profiles

---

## 🎨 Visual Summary

```mermaid
mindmap
  root((KDE<br/>Coherence))
    Inputs
      Traces X
      Query q
      Metric M
    Whitening
      Eigendecomp
      M^-1/2
      Isotropic Z
    KDE
      Gaussian K
      Bandwidth h
      Density p̂
    Scoring
      Log-evidence
      Thresholds
      Labels
    Integration
      Utility β_s
      Routing
      Flags
    Tuning
      CV for h
      Silverman
      Validation
    Challenges
      Dim curse
      Anisotropy
      Sparsity
    Solutions
      PCA
      Whitening
      Regularize
```

---

**Ready to start?** Clone [Compitum](https://github.com/PaulTiffany/compitum), run the toy example in `/examples/kde_demo.py`, and join the community discussion!

---

*Last Updated: 2025-11-03 | Version: 2.0 | Contributors: Compitum Team*