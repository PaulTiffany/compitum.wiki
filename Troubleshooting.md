# 🔧 Troubleshooting: Diagnosing and Resolving Compitum Route Hiccups

> **Quick-Scan Infobox**  
> | Aspect | Details |  
> |--------|---------|  
> | **🎯 Target User** | Educators debugging class sims, developers tracing cert anomalies; CLI basics assumed |  
> | **🎓 Core Goal** | Arm you with step-by-step diagnostics—from env checks to signal audits—for quick recoveries in bounded loops |  
> | **⏱️ Time to First Fix** | **5 minutes**: Run `--trace`, grep for "feasible: false"—loosen b? |  
> | **💡 Key Analogy** | Like a trailhead checklist: Empty output? Pack the venv; variance? Steady the stride (threads=1)—hike resumes smooth |  
> | **🆘 Help Flag** | Stuck? Open [issue](https://github.com/PaulTiffany/compitum/issues) with trace + OS/Python/cmd/config (redact PII) |  

---

## 🗺️ Troubleshooting Journey Map

```mermaid
graph TD
    A[🚨 Problem Detected] --> B{Output Type?}
    B -->|Empty/Crash| C[Environment Check]
    B -->|Bad Data| D[Certificate Analysis]
    B -->|Performance| E[System Tuning]
    
    C --> F[Venv Active?]
    C --> G[Paths Valid?]
    C --> H[Dependencies OK?]
    
    D --> I[Trace Inspection]
    I --> J[Feasibility Check]
    I --> K[Boundary Analysis]
    I --> L[Signal Quality]
    
    E --> M[Thread Management]
    E --> N[BLAS Optimization]
    E --> O[Config Tuning]
    
    F --> P[✅ Fixed]
    G --> P
    H --> P
    J --> P
    K --> P
    L --> P
    M --> P
    N --> P
    O --> P
    
    style A fill:#ff5252,color:#fff
    style P fill:#4caf50,color:#fff
    style C fill:#ffd54f
    style D fill:#64b5f6
    style E fill:#ba68c8
```

---

## 🏗️ Core Principles Layer (Technical Backbone)

Troubleshooting in Compitum leverages **traces as diagnostic envelopes**: `--trace` exposes feasibility flags (A x ≤ b violations), boundary ambiguities (gap<0.05), drifts (>0.1 EMA), tying to core mechanics.

### 🔍 Diagnostic Architecture

```mermaid
flowchart LR
    subgraph Input
        A[Command] --> B[--trace Flag]
    end
    
    subgraph Diagnostics["🔬 Diagnostic Layers"]
        B --> C[Feasibility Flags]
        B --> D[Boundary Metrics]
        B --> E[Drift Signals]
        B --> F[Shadow Prices]
        
        C --> G["A x ≤ b Check"]
        D --> H["Gap < 0.05"]
        E --> I["EMA > 0.1"]
        F --> J["λ > 0.5"]
    end
    
    subgraph Resolution
        G --> K[Issue Identified]
        H --> K
        I --> K
        J --> K
        K --> L[Apply Fix]
    end
    
    style Diagnostics fill:#e3f2fd
    style Resolution fill:#c8e6c9
```

### ⚙️ Common Issue Clusters

Issues in Compitum cluster at bounds:
- **Infeasibility** → shadows >0.5 (relax b_i)
- **Boundaries** → entropy >1 (τ=0.8 softmax)
- **Drifts** → r_t <0.5 (tune α=0.3)

```mermaid
pie title Issue Distribution
    "Environment/Setup" : 35
    "Certificate Quality" : 30
    "Performance Variance" : 20
    "Configuration" : 10
    "Edge Cases" : 5
```

### 🎯 Root Cause Categories

```mermaid
mindmap
  root((Compitum<br/>Issues))
    Environment
      Venv Inactive
      Path Problems
      Dep Conflicts
      Version Mismatch
    Configuration
      Bad YAML
      Wrong Paths
      Invalid Params
      Missing Files
    Runtime
      NaN Values
      Infeasibility
      Boundary Flags
      High Drift
    Performance
      Thread Thrash
      BLAS Issues
      Slow Training
      Memory Pressure
```

---

## 🚨 Issue Category Workflows

### 1️⃣ Empty Output / Errors

```mermaid
graph TD
    A[Empty Output/Error] --> B{Venv Active?}
    B -->|No| C[source .venv/bin/activate]
    B -->|Yes| D{which compitum?}
    
    D -->|Wrong Path| E[Check PATH]
    D -->|Correct| F{Config Valid?}
    
    F -->|No| G[Fix YAML/Paths]
    F -->|Yes| H{Dependencies?}
    
    H -->|Missing| I[pip install -e .]
    H -->|OK| J[Check Logs]
    
    C --> K[✅ Retry]
    E --> K
    G --> K
    I --> K
    J --> K
    
    style A fill:#ff5252,color:#fff
    style K fill:#4caf50,color:#fff
```

**Quick Fixes:**
- Venv activation lost? `which compitum` → should point to `.venv/bin`
- Configs: Use absolute paths `--defaults $(pwd)/configs/router.yaml`

### 2️⃣ Nonsensical Certificates

```mermaid
graph TD
    A[Nonsensical Cert] --> B[Run with --trace]
    B --> C{Check Fields}
    
    C --> D[NaN Utility?]
    C --> E[feasible: false?]
    C --> F[High Entropy?]
    
    D --> G[Untrained Predictors]
    G --> H[Run pretrain.py]
    
    E --> I[Constraint Violation]
    I --> J[Loosen Bounds]
    
    F --> K[Boundary Ambiguity]
    K --> L[Adjust τ/δ]
    
    H --> M[✅ Resolved]
    J --> M
    L --> M
    
    style A fill:#ff9800
    style M fill:#4caf50,color:#fff
```

**Trace Inspection Sequence:**

```mermaid
sequenceDiagram
    participant User
    participant CLI as Compitum CLI
    participant Trace as Trace System
    participant Diag as Diagnostic Tool
    
    User->>CLI: compitum route --trace
    CLI->>Trace: Generate Certificate
    Trace->>User: JSON Output
    User->>Diag: jq '.constraints.feasible'
    
    alt Feasible = false
        Diag->>User: ⚠️ Constraint Violation
        User->>CLI: Adjust Constraints
    else Boundary Issues
        Diag->>User: 🔍 Check Entropy
        User->>CLI: Tune Parameters
    else NaN Values
        Diag->>User: ❌ Data Quality Issue
        User->>CLI: Pre-train Predictors
    end
```

### 3️⃣ Performance Variance

```mermaid
graph TD
    A[Performance Issues] --> B{Symptom?}
    
    B -->|Slow Routes| C[Thread Check]
    B -->|Variable Time| D[BLAS Config]
    B -->|Training Lag| E[Data Size]
    
    C --> F[OMP_NUM_THREADS=1]
    D --> G[Set MKL/OPENBLAS]
    E --> H[Subset Training Data]
    
    F --> I[Monitor with 'time']
    G --> I
    H --> I
    
    I --> J{Improved?}
    J -->|Yes| K[✅ Fixed]
    J -->|No| L[Profile Deeper]
    
    style A fill:#ba68c8,color:#fff
    style K fill:#4caf50,color:#fff
```

**Environment Variable Setup:**

```bash
# Set before running routes
export OMP_NUM_THREADS=1
export MKL_NUM_THREADS=1
export OPENBLAS_NUM_THREADS=1
export NUMEXPR_NUM_THREADS=1
```

---

## 📊 Quick-Reference Toolkit (Issue Fixes)

| Issue | Symptom | Root Cause | Quick Fix | Trace Clue |  
|-------|---------|------------|-----------|------------|  
| **🚫 Empty Output/Errors** | No cert, CLI crash | Venv inactive; bad paths | `source .venv/bin/activate`<br/>`--defaults full/path.yaml` | N/A (pre-trace) |  
| **🤔 Nonsensical Certs** | NaN U, weird model | Untrained preds; infeas overload | `scripts/pretrain.py`<br/>Inspect `--trace` for feas=false | `.constraints.feasible`<br/>`.boundary.entropy >1` |  
| **🐌 Perf Variance** | Routes 2x-10x slow | Parallel BLAS thrash | `export OMP_NUM_THREADS=1 MKL_NUM_THREADS=1` | Time via `time compitum`<br/>EMA drift spikes |  
| **📈 High Drift** | r_t → 0, stalls | Noisy signals | Tune α=0.3 in config<br/>EMA on ΔE | `.drift.drift_ema >0.1`<br/>Integrator windup |  
| **🎯 Boundary Overflags** | Every route flagged | Loose δ/τ | Raise gap δ=0.1<br/>Softmax τ=0.5 | `.boundary.is_boundary`<br/>true often |  

---

## 🔬 Trace-Based Debugging

<details>
<summary>💻 Diagnostic Script: Click to Expand</summary>

```bash
#!/bin/bash
# Quick Diag Script: save as diag.sh, chmod +x

PROMPT="Quadratic query..."
TRACE="diag_trace.json"

# Run with trace
compitum route --prompt "$PROMPT" --trace > "$TRACE"

# Audit key signals
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
echo "🔍 DIAGNOSTIC REPORT"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"

echo "✓ Feasible? $(jq '.constraints.feasible' "$TRACE")"
echo "✓ Utility: $(jq '.utility' "$TRACE")"
echo "✓ Max Shadow: $(jq 'max(.constraints.shadow_prices)' "$TRACE")"
echo "✓ Boundary? $(jq '.boundary.is_boundary' "$TRACE")"
echo "✓ Drift EMA: $(jq '.drift.drift_ema' "$TRACE")"

# Automated suggestions
if [[ $(jq '.constraints.feasible' "$TRACE") == "false" ]]; then
  echo ""
  echo "⚠️  RECOMMENDATION: Loosen bounds"
  echo "   Scale b by 1.2 in constraints.yaml"
fi

if [[ $(jq '.boundary.is_boundary' "$TRACE") == "true" ]]; then
  echo ""
  echo "💡 INFO: Boundary condition detected"
  echo "   Consider exploration boost or Thompson sampling"
fi

echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"

# NaN Hunt
echo ""
echo "🔍 Checking for NaN/Inf values..."
if grep -qi "nan\|inf" "$TRACE"; then
  echo "❌ Found NaN/Inf - check predictors.py clipping"
else
  echo "✅ No NaN/Inf detected"
fi
```

**Pro Tip:** Pipe to `jq` for structured inspection:
```bash
jq '{feasible, utility, drift_ema, shadows: .constraints.shadow_prices}' diag_trace.json
```

</details>

### 📈 Trace Analysis Flow

```mermaid
graph LR
    A[Run Route] --> B[Generate Trace]
    B --> C[Parse JSON]
    C --> D{Automated Checks}
    
    D --> E[Feasibility]
    D --> F[Boundaries]
    D --> G[Drift]
    D --> H[Quality]
    
    E --> I{Pass?}
    F --> I
    G --> I
    H --> I
    
    I -->|All Pass| J[✅ Healthy]
    I -->|Failures| K[Apply Fixes]
    K --> A
    
    style J fill:#4caf50,color:#fff
    style K fill:#ff9800
```

---

## 🎓 Approachable Layer (Relatable Hooks for Educators)

Troubleshooting is the **"debug circle"** in your lesson plan:

### 🏫 Classroom Integration

```mermaid
journey
    title Classroom Debugging Session
    section Problem Discovery
      Student Reports Issue: 3: Students
      Group Discussion: 4: Everyone
      Hypothesis Formation: 5: Students
    section Diagnosis
      Run Diagnostic Script: 4: Teacher, Students
      Analyze Trace Output: 5: Everyone
      Identify Root Cause: 4: Advanced Students
    section Resolution
      Apply Fix Together: 5: Everyone
      Verify Solution: 4: Everyone
      Document Learning: 5: Students
```

### 💬 Teaching Analogies

| Technical Issue | Student-Friendly Analogy | Learning Opportunity |
|----------------|-------------------------|----------------------|
| **Empty Output** | "Forgot your backpack?" | Systems thinking: prerequisites |
| **Nonsensical Cert** | "Math with wrong formula" | Validation importance |
| **Performance Variance** | "Too many cooks in kitchen" | Resource management |
| **High Drift** | "Boat in choppy water" | Stability vs. responsiveness |
| **Boundary Flags** | "Stuck at a fork in the road" | Decision under uncertainty |

### 🎯 Classroom Activity: Shadow Price Investigation

1. **Run student prompts** through router
2. **High shadows detected?** → Class brainstorm session
3. **Vote on constraint relaxation** → Budget brainstorming exercise
4. **Re-run and compare** → Scientific method in action!

---

## 🛠️ Advanced Troubleshooting

<details>
<summary>🔍 Gotchas Table (Click to Expand)</summary>

| Gotcha | Symptom | Fix | 🎨 Analogy |  
|--------|---------|-----|-----------|  
| **🔄 Dep Clash** | ImportError mid-run | Fresh venv: `pip install -e ".[dev]"` | Mixed paints—start clean palette |  
| **🔒 PII in Trace** | Sensitive prompt leaks | Redact: `jq 'del(.prompt)' trace.json` | Diary spill—black out names |  
| **⏳ Slow Pre-Train** | Fits >5min | Subset n=50; batch_size=16 | Full class poll—sample the room |  
| **📦 Version Mismatch** | Cert fields missing/old | Pin: `pip install compitum==0.1.0` | Old map—grab the latest |  
| **💾 Config Cache** | Changes not applied | Clear: `rm -rf ~/.compitum/cache` | Stale cookies—clear browser |  
| **🔗 Path Spaces** | Errors on Windows | Quote paths: `"C:\Program Files\..."` | Sentence breaks—need punctuation |

### Platform-Specific Issues

```mermaid
graph TD
    A[Platform Issue] --> B{OS Type?}
    
    B -->|Windows| C[Path Quoting]
    B -->|Linux| D[Permissions]
    B -->|macOS| E[Homebrew Paths]
    
    C --> F[Use Forward Slashes]
    C --> G[Quote Spaces]
    
    D --> H[chmod +x scripts]
    D --> I[sudo for packages]
    
    E --> J[Check brew --prefix]
    E --> K[Update PATH]
    
    F --> L[✅ Resolved]
    G --> L
    H --> L
    I --> L
    J --> L
    K --> L
```

</details>

---

## 🔄 Complete Diagnostic Loop

```mermaid
graph TD
    A[🚨 Issue Reported] --> B[Reproduce Locally]
    B --> C[Enable --trace]
    C --> D[Run Diagnostic Script]
    D --> E{Issue Category?}
    
    E -->|Environment| F[Check Setup]
    E -->|Config| G[Validate YAML]
    E -->|Runtime| H[Analyze Signals]
    E -->|Performance| I[Profile System]
    
    F --> J[Apply Env Fix]
    G --> K[Correct Config]
    H --> L[Tune Parameters]
    I --> M[Optimize Resources]
    
    J --> N[Test Fix]
    K --> N
    L --> N
    M --> N
    
    N --> O{Fixed?}
    O -->|Yes| P[✅ Document Solution]
    O -->|No| Q[Escalate/Debug Deeper]
    
    P --> R[Update Docs]
    Q --> S[Open Issue]
    
    style A fill:#ff5252,color:#fff
    style P fill:#4caf50,color:#fff
    style Q fill:#ff9800
    
    R --> T[Share with Community]
    S --> U[Collaborate on Fix]
```

---

## 📋 Prevention Checklist

Prevent issues before they occur:

```mermaid
graph LR
    A[Development] --> B[Pre-Commit Hooks]
    A --> C[Config Validation]
    A --> D[Environment Checks]
    
    B --> E[yamllint]
    B --> F[pytest smoke]
    
    C --> G[Schema Validation]
    C --> H[Path Verification]
    
    D --> I[Venv Active]
    D --> J[Dep Versions]
    
    E --> K[✅ Quality Gate]
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
```

### 🎯 Pre-Flight Checklist

- [ ] **Environment**
  - [ ] Venv activated (`which compitum` check)
  - [ ] Dependencies current (`pip list | grep compitum`)
  - [ ] Thread env vars set (for performance work)

- [ ] **Configuration**
  - [ ] YAML validated (`yamllint configs/`)
  - [ ] Paths absolute (avoid relative path issues)
  - [ ] Constraints reasonable (test on simple prompt)

- [ ] **Runtime**
  - [ ] Predictors pre-trained (if using calibrated mode)
  - [ ] Test data available (for benchmarks)
  - [ ] Disk space sufficient (for traces/logs)

---

## 🎯 Next Steps: Your Loop

```mermaid
graph TD
    A[Issue Resolved] --> B{Want to Help?}
    
    B -->|Yes| C[Document Your Fix]
    C --> D[Update Wiki]
    C --> E[Submit PR]
    
    B -->|No| F[Prevent Recurrence]
    F --> G[Add Tests]
    F --> H[Update Configs]
    
    D --> I[Help Community]
    E --> I
    
    style I fill:#4caf50,color:#fff
```

### 🚀 Action Items

1. **📝 Diag a Run**
   - Script your stalled route—feas false? Tweak b
   - Save successful traces for comparison

2. **🤝 Share a Fix**
   - Open [issue](https://github.com/PaulTiffany/compitum/issues) with:
     - Trace output (redact PII)
     - OS/Python version
     - Command used
     - Config files
   - Community guards evolve together!

3. **🛡️ Prevent Next Time**
   - Add pre-commit hooks
   - Lint configs: `yamllint configs/`
   - Test env vars in CI

---

## 📚 Related Resources

```mermaid
mindmap
  root((Troubleshooting<br/>Resources))
    Documentation
      FAQ
      Usage Guide
      CLI Reference
      Configuration
      Output Format
    Community
      GitHub Issues
      Discussions
      Stack Overflow
    Tools
      Diagnostic Scripts
      Trace Viewers
      Config Validators
    Examples
      Cookbook
      Common Fixes
      Edge Cases
```

### 🔗 Quick Links

- **❓ FAQ**: [[FAQ]] for common questions
- **📖 Usage Guide**: [[Usage-Guide]] for CLI deep-dive
- **⚙️ Configuration**: [[Configuration]] for path tuning
- **📊 Output Format**: [[Output-Format]] for trace schemas
- **🍳 Cookbook**: [[Cookbook]] for diagnostic recipes
- **💻 Repository**: [https://github.com/PaulTiffany/compitum](https://github.com/PaulTiffany/compitum)
- **📝 Issue Tracker**: [Report Problems](https://github.com/PaulTiffany/compitum/issues)
- **💬 Discussions**: [Ask Questions](https://github.com/PaulTiffany/compitum/discussions)

---

## 🆘 Getting Additional Help

### Issue Reporting Template

When opening an issue, include:

```markdown
**Environment:**
- OS: [e.g., Ubuntu 22.04, Windows 11, macOS 13]
- Python: [e.g., 3.11.5]
- Compitum: [e.g., 0.1.0]

**Command:**
```bash
compitum route --prompt "..." --trace > trace.json
```

**Trace Output:** (Attach or paste, redact PII)

**Expected vs Actual:**
- Expected: [what you expected]
- Actual: [what happened]

**Additional Context:**
[Any other relevant information]
```

### 🎓 For Educators

Special support channels:
- **📧 Educator List**: [Join mailing list](mailto:compitum-edu@example.com)
- **📚 Classroom Pack**: Download from `artifacts/pedagogy_pack.zip`
- **🎥 Workshop Materials**: See `docs/Pedagogy-Lab.md`

---

**Happy Debugging! 🔧**

*Remember: Every bug is a learning opportunity. Document your fixes and help the community grow!*