# Examples: Learning by Doing

> **Quick-Scan Infobox**  
> | Aspect | Details |  
> |--------|---------|  
> | **Target User** | Engineers verifying components, researchers examining decisions, educators adapting for lessonsâ€”basic Python and terminal use assumed. |  
> | **Core Goal** | Provide complete, runnable scripts that demonstrate routing, inspection, and adjustment, with outputs that reveal system reasoning. |  
> | **Time to First Insight** | 10 minutes: Install, run one script, review the certificate. |  
> | **Key Analogy** | A set of prepared materials: Each script invites direct use, shows immediate results, and supports repeated trials for clearer understanding. |  
> | **Known Limitation** | Scripts use synthetic or sample data; real prompts may need config tweaks for optimal signals. |  

---

## The Prepared Environment

Effective learning starts with materials that are ready and self-correcting. These examples follow that approach: Each one runs independently, produces observable outputs, and includes checks for common issues. Use them to trace a route, inspect a decision, or test a conceptâ€”then adjust based on what the signals show.

This structure draws from established methods where feedback comes from the activity itself, allowing steady progress without external prompts.

---

## Installation: Setting Up Your Space

Set up a virtual environment to isolate dependencies.

*Expected Output*:  
```
Successfully installed compitum-0.1.0 ... (list of packages)
```

On Windows (PowerShell): Replace `source .venv/bin/activate` with `.venv\Scripts\Activate.ps1`.

Verify: `compitum --version` should show the installed version, such as "0.1.0".

**Limitation**: Requires Python 3.9+; if pip fails, update with `pip install --upgrade pip`.

---

## Example Categories

Examples Overview

```mermaid
graph TD
  A[Examples]
  A --> Q[Quickstart]
  A --> C[Certificate Card]
  A --> G[Geometry Check]
  A --> P[Pedagogy Demo]
  A --> B[Batch Routing]
  A --> E[Explain Saved Certs]
  A --> R[Bridge Code/Docs]
```
Caption: Example categories with a single index node. Alt text: Nodes for Quickstart, Card, Geometry, Pedagogy, Batch, Explain, Bridge.

Index (jump to rendered sections)
- Quickstart: demo_route → Example: demo_route
- Certificate card → Example: certificate_card
- Geometry sanity check → Example: synth_bench
- Pedagogy demo → Example: pedagogy_control_of_error
- Batch routing → Example: batch_route_demo
- Explain saved certificates → Example: explain_certificate_file
- Bridge (code↔docs sync) → Example: bridge_demo

### Quickstart: Your First Route

<!-- NOTEBOOK: -->
Rendered notebook will be embedded by CI.
<!-- NOTEBOOK: -->

**Script**: `examples/demo_route.py`  
**Time**: 30 seconds  
**Concept**: Full routing process, from prompt to certificate.

Run this to process a prompt and view the decision.

*Expected Output*:  
*Note: Values vary slightly with seed; negative drift confirms descent.*

Without `--trace`:  
*Expected Output*:  
```
Selected: thinking (utility=0.82)
```

This output provides direct feedback: Check slack values for feasibility, shadow prices for constraint impacts, and entropy for decision confidence. If entropy is low (<1.0), the choice was narrowâ€”consider relaxing bounds.

#### Interpreting the Output (Quickstart)
- Utility: values around 0.7–0.9 typically indicate a confident choice. <0.6 suggests constraints are tight or the prompt is off‑manifold.
- Boundary gap: >0.15 indicates clear separation between models; <0.05 suggests ambiguity. See [[Math-Boundary-Gap-and-Entropy]].
- Shadow prices: near 0 → constraints are not binding; >0.5 → the constraint is limiting utility. See [[Math-Constraints-Duality-and-Shadow-Prices]].
- Drift signal: negative and small magnitude indicates stability across iterations.
- Investigate when: low utility despite feasibility; multiple high shadow prices; ambiguous boundary.

### Certificate Cards: Human-Readable Summaries

<!-- NOTEBOOK: -->
Rendered notebook will be embedded by CI.
<!-- NOTEBOOK: -->

**Script**: `examples/certificate_card.py`  
**Time**: 1 minute  
**Concept**: Format certificate details for quick review.

*Expected Output*:  
```markdown
# Certificate Summary
- Model: thinking
- Utility: 0.8234
- Components:
  - quality: +0.65
  - coherence: +0.12
  - diversity: +0.92
- Boundary: gap=0.15 entropy=1.42 (confident)
- Feasible: True
- Shadow prices: latency=0.08 cost=0.12 (low impact)
- Trust radius: 1.2
```

This view highlights key signals: Positive coherence shows alignment with prior traces; low shadow prices indicate room for adjustments. Use it to discuss decisions without parsing JSON.

**Limitation**: Assumes a single certificate; for batches, chain with batch scripts.

#### Interpreting the Output (Certificate Card)
- Utility magnitude: 0.5–0.9 is typical; sustained <0.6 suggests either tight bounds or metric miscalibration.
- Boundary gap and entropy: gap>0.15 with moderate entropy implies a clear decision; small gap with high entropy implies uncertainty. See [[Math-Boundary-Gap-and-Entropy]].
- Shadow prices: focus on the largest components; values >0.5 identify the strongest bottlenecks. See [[Math-Constraints-Duality-and-Shadow-Prices]].
- When to dig deeper: ambiguous boundary, multiple high shadow prices, or low utility with feasibility.

### Geometry Sanity Check: Does Distance Mean Anything?

<!-- NOTEBOOK: -->
Rendered notebook will be embedded by CI.
<!-- NOTEBOOK: -->

**Script**: `examples/synth_bench.py`  
**Time**: 2 minutes  
**Concept**: Test if the SPD metric distinguishes prompt types.

*Expected Output*:  
*Note: Differences >0.5 suggest separation; rerun with `--seed 42` for consistency.*

This measures average distances in synthetic clusters (math vs. code prompts). If gaps are small, the metric may need retrainingâ€”check rank parameter.

```mermaid
graph TB
    E["Embed prompts<br/>x âˆˆ â„^D"]
    M["Apply SPD M<br/>d(x,y) = âˆš((x-y)^T M (x-y))"]
    C1["Math cluster center"]
    C2["Code cluster center"]
    D1["Dist to C1<br/>avg=2.34"]
    D2["Dist to C2<br/>avg=2.41"]
    E --> M
    M --> C1
    M --> C2
    C1 --> D1
    C2 --> D2
    style M fill:#e3f2fd,stroke:#01579b
    style D1 fill:#e8f5e9,stroke:#1b5e20
    style D2 fill:#fff3e0,stroke:#ef6c00
```
*Caption: Flow from embedding to cluster distances, verifying metric utility. Alt text: Diagram with embedding, metric application, centers, and distance calculations (8 nodes).*

---

#### Interpreting the Output (Geometry Check)
- Mean distances: larger separation between clusters (e.g., >0.5) indicates the SPD metric distinguishes prompt families. See [[Math-SPD-Metrics-and-Riemannian-Geometry]].
- Sensitivity: if separation is small, adjust metric rank or retrain; fix seeds for reproducibility when comparing runs.
- Expect minor variance run‑to‑run; large swings suggest insufficient samples.

### Pedagogy Demo: Practice Improves Evidence

<!-- NOTEBOOK: -->
Rendered notebook will be embedded by CI.
<!-- NOTEBOOK: -->

**Script**: `examples/pedagogy_control_of_error.py`  
**Time**: 3 minutes  
**Concept**: Show how repeated use strengthens coherence.

*Expected Output*:  
```
Before practice:
Decision: thinking Utility=0.72
Components: distance=-0.15 coherence=0.08
After practice:
Decision: thinking Utility=0.79
Components: distance=-0.15 coherence=0.21
Changes: Î”coherence=+0.13, Î”utility=+0.07
```

The script routes once, simulates 200 nearby runs (building trace history), then routes again. Coherence rises as the system recognizes patterns from "practice."

It also tests constraints: A US-region prompt succeeds; a JP-region one fails, showing slack= -0.05 and shadow price=0.45 for location bound.

This demonstrates bounded improvement: Signals guide refinement without unbounded search.

**Montessori Parallel**: As with cylinder blocks, initial mismatches (low coherence) prompt adjustments; success in similar tasks builds reliable form recognition, fostering independence.



#### Interpreting the Output (Pedagogy)
- Coherence: should increase with practice; rising coherence indicates the router recognizes recurrent structure in nearby prompts. See [[Math-Kernel-Density-and-Coherence]].
- Distance component: relatively stable; large changes suggest prompts moved off the trained manifold.
- Constraint slack: negative slack pinpoints the limiting bound; pair with shadow prices to decide whether to relax or collect more data. See [[Math-Constraints-Duality-and-Shadow-Prices]].
- When to investigate: coherence stagnant after many trials, repeated negative slack on the same constraint, or drift increasing across iterations.

### Batch Routing: Process Multiple Queries Efficiently

<!-- NOTEBOOK: -->
Rendered notebook will be embedded by CI.
<!-- NOTEBOOK: -->

**Script**: `examples/batch_route_demo.py`  
**Time**: 1 minute  
**Concept**: Handle groups of prompts at once.

*Expected Output*:  

Use for logs or benchmarks. Outputs list decisions; aggregate utilities to spot trends (e.g., average gap <0.1 indicates stable choices).



#### Interpreting the Output (Batch)
- Aggregates: track mean/median utility and boundary gap; narrow gaps and low utility across the batch suggest overly tight global bounds.
- Spread: large variance across prompts indicates heterogeneous difficulty; segment by prompt family to diagnose.
- Throughput vs stability: if timing improves but drift grows, consider larger trust regions or refreshed metric calibration.
- Actionables: focus on prompts with high shadow prices; they identify constraints that most reduce utility.

### Explain Saved Certificates

<!-- NOTEBOOK: -->
Rendered notebook will be embedded by CI.
<!-- NOTEBOOK: -->

**Script**: `examples/explain_certificate_file.py`  
**Time**: 30 seconds  
**Concept**: Review stored JSON/JSONL files.

*Expected Output*: Markdown cards for each entry, like the single-card example above.



#### Interpreting the Output (Explain)
- Repeated bottlenecks: constraints with high shadow prices across many certificates warrant policy or bound review.
- Ambiguity: clusters of small boundary gaps flag decision uncertainty; consider additional data or temperature adjustments. See [[Math-Boundary-Gap-and-Entropy]].
- Trend lines: track utility and drift over time; monotone improvements signal effective iteration, regressions suggest configuration drift.
- Triage: sort by (feasible=False) first, then by max shadow price, then by lowest utility.

### Bridge Demo: Code-Documentation Sync

<!-- NOTEBOOK: -->
Rendered notebook will be embedded by CI.
<!-- NOTEBOOK: -->

**Files**: `examples/bridge_demo.py`, `examples/bridge_demo.tex`  
**Time**: 2 minutes  
**Concept**: Ensure code aligns with documentation.

Run `python examples/bridge_demo.py` to extract spans and compare with LaTeX. Outputs confirm matches, e.g., "BRIDGEBLOCK router_init: 12 lines synced."

This internal check maintains consistencyâ€”useful for auditing changes.



#### Interpreting the Output (Bridge)
- Match counts: larger matched spans imply documentation and code are aligned; missing or short matches indicate stale docs.
- Drift in spans: frequent changes to the same region suggest unstable interfaces; consider refactoring or codifying examples.
- Use in reviews: treat mismatches as actionable diffs between intended behavior (docs) and implementation.

---

## Troubleshooting

### CLI Not Found
*Expected*: Python path in .venv; package details.

### Import Errors
*Expected*: Reinstall message with packages.

### Determinism Issues
*Expected*: Consistent outputs across runs.

### Performance Timing
*Expected*: Stable timings; adjust for parallel overhead.

**Limitation**: Environment variables may not persist; set per session.

---

## Design Patterns in These Examples

1. **Complete Scripts**: Each runs end-to-end, no partial code.  
2. **Interpretable Outputs**: JSON for parsing, Markdown for review.  
3. **Visible Errors**: Failures show specific signals (e.g., slack <0).  
4. **Cumulative Improvement**: Demos build on traces, showing signal changes.

These patterns ensure feedback guides use: Adjust based on what's observed, then retry.

---

## What These Examples Teach Beyond Code

For educators: Outputs reveal reasoning layersâ€”use cards to discuss "why this model?" with students.  

For engineers: Scripts expose controls like trust radius; tweak and measure drift to tune stability.  

For researchers: Self-supervised checks (coherence, gaps) enable label-free evaluationâ€”extend with your data.

In each case, the materials provide their own checks: Run, observe, refine. This meets the user halfway, offering structure while inviting adaptation.

---

## Next Steps

- Run the quickstart: Process a prompt in 30 seconds.  
- Execute the pedagogy demo: Track coherence gains from practice.  
- Generate a certificate card: Summarize a decision.  
- Review [[Mathematics]]: Details on metrics and stability.  
- Extend in [[Getting Started]]: Customize for your workflow.  

---

## A Note on Reproducibility

Scripts accept `--seed` for fixed results. Tests use `HYPOTHESIS_PROFILE=ci`. This supports repeated trials: Consistent outputs build understanding, much like verifying a measurement multiple times.

*Last Tuned: November 08, 2025 Â· Compitum v1.0+ Â· Open to Contributions*



## Examples Tour Notebook






## Example: demo_route






## Example: certificate_card






## Example: synth_bench






## Example: pedagogy_control_of_error






## Example: batch_route_demo






## Example: explain_certificate_file






## Example: bridge_demo









