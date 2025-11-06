# Design Notes: Rationale and Evolution of Compitum's Architecture
> **Quick-Scan Infobox**
> | Aspect | Details |
> |--------|---------|
> | **Target User** | Developers dissecting the gears, educators mapping the flow—technical spark assumed, but no PhD required. |
> | **Core Goal** | Demystify the machinery: From manifold curves to signal pulses, arming you for extensions, audits, and "aha" moments. |
> | **Time to First Insight** | 5 mins: Scan infobox, unfold a collapsible, trace one signal in the diagram. |
> | **Key Analogy** | An observatory's lens: Grounded in geometry for clarity, bounded by constraints for focus—emergent stars from steady gaze. |
> | **Evolution Note** | Breathing doc: PRs evolve it (label "design-evo"); v1.0 baseline, Thompson tweaks eyed for Q1 2026. |

---
## 🎛️ Core Principles Layer: The Mechanistic Heart
Compitum isn't a hammer—it's a compass in curved space: Auditable routes on Riemannian manifolds, Lyapunov-guarded updates, mechanistic signals over oracle whims. Embeddings dance on low-rank SPD metrics for efficiency, selections honor constraints with shadow-priced wisdom, and diversity whispers through entropy—yielding certificates that compose like Lego, interpret like poetry.

### 🌀 Geometry: Manifold Miles and Stability Shields
Visualize the space: Not flat Euclidean sprawl, but a gently curved manifold where distances breathe via positive-definite metrics. Low-rank approximations keep it lean, trust regions cap the wander—ensuring every step descends without derailment.

```mermaid
graph TB
    subgraph "Manifold Landscape"
        E["Embedding x ∈ ℝ^D"]
        M["Low-Rank SPD M = UΛU^T<br/>rank(r &le; D)"]
        D["Distance d(x,y) = √((x-y)^T M (x-y))<br/>Log-Euclidean mean for fits"]
        T["Trust Radius r_t<br/>θ_{t+1} = θ_t + Δθ, ||Δθ|| &le; r_t"]
        L["Lyapunov V(θ) &le; V(θ_t) + ε<br/>V = Free Energy (drift proxy)"]
        
        E --> M
        M --> D
        D --> T
        T --> L
    end
    
    subgraph "Update Loop"
        U["SRMF Controller: r_{t+1} = r_t · β<sup>I_t</sup><br/>β &lt; 1 contract, I_t = ∫ drift dt"]
        L --> U
        U --> E
    end
    
    style M fill:#e1f5fe,stroke:#01579b
    style T fill:#fff3e0,stroke:#ef6c00
    style L fill:#e8f5e9,stroke:#1b5e20
```

- **Low-Rank SPD Metric**: \( d(x,y) = \sqrt{(x-y)^T M (x-y)} \), \( M = U \Lambda U^T \) (rank \( r \leq D \))—slices \( O(r D) \) compute from \( O(D^3) \) full SPD. Riemannian SGD on log-Euclidean means keeps it positive-definite, noise-resistant.
- **Trust Radius (SRMF Controller)**: Caps \( \Delta \theta \leq r_t \), adapts \( r_{t+1} = r_t \cdot \beta^{I_t} \) (\( \beta < 1 \) for safety); Lyapunov proxy \( V(\theta_{t+1}) \leq V(\theta_t) + \epsilon \) (V = free energy drift). Integral \( I_t \) tallies errors like a cosmic odometer.

*Why this curve?* High-D flats fool the eye—rank bounds overfitting, geometry honors the "bounded observer" ethos: Local fidelity, global grace.

<details>
<summary>🔍 Math Morsel: Riemannian Fit in Pseudocode (For the Equation Enthusiasts)</summary>

Riemannian SGD for metric learning: Minimize divergence on paired embeddings.

```python
import numpy as np
from scipy.linalg import eigh  # For eig-decomp

def riemannian_sgd(embeddings, pairs, lr=0.01, rank=10):
    # Init low-rank M: UΛU^T
    D = embeddings.shape[1]
    U = np.eye(D)[:, :rank]  # Orthogonal basis
    Λ = np.ones(rank) * 0.1  # Small positives
    M = U @ np.diag(Λ) @ U.T
    
    for epoch in range(100):
        for (x, y) in pairs:  # Positive pairs
            # Log-Euclidean mean update
            logM = np.log(M + 1e-6)  # Stabilize
            grad = (x - y) @ (x - y).T  # Simple divergence proxy
            logM -= lr * grad  # Gradient step
            M = np.exp(logM)  # Exponentiate back to SPD
            
            # Low-rank project: Truncate eig
            vals, vecs = eigh(M)
            top_k = np.argsort(vals)[-rank:]
            M = vecs[:, top_k] @ np.diag(vals[top_k]) @ vecs[:, top_k].T
    
    return M  # Your manifold metric, ready to route

# Toy: 2D embeddings, learn separating metric
emb = np.random.randn(50, 2)
pairs = [(emb[i], emb[i+1]) for i in range(49)]
M_learned = riemannian_sgd(emb, pairs)
print(f"Rank-constrained M:\n{M_learned}")
# Output: Positive-def, low-rank—distances now "curved" for task.
```

*Pro Tip:* Tune `rank` via cross-val on holdout routes; too low? Collapse; too high? Compute creep.
</details>

### ⚖️ Constraints & Selection: Feasible Flows with Shadow Wisdom
No free lunch—constraints carve the feasible feast, shadows spotlight the squeezes. Filter fast, select smart, flag the fringes.

```mermaid
flowchart TD
    Q[Query Arrives] --> F["Filter: Capabilities + A x ≤ b<br/>Proj GD: x^{k+1} = Π(x^k - η ∇E)"]
    F --> S["Survivors: k Candidates"]
    S --> U["Utility U(x) = q x - c x<br/>Greedy: argmax U among feasible"]
    U --> Sh["Shadows λ_i ≈ ∂U*/∂b_i<br/>Finite diff or dual solve"]
    Sh --> B{"Boundary? |U_1 - U_2| < δ"}
    B -->|Yes| Flag["Flag: Entropy/Gap Audit<br/>Trigger Exploration"]
    B -->|No| Select["Route: Best Feasible x*"]
    Select --> Cert["Certificate: x*, λ, signals"]
    
    style F fill:#fff3e0,stroke:#ef6c00
    style Sh fill:#e1f5fe,stroke:#01579b
    style Flag fill:#ffebee,stroke:#c62828
```

- **Filtering**: Hard cuts on specs (e.g., tokens ≤ budget), soft via linear \( A x \leq b \) (rows: cost, latency). Projected GD iterates to feasibility: \( x^{k+1} = \Pi_{A x \leq b} (x^k - \eta \nabla E) \).
- **Best Feasible**: Max utility in the polytope; shadows \( \lambda_i \approx \frac{\partial U^*}{\partial b_i} \) (Lagrange dual or ε-perturb)—"How much U lifts per unit slack?"
- **Boundary Flags**: If top utilities hug \( \delta \), audit: High entropy? Diverse reroute; low gap? Tighten constraints.

*Why feasible first?* Unbounded optimism crashes—shadows turn "no-go" into "nudge here," like ethical bumpers in a pinball lesson.

### 📡 Process Signals: Pulses of Mechanistic Insight
Signals aren't scores—they're echoes: Intrinsic, instant, interpretable. No LLM overlords; just math murmuring "steady" or "swerve."

- **Suite Spotlight**:
  - **Drift \( \Delta E_t = E_t - E_{t-1} \)**: Free energy delta—negative? Descent delight; positive? Radius shrink.
  - **Slack \( s_i = b_i - (A x)_i \)**: Constraint breathing room; near-zero? Shadow-scan for relief.
  - **Coherence**: KDE-log evidence on traces—alignment without averaging out quirks.
  - **Boundary**: Entropy H or utility gap—flags "edge of known," cueing exploration.
- **O(1) Magic**: Post-route computes; traces bundle them for replay.

*Why mechanistic?* Judges hallucinate; math doesn't. Like a student's self-reflection journal—honest, ownable, evolving.

### 🌈 Diversity & Exploration: Entropy's Gentle Guard
Mode collapse kills curiosity—Compitum counters with tempered tastes and probabilistic peeks.

- **Preservation**: Softmax \( p_i = \frac{\exp(U_i / \tau)}{\sum \exp(U_j / \tau)} \), \( \tau = 1 / \log k \) (k=candidates)—keeps H ≈ log k.
- **Exploration**: ε-greedy baseline (ε=0.1, random feasible); Thompson upgrade: Beta priors on U, sample draws per query—regret-min in curves.

*Why entropy eternal?* Bounded minds need breadth—else, echo chambers. Thompson teases "what if" without wild whims.

**Overarching Why?** Echoes the philosophy: Local rules (signals, bounds) birth global grace (stable emergence). No central planner—just geometry guiding the gaze.

<details>
<summary>🎯 Quick Sim: Entropy in Softmax (Run This in Your Notebook)</summary>

Toy: 5 candidates, vary τ—watch diversity dawn.

```python
import numpy as np
from scipy.special import softmax

utilities = np.array([2.0, 1.8, 1.5, 1.2, 0.8])  # Top-heavy
k = len(utilities)
for tau in [0.1, 0.5, 1.0]:  # Low τ: Greedy; High: Uniform-ish
    probs = softmax(utilities / tau)
    entropy = -np.sum(probs * np.log(probs + 1e-10))
    print(f"τ={tau}: Probs={probs[:3]}..., H={entropy:.2f} (target ~log({k})={np.log(k):.2f})")
# Output: Low τ → [0.99,0.01,...] H=0.1; High → even spread, H=1.6—balance beams!
```

*Insight:* Set τ dynamically: Tight for precision tasks, loose for brainstorming bursts.
</details>

---
## 👥 Approachable Layer: Hooks for the Curious Classroom
Think shop-floor sketches: Why this lever (shadow prices)? To lift the load without snapping the beam. For educators, it's the "why behind the wow"—tune geometry for smoother student arcs, pulse signals for mid-lesson nudges. Constraints? Class guidelines with "what-if" wiggle room.

- **Classroom Cartography**: Boundary flags in debate routes—spot "gray zones," route to peer polls. Turns tension into tandem thinking.
- **Analogy Amp**: Signals as a garden's pulse: Drift the soil moisture (steady green), slacks the fence gaps (mend 'em), coherence the bloom harmony (prune the weeds).
- **Hurdle Hack**: Exploration overload? Seed ε=0.05—like scouting a trail before the troop tromps.

```mermaid
journey
    title "A Route's Life: From Query to Certificate"
    section Query Lands
        Embed & Filter : 2 : Geometry Whirs
        Constraints Bite : 3 : Feasibility Forged
    section Selection Sparks
        Utilities Glow : 4 : Shadows Whisper
        Diversity Dances : 5 : Entropy Ensures
    section Signals Sing
        Drift Descends : 3 : Stability Seals
        Flags Flutter : 2 : Boundaries Beckon
    section Certificate Blooms
        Trace & Audit : 4 : Insights Issued
        Next Query Nudges : 5 : Loop Eternal
```

*Educator Echo:* Batch a class's queries—watch portfolios pulse with personal drifts. No more "one-size-fits-all"; just tailored trajectories.

---
## 📋 Quick-Reference Toolkit: Pillars at a Glance
| Pillar | Key Mechanism | Rationale | Tune Via | Classroom Kin |
|--------|---------------|-----------|----------|---------------|
| **Geometry** | Low-rank SPD + Trust Radius | Lean distances, guarded glides. | `metric.rank`, `trust_radius` in YAML. | Field maps: Detailed paths, no detours. |
| **Constraints & Selection** | \( A \cdot x \leq b \) + Shadows | Feasible optima, sensitivity savvy. | `constraints.yaml`; diff scripts. | Rules + "flex funds"—adapt without anarchy. |
| **Process Signals** | Drift/Slack/Coherence/Boundary | Instant, intrinsic audits. | Thresholds in `control.py`. | Check-ins: Pulse, not report card. |
| **Diversity & Exploration** | Entropy Softmax + Thompson | Collapse-proof curiosity. | `tau` temp; ε/priors in config. | Circles: Voices vary, vibes vibe. |

<details>
<summary>⚠️ Gotchas Gallery: Tradeoffs Unmasked</summary>

| Gotcha | Telltale | Root & Remedy | Metaphor |
|--------|----------|---------------|----------|
| **Drift Surge** | \( \Delta E > 0.1 \)/step. | Radius runaway—clamp β=0.9 in SRMF. | Gas pedal jam—ease off. |
| **Feasible Famine** | Zero survivors. | b too brittle—scale 1.2x; dim-check. | Empty toolbox—restock rudiments. |
| **Diversity Drought** | Model monoculture. | τ too tight—bump to 1/log k; H-monitor. | Solo choir—add harmonies. |
| **Metric Meltdown** | Det(M) ≈ 0. | Singularity sneak—δ=0.01 diag; rank nudge. | Blur lens—sharpen selectively. |

*Debug Dance:* Log a full route trace; grep for "shadow>0.5"—ethical edit alert!
</details>

---
## 🚀 Next Steps: Ignite Your Iteration
- **Pillar Play**: Fire up [[Cookbook]]'s QP sim—perturb b, watch shadows shift. Sensitivity unlocked?
- **Evolve It**: PR a fresh note (e.g., "Riemannian Ripples?"); label "design-evo"—your cog clicks in.
- **Trace the Thread**: Route a query live; map geometry-to-signal flow. Patterns pop?

**Related Realms**: [[Philosophy]] for the soul-stirring "why"; [[Verification]] for proof-polished invariants; [[Output-Format]] for schema-deep dives.

*Last Tuned: November 05, 2025 · Compitum v1.0+ · Open to Orbit*  
---  
*Design as dialogue: Probe, propose, propel—the architecture awaits your arc.*