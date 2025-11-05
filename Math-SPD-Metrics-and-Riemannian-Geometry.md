# SPD Metrics and Riemannian Geometry: Warped Distances on Manifolds

> **Quick-Scan Infobox**  
> | Aspect | Details |  
> |--------|---------|  
> | **Target User** | Educators curating spatial reasoning, developers fitting embeddings; linear algebra basics assumed. |  
> | **Core Goal** | Unravel how SPD matrices redefine "nearness" via whitening and low-rank—stable geometry for bounded queries. |  
> | **Time to First Fit** | 5 mins: Cholesky a toy M, compute d_M(x,y) <1 for "close." |  
> | **Key Analogy** | Like a rubber sheet map: SPD stretches/shrinks regions—whitening flattens it for fair measures, low-rank keeps folds minimal. |  
> | **Compitum Tie** | `SymbolicManifoldMetric` in `metric.py`; drives distances, coherence. |  

---

## 🎯 Visual Overview: The SPD Pipeline

```mermaid
graph LR
    A["Raw Embeddings<br/>x, y ∈ ℝ^D"] --> B{"Build SPD<br/>Metric M"}
    B --> C["Low-Rank Factor<br/>L ∈ ℝ^(D×r)"]
    B --> D["Regularization<br/>δI"]
    C --> E["M = LL^T + δI"]
    D --> E
    E --> F["Cholesky<br/>W = chol(M)"]
    F --> G["Whitening<br/>z = W(x-y)"]
    G --> H["Distance<br/>d_M = ||z||₂"]
    
    style A fill:#e1f5ff
    style E fill:#fff4e1
    style H fill:#e1ffe1
    style B fill:#ffe1f5
```

---

## 🧭 Concept Map: How SPD Warps Space

```mermaid
mindmap
  root((SPD Metrics))
    Historical Roots
      Mahalanobis 1936
        Covariance scaling
      Riemann 1854
        Metric tensor
      Amari-Nagaoka 2000
        Info geometry
    Core Mathematics
      Positive Definite
        M = M^T
        v^T M v > 0
      Low-Rank
        M ≈ U_r Λ_r U_r^T
        Regularization
      Whitening
        z = W(x-y)
        Decouples axes
    Applications
      Distance Warping
        d_M(x,y)
      Manifold Learning
        Geodesics
      Coherence Bounds
        Trust regions
    Compitum Integration
      metric.py
      energy.py
      coherence.py
```

---

## Core Principles Layer (Technical Backbone)

SPD metrics induce task-aware geometries: An SPD matrix M ≻0 warps Euclidean space to \( d_M(x,y) = \sqrt{(x-y)^T M (x-y)} \), equivalent to standard norm after whitening \( z = W (x - y) \) where M = W^T W (Cholesky factor W). Low-rank r ≤ D (M ≈ U Λ U^T, Λ diag with r nonzeros) regularizes for stability—fewer params curb overfitting in high-D embeddings.

### 📊 The Geometry Pipeline

```mermaid
sequenceDiagram
    participant Raw as Raw Space ℝ^D
    participant SPD as SPD Metric M
    participant White as Whitened Space
    participant Dist as Distance Measure
    
    Raw->>SPD: Input vectors x, y
    Note over SPD: M = LL^T + δI<br/>(Low-rank + jitter)
    SPD->>White: W = cholesky(M)
    White->>White: z = W(x-y)
    White->>Dist: d_M = ||z||₂
    Dist-->>Raw: Warped distance
    
    Note over Raw,Dist: Adaptive geometry preserves<br/>task-relevant structure
```

### Historical Timeline

```mermaid
timeline
    title Evolution of SPD Metrics & Riemannian Geometry
    1854 : Riemann's "Über die Hypothesen"
         : Foundational metric tensor theory
    1936 : Mahalanobis Distance
         : Covariance-aware scaling for anthropometrics
    1940s-90s : Rao & Amari
              : Fisher information geometry
    2000 : Amari-Nagaoka Book
         : "Methods of Information Geometry"
    2007 : Bhatia's SPD Text
         : Eigenvalue/projection theory
    2013 : Bonnabel Survey
         : Riemannian SGD optimization
    2024+ : Compitum Implementation
          : Bounded trust-region updates
```

### Key Mathematical Results

- **Historical Anchor**: Mahalanobis dist for anthropometrics; Riemann's "Über die Hypothesen" foundational for GR; Amari-Nagaoka (2000) info geom on SPD cones; Bhatia (2007) SPD eigenvalues/projections. Bonnabel (2013) optimized on matrix manifolds via Riem SGD.  

- **Key Result**: Log-Euclidean mean for SPD avgs: log M = (1/n) ∑ log M_i, exp back—affine-invariant. Low-rank: Trace(M) ≤ r λ_max bounds energy; geodesics shorten O(r D). In quadratic spaces, whitening decouples for isotropic KDE.  

- **In Practice**: `metric.py`'s `SymbolicManifoldMetric`: Builds M = L L^T + δ I (L low-rank); Cholesky for W in distances (`energy.py`); feeds boundary/coherence (`boundary.py`, `coherence.py`).

*Why SPD/Riemannian?* Embeddings aren't flat—metrics bound observers to relevant manifolds, emergent patterns from warped proximities without rigid grids.

---

## 🔬 Math Dive: Low-Rank Whitening Distance

### The Core Transformation

```mermaid
graph TD
    A["Start: x, y ∈ ℝ^D"] --> B["Learn Low-Rank L"]
    B --> C["Build M = LL^T + δI"]
    C --> D{"Is M well-conditioned?"}
    D -->|"No: cond > 1e10"| E["Increase δ"]
    E --> C
    D -->|Yes| F["Compute W = cholesky M"]
    F --> G["Whiten: z = W(x - y)"]
    G --> H["Distance: d = ||z||₂"]
    
    style A fill:#e1f5ff
    style C fill:#fff4e1
    style H fill:#e1ffe1
    style D fill:#ffe1e1
```

### Mathematical Formulation

\[
M = L L^T + \delta I, \quad d_M(x,y) = \|W (x - y)\|_2, \quad W = \text{cholesky}(M)
\]

Low-rank eigendecomposition: U, Λ = eig(M), keep top-r, reconstruct.

### Implementation Reference

```python
# From src/compitum/metric.py (Snippet)
import numpy as np
from scipy.linalg import cholesky, eigh

class SymbolicManifoldMetric:
    def __init__(self, L: np.ndarray, delta: float = 1e-3):
        self.L = L  # Low-rank factor (D x r)
        self.delta = delta
        self.M = self.L @ self.L.T + delta * np.eye(L.shape[0])
    
    def distance(self, x: np.ndarray, y: np.ndarray) -> float:
        # Cholesky whitening
        W = cholesky(self.M, lower=False)
        diff = x - y
        return np.sqrt(diff.T @ (W.T @ W @ diff))
    
    def low_rank_fit(self, X: np.ndarray, r: int = 4) -> np.ndarray:
        # Eig trunc: Learn L from data cov
        C = np.cov(X.T)
        vals, vecs = eigh(C)
        top_r = np.argsort(vals)[-r:][::-1]
        return vecs[:, top_r] @ np.diag(np.sqrt(vals[top_r]))

# Example: Embed and Measure
L = np.random.randn(35, 4)  # D=35, r=4
met = SymbolicManifoldMetric(L)
x, y = np.random.randn(2, 35), np.random.randn(2, 35) + 0.1
print(met.distance(x, y))  # Warped ~0.5 vs. Euclidean 0.3
```

**Pro Tip:** Jitter δ=1e-3 for cond(M)<1e6; refit L every stride=8 via Riemannian retract.

---

## 🎓 Approachable Layer (Relatable Hooks for Educators)

SPD metrics are the "personalized protractor" for idea spaces: Stretch along history timelines, shrink on math axes—whitening evens the field so no direction dominates. In Compitum, low-rank keeps it lightweight, like sketching a map with key folds only.

### 🗺️ The Rubber Sheet Analogy

```mermaid
graph LR
    subgraph Euclidean["Euclidean Space (Flat)"]
        A1[Point A] -.->|distance d| B1[Point B]
    end
    
    subgraph SPD["SPD Warped Space"]
        A2[Point A] ==>|d_M < d<br/>stretched| B2[Point B]
        A2 -.->|d_M > d<br/>compressed| C2[Point C]
    end
    
    style Euclidean fill:#e1f5ff
    style SPD fill:#ffe1f5
```

### Teaching Applications

```mermaid
flowchart TD
    A[Student Essay Embeddings] --> B[Fit SPD Metric M]
    B --> C{Compute d_M for pairs}
    C --> D[High d_M]
    C --> E[Low d_M]
    D --> F[Flag: Off-theme outliers]
    E --> G[Cluster: Coherent themes]
    
    F --> H[Intervention:<br/>Review guidance]
    G --> I[Validation:<br/>Strong understanding]
    
    style A fill:#e1f5ff
    style F fill:#ffe1e1
    style G fill:#e1ffe1
```

- **Classroom Tie-In**: Fit M on essay embeddings—high d_M flags off-theme outliers; discuss "geometry tearing" as rushed rewrites.
- **Analogy Echo**: Low-rank as economy packing: Essentials (r=4) fit the bag, jitter δ the safety strap—stable without bulk.
- **Common Hurdle**: Singularity scares? Always +δI—test cond(M) <1e12 pre-fit.

---

## 📚 Quick-Reference Toolkit (SPD Essentials)

| Element | Definition | Key Property | Interpretation | Compitum Field |  
|---------|------------|--------------|----------------|----------------|  
| **SPD Matrix** | M = M^T, v^T M v >0 ∀v≠0 | Positive eigenvalues | Valid inner product | `M = L L^T + δ I` |  
| **Mahalanobis Dist** | \( d_M = \sqrt{(x-y)^T M (x-y)} \) | Cov-aware scaling | Task "nearness" | `energy.distance` |  
| **Whitening** | z = W (x-y), W=chol(M) | Decouples axes | Isotropic measure | Pre-coherence transform |  
| **Low-Rank Approx** | M ≈ U_r Λ_r U_r^T, r≤D | Param reduction | Regularized fit | `rank=4` default |  
| **Riemannian Geodesic** | Shortest path under M(x) | Varying metric | Manifold navigation | Update paths in refits |  

---

## ⚠️ Gotchas & Debugging

```mermaid
graph TD
    A{Problem Detected} --> B[Geometry Tear]
    A --> C[Ill-Conditioned M]
    A --> D[Raw Space Bias]
    A --> E[High-D Slowdown]
    
    B --> B1[Symptom: cond M > 1e10]
    B1 --> B2[Fix: SRMF bound ΔL < r_t]
    B2 --> B3[Analogy: Tape torn map slowly]
    
    C --> C1[Symptom: Eigenvalues near 0]
    C1 --> C2[Fix: δ=1e-3 min, norm L<10]
    C2 --> C3[Analogy: Shim wobbly table]
    
    D --> D1[Symptom: Skewed KDE]
    D1 --> D2[Fix: Always whiten z=M^-1/2 x]
    D2 --> D3[Analogy: Straighten curved ruler]
    
    E --> E1[Symptom: O D^3 slowness]
    E1 --> E2[Fix: r=4 cap, PCA pre-slice]
    E2 --> E3[Analogy: Pack suitcase light]
    
    style B fill:#ffe1e1
    style C fill:#ffe1e1
    style D fill:#ffe1e1
    style E fill:#ffe1e1
    style B3 fill:#e1ffe1
    style C3 fill:#e1ffe1
    style D3 fill:#e1ffe1
    style E3 fill:#e1ffe1
```

### Detailed Gotcha Reference

| Issue | Symptom | Fix | Analogy |  
|-------|---------|-----|---------|  
| **Geometry Tear** | Cond(M) >1e10 post-update | SRMF bound ΔL < r_t | Ripped map—tape the seams slow |  
| **Ill-Cond Jumps** | Eig near-zero | δ=1e-3 min; norm L<10 | Wobbly table—shim the legs |  
| **Raw-Space Bias** | Skewed KDE | Always whiten z=M^{-1/2}x | Curved ruler on straight edge—straighten first |  
| **High-D Curse** | Fit O(D^3) slow | r=4 cap; PCA pre-slice | Overstuffed suitcase—pack light |  

---

## 🔄 Integration Flow in Compitum

```mermaid
graph TB
    subgraph "Core Modules"
        M[metric.py<br/>SymbolicManifoldMetric]
        E[energy.py<br/>Distance Computation]
        B[boundary.py<br/>Trust Regions]
        C[coherence.py<br/>Manifold Coherence]
    end
    
    subgraph "Data Flow"
        D1[Input: Embeddings x, y]
        D2[Build: M = LL^T + δI]
        D3[Compute: d_M]
        D4[Check: Bounds]
        D5[Update: SRMF]
    end
    
    D1 --> M
    M --> D2
    D2 --> E
    E --> D3
    D3 --> B
    B --> D4
    D4 --> C
    C --> D5
    D5 -.->|Refit L| M
    
    style M fill:#fff4e1
    style E fill:#e1f5ff
    style B fill:#ffe1f5
    style C fill:#e1ffe1
```

---

## 🚀 Next Steps: Your Loop

```mermaid
journey
    title Your SPD Learning Journey
    section Getting Started
      Read Quick-Scan: 5: You
      Understand Analogy: 4: You
    section Hands-On
      Fit Toy Metric: 3: You, Code
      Vary Rank r: 4: You, Code
      Plot d_M vs Euclidean: 5: You, Code
    section Advanced
      Implement Custom L: 3: You, Code
      Test Coherence Boost: 4: You, Code
      Contribute PR: 5: You, Community
```

### Action Items

1. **Fit a Metric**: Toy embeds in [[Cookbook]]; vary r, plot d_M vs. Euclidean
2. **Warp a Distance**: Route with custom L—coherence boost?
3. **Extend**: Riemannian mean for batch M avgs; PR to `metric.py`

---

## 📖 References & Further Reading

```mermaid
mindmap
  root((Resources))
    Foundational Papers
      Mahalanobis 1936
      Riemann 1854
      Amari-Nagaoka 2000
    Textbooks
      Bhatia 2007<br/>Positive Definite Matrices
      Amari-Nagaoka<br/>Info Geometry
    Compitum Docs
      Design-Notes
      Output-Format
      Glossary
      Cookbook
    Surveys
      Bonnabel 2013<br/>Riemannian Optimization
```

**See also:**
- [[Design-Notes]] for geometry rationale
- [[Output-Format]] for dist schema
- [[Glossary]] for "whitening"
- [Compitum GitHub Repository](https://github.com/PaulTiffany/compitum)

---

## 💡 Quick Tips

> **🎯 First-Time User?** Start with the Visual Overview flowchart, then jump to the Approachable Layer for analogies before diving into code.

> **⚡ Performance Tip:** Keep rank r=4 for dimensions D>50. Use PCA pre-projection if D>100.

> **🔍 Debugging?** Check the Gotchas flowchart first—90% of issues are ill-conditioning or missing whitening.

> **🧪 Experimenting?** The Rubber Sheet Analogy section links mental models to mathematical operations—use it to build intuition.

---

*Last Updated: 2025 | [Contribute on GitHub](https://github.com/PaulTiffany/compitum) | Built with ♾️ for adaptive learning systems*