# Examples: Learning by Doing

> **Quick Scan**  
> **For**: Engineers, researchers, educators testing Compitum  
> **Time to first insight**: 10 minutes  
> **Prerequisites**: Python 3.9+, virtual environment basics  
> **What you'll learn**: How to run routing decisions, inspect certificates, and verify learning

---

## The Prepared Environment

Maria Montessori knew that children learn best when materials are organized, accessible, and invite exploration. Our examples follow the same principle: each script is self-contained, runnable, and demonstrates one core concept clearly.

No sprawling tutorials. No placeholder code. Just working demonstrations that close the learning loop.

---

## Installation: Setting Up Your Space

```bash
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
```

Windows users: Replace `source .venv/bin/activate` with `.venv\Scripts\activate` in PowerShell.

---

## Example Categories

### 🎯 Quickstart: Your First Route

**Script**: `examples/demo_route.py`  
**Time**: 30 seconds  
**Concept**: End-to-end routing with certificate output

The fastest way to see Compitum make a decision:

```bash
compitum route --prompt "Prove the harmonic series diverges." --trace
```

**What you'll see**: A JSON certificate containing the selected model, utility score, and diagnostic signals (constraints, boundary analysis, drift status).

**Without the `--trace` flag**: Only the model name and utility.

**The pedagogy**: Like the Pink Tower, the output immediately shows whether the system made a confident or ambiguous decision. No hidden state. No mystery.

---

### 📊 Certificate Cards: Human-Readable Summaries

**Script**: `examples/certificate_card.py`  
**Time**: 1 minute  
**Concept**: Convert raw certificates into scannable Markdown

```bash
python examples/certificate_card.py --prompt "Sketch a proof of AM-GM."
```

**Output**:
```markdown
# Certificate Card

- Model: `thinking`
- Utility: 0.8234
- Top components:
  - quality: +0.65
  - evidence: +0.12
  - distance: -0.03
- Boundary: gap=0.15 entropy=0.42 ambiguous=False
- Feasible: True
- Shadow prices: 0 non-zero
- Trust radius: 1.2
```

**Why this matters**: Raw JSON is for machines. Humans need structure. This card format mirrors how educators assess understanding—not just "right/wrong," but *why* and *how confident*.

---

### 📐 Geometry Sanity Check: Does Distance Mean Anything?

**Script**: `examples/synth_bench.py`  
**Time**: 2 minutes  
**Concept**: Verify that the SPD metric separates semantic clusters

```bash
python examples/synth_bench.py
```

**Expected output**:
```json
{"avg_d_math": 2.34, "avg_d_code": 2.41, "D": 35, "rank": 8}
```

**What this tests**: Two synthetic clusters (math-like vs code-like prompts) should have different average distances from their respective centers in the learned Riemannian space.

**The pedagogy**: Control of error. The metric doesn't just compute numbers—it must *distinguish* semantically different queries. This script is the Pink Tower test: does the structure hold up?

---

### 🎓 Pedagogy Demo: Practice Improves Evidence

**Script**: `examples/pedagogy_control_of_error.py`  
**Time**: 3 minutes  
**Concept**: Demonstrate that repeated success in a region increases coherence (evidence term)

```bash
python examples/pedagogy_control_of_error.py
```

**What happens**:
1. Route a query once → record initial evidence
2. Simulate 200 practice runs near the winner's whitened coordinates
3. Route the same query again → observe increased evidence

**Output**:
```
Before practice:
Decision: thinking Utility=0.72
Components: distance=-0.15 evidence=0.08

After practice:
Decision: thinking Utility=0.79
Components: distance=-0.15 evidence=0.21

Deltas: Δevidence=+0.13, Δutility=+0.07
```

**Why this matters**: Just like a child stacking the Pink Tower repeatedly, the system builds confidence through practice. The coherence functional learns "this worked before in similar situations."

**The second part**: Demonstrates constraint handling (prepared environment). Routing with `region=US` succeeds; `region=JP` fails due to constraint violations.

**Key insight**: Freedom within limits. The system explores confidently where it's allowed, respects boundaries where it's not.

---

### 🔢 Batch Routing: Process Multiple Queries Efficiently

**Script**: `examples/batch_route_demo.py`  
**Time**: 1 minute  
**Concept**: Route multiple embeddings in one call

```bash
python examples/batch_route_demo.py --n 3 --D 35
```

**Output**:
```json
{
  "n": 3,
  "samples": [
    {"model": "fast", "utility": 0.65, "boundary_gap": 0.22, "feasible": true},
    {"model": "thinking", "utility": 0.81, "boundary_gap": 0.08, "feasible": true},
    {"model": "auto", "utility": 0.73, "boundary_gap": 0.15, "feasible": true}
  ]
}
```

**When to use this**: Processing logs, benchmarking, or any scenario where you have pre-computed embeddings.

---

### 🔍 Explain Saved Certificates

**Script**: `examples/explain_certificate_file.py`  
**Time**: 30 seconds  
**Concept**: Read a certificate JSON/JSONL and generate a Markdown card

```bash
python examples/explain_certificate_file.py --input reports/certificates_demo.jsonl
```

**Use case**: Post-hoc analysis. You ran routing, saved certificates, and now want to audit decisions without re-running the system.

---

### 🌉 Bridge Demo: Code-Documentation Sync

**Files**: `examples/bridge_demo.py`, `examples/bridge_demo.tex`  
**Time**: 2 minutes  
**Concept**: Validate that code blocks and LaTeX references stay synchronized

This is internal tooling for our own documentation pipeline. The `BRIDGEBLOCK` markers you see throughout the codebase link implementation spans to formal documentation.

**Not user-facing**, but demonstrates our commitment to rigor: theory and implementation must agree, automatically.

---

## Troubleshooting

### CLI Not Found
```bash
# Ensure virtual environment is active
which python  # Should show .venv path
pip show compitum  # Should show version
```

### Import Errors
```bash
# Reinstall with dev dependencies
pip install -e ".[dev]"
```

### Determinism Issues
Set environment variable for reproducible tests:
```bash
export HYPOTHESIS_PROFILE=ci
```

### Performance Timing
Disable parallel libraries for consistent benchmarks:
```bash
export OMP_NUM_THREADS=1
```

---

## Design Patterns You'll Notice

### 1. Every Example Is Complete
No `# TODO: implement this part`. If the script exists, it runs.

### 2. Output Is Always Interpretable
JSON for machines, Markdown cards for humans. Choose your interface.

### 3. Errors Are Visible
When a constraint fails, you see *which* constraint and *why*. When a boundary is ambiguous, you see the gap and entropy.

### 4. Practice Builds Confidence
The pedagogy demo isn't a metaphor. It's a working implementation of Montessori's control of error principle applied to machine learning.

---

## What These Examples Teach Beyond Code

**For educators**: Notice how we structure feedback. Not "good job" or "try again," but *here's what changed* and *here's why*. The system shows its reasoning.

**For engineers**: Notice the two-timescale updates (fast routing, slow metric adaptation). Notice the Lyapunov-based trust region preventing instability. These aren't clever tricks—they're stability guarantees.

**For researchers**: Notice that we can verify learning without ground-truth labels. The coherence functional measures "have we succeeded here before?" The boundary analyzer measures "are we confident?" Both are self-supervised.

---

## Next Steps

- **Run the quickstart**: See a decision in 30 seconds
- **Try the pedagogy demo**: Watch practice improve evidence
- **Inspect a certificate card**: Understand what the system saw
- **Read [[Mathematics]]**: For formal treatment of SPD metrics, free energy, and Lyapunov stability
- **Explore [[Getting Started]]**: Build your own routing pipeline

---

## A Note on Reproducibility

Every example accepts a `--seed` parameter for deterministic synthetic fits. Our test suite uses `HYPOTHESIS_PROFILE=ci` to ensure reproducibility in continuous integration.

This isn't just good engineering. It's pedagogy: experiments should be repeatable. Children learn by trying the same thing multiple times and seeing consistent results. So should your debugging process.

Welcome to Compitum. The materials are prepared. Time to explore.