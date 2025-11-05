# Cookbook: Ready-to-Run Recipes for Compitum Tasks

> **Quick-Scan Infobox**  
> | Aspect | Details |  
> |--------|---------|  
> | **Target User** | Educators scripting demos, developers testing integrations; basic CLI/Python assumed |  
> | **Core Goal** | Streamline common workflows—from tracing routes to benchmarking stability—without deep dives |  
> | **Time to First Recipe** | 1 min: Copy-paste a bash snippet, hit enter |  
> | **Key Analogy** | Like a recipe book in the kitchen: Grab-and-go instructions, scaled for your "pan size" (hardware/budget) |  
> | **Customization Tip** | Swap placeholders (e.g., "..." for prompts) to fit your loop |  

---

## 🎯 CENTERPIECE: The Compitum Recipe Workflow

<details open>
<summary><strong>🍳 Visual Recipe Journey</strong> — From ingredients to insights in 4 steps</summary>

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#e8f5e9','primaryTextColor':'#1b5e20','primaryBorderColor':'#43a047','lineColor':'#66bb6a','secondaryColor':'#fff3e0','tertiaryColor':'#e3f2fd'}}}%%
graph TB
    subgraph Prep["🥘 1. PREPARE INGREDIENTS"]
        direction TB
        I1["📝 Write Prompt<br/>'Classify quadratic roots'"]
        I2["⚙️ Choose Config<br/>configs/edu_demo.yaml"]
        I3["🎛️ Set Environment<br/>COMPITUM_TRACE=1"]
        I4["🔧 Select Recipe<br/>From catalog below"]
    end
    
    subgraph Cook["🔥 2. EXECUTE RECIPE"]
        direction TB
        C1["💻 Run Command<br/>compitum route ..."]
        C2["🔬 Observers Query<br/>Energy, Constraints, Utility"]
        C3["📊 Signals Computed<br/>Drift ΔE, Shadows λi, Coherence"]
        C4["⚡ Selection Made<br/>Model chosen via QP"]
    end
    
    subgraph Serve["🍽️ 3. INSPECT OUTPUT"]
        direction TB
        S1["📜 Certificate JSON<br/>Full audit trail"]
        S2["📈 Key Metrics<br/>Energy: -0.03, H: 1.8"]
        S3["🚦 Boundary Flags<br/>Gap: 0.15 safe"]
        S4["💡 Shadow Prices<br/>λ_latency: 0.2 okay"]
    end
    
    subgraph Learn["🎓 4. REFLECT & ITERATE"]
        direction TB
        L1["🔍 Analyze Traces<br/>jq '.drift_signal'"]
        L2["📚 Document Insights<br/>Student portfolio"]
        L3["🔄 Adjust Config<br/>Tweak constraints"]
        L4["🚀 Scale Up<br/>Batch processing"]
    end
    
    Prep --> Cook
    Cook --> Serve
    Serve --> Learn
    Learn -.next iteration.-> Prep
    
    I1 --> C1
    I2 --> C1
    I3 --> C1
    I4 --> C1
    
    C1 --> C2
    C2 --> C3
    C3 --> C4
    
    C4 --> S1
    S1 --> S2
    S1 --> S3
    S1 --> S4
    
    S1 --> L1
    S2 --> L2
    S3 --> L3
    S4 --> L4
    
    style Prep fill:#fff3e0,stroke:#f57c00,stroke-width:3px
    style Cook fill:#ffccbc,stroke:#d84315,stroke-width:3px
    style Serve fill:#c8e6c9,stroke:#2e7d32,stroke-width:3px
    style Learn fill:#bbdefb,stroke:#1565c0,stroke-width:3px
    
    style C2 fill:#f8bbd0,stroke:#c2185b
    style C3 fill:#f8bbd0,stroke:#c2185b
    style S1 fill:#a5d6a7,stroke:#1b5e20,stroke-width:2px
```

**The Four-Step Dance**: Prepare your ingredients (prompt + config), execute via CLI (bounded observers work), inspect the certificate (signals revealed), then reflect and iterate (trace becomes knowledge). Each loop builds intuition about geometric routing.

</details>

---

## 🍱 Recipe Categories: Your Compitum Kitchen

### Quick Visual Index

```mermaid
mindmap
  root((🍳 Compitum<br/>Cookbook))
    🎯 **Quickstart Recipes**
      Single Route Trace
      Batch Processing
      Interactive REPL
    📊 **Analysis Recipes**
      Certificate Inspection
      Metric Extraction
      Convergence Plots
    🏗️ **Integration Recipes**
      Context Pack Building
      API Endpoint Setup
      Webhook Routing
    🧪 **Testing Recipes**
      Smoke Benchmarks
      Stability Verification
      Pre-Commit Checks
    🎓 **Education Recipes**
      Classroom Demo
      Student Portfolio
      Constraint Experiments
    🚀 **Production Recipes**
      Docker Deploy
      Load Testing
      Monitoring Setup
```

---

## 🎯 QUICKSTART RECIPES

### Recipe 1: Your First Trace (The "Hello World")

**Goal**: Route a single prompt and capture the complete certificate for inspection.

**Time**: 30 seconds  
**Difficulty**: ⭐ Beginner  
**Philosophy Link**: Embodies [Instantaneous Feedback](./Philosophy.md#contribution-1)—see local signals in action

<details open>
<summary><strong>📝 Step-by-Step Instructions</strong></summary>

**Ingredients**:
- A prompt (any question or task)
- Default config (auto-loaded)
- Terminal/command line

**Recipe**:

```bash
# Basic trace capture
compitum route \
  --prompt "Explain the Pythagorean theorem for 8th graders" \
  --trace \
  > pythagorean_trace.json

# Inspect the result
cat pythagorean_trace.json | jq '.'
```

**Expected Output Structure**:
```json
{
  "prompt": "Explain the Pythagorean theorem...",
  "selected_model": "claude-sonnet-4.5",
  "utility": 7.8,
  "free_energy": -2.3,
  "drift_signal": -0.03,
  "constraints": {
    "latency": {"bound": 2.0, "actual": 1.4, "slack": 0.6},
    "cost": {"bound": 0.01, "actual": 0.006, "slack": 0.004}
  },
  "shadow_prices": {"latency": 0.12, "cost": 0.45},
  "utility_components": {
    "quality": 0.85,
    "coherence": -0.8,
    "diversity": 0.92
  },
  "boundary_flag": false,
  "entropy": 1.87,
  "feasible": true
}
```

**What to Look For**:
- ✅ **drift_signal < 0**: Energy descent (Lyapunov property)
- ✅ **all slacks ≥ 0**: Feasible solution
- ✅ **shadow_prices**: Which constraints matter most?
- ✅ **boundary_flag**: Are we near the edge?

**Classroom Use Case**:
```bash
# Student analyzes their own prompt
compitum route \
  --prompt "Why did the Roman Empire fall?" \
  --trace \
  | tee rome_trace.json \
  | jq '.utility_components'

# Output shows coherence score—discuss with class:
# "Low coherence (-1.5) suggests broad topic—let's narrow focus!"
```

</details>

<details>
<summary><strong>🔧 Customization Options</strong></summary>

**Override Config**:
```bash
# Use custom constraints
COMPITUM_CONFIG=configs/strict_edu.yaml \
compitum route --prompt "..." --trace > trace.json
```

**Add Context**:
```bash
# Include reference material
compitum route \
  --prompt "Summarize this paper" \
  --context paper.txt \
  --trace > summary_trace.json
```

**Limit Steps**:
```bash
# Quick route for demos
compitum route \
  --prompt "..." \
  --max-steps 3 \
  --trace > quick_trace.json
```

**Environment Overrides**:
```bash
# Adjust exploration temperature
COMPITUM_TAU=1.5 compitum route --prompt "..." --trace
```

</details>

<details>
<summary><strong>📊 Trace Analysis with jq</strong></summary>

**Extract Key Metrics**:
```bash
# Get just the drift signal
jq '.drift_signal' trace.json

# Check constraint violations
jq '.constraints | to_entries[] | select(.value.slack < 0)' trace.json

# Find high shadow prices (>0.5)
jq '.shadow_prices | to_entries[] | select(.value > 0.5)' trace.json

# Summarize utility breakdown
jq '.utility_components | to_entries[] | "\(.key): \(.value)"' trace.json
```

**Batch Analysis**:
```bash
# Analyze multiple traces
for trace in traces/*.json; do
  echo "File: $trace"
  jq '.drift_signal, .entropy' "$trace"
done
```

**Generate Summary Report**:
```bash
# Create CSV for spreadsheet import
echo "prompt,model,utility,drift,entropy" > report.csv
jq -r '[.prompt, .selected_model, .utility, .drift_signal, .entropy] | @csv' \
  trace.json >> report.csv
```

</details>

---

### Recipe 2: Batch Processing with Convergence Tracking

**Goal**: Route multiple prompts and track how the system learns over time.

**Time**: 5 minutes  
**Difficulty**: ⭐⭐ Intermediate  
**Philosophy Link**: Demonstrates [Lyapunov Convergence](./Philosophy.md#contribution-6)

<details>
<summary><strong>📝 Batch Script</strong></summary>

**Create Prompts File** (`prompts.txt`):
```
Explain photosynthesis simply
What causes ocean tides?
How do vaccines work?
Describe the water cycle
Why is the sky blue?
```

**Batch Processing Script** (`batch_route.sh`):
```bash
#!/bin/bash
# Batch route with convergence tracking

OUTPUT_DIR="batch_results"
mkdir -p "$OUTPUT_DIR"

PROMPT_NUM=0
while IFS= read -r prompt; do
  PROMPT_NUM=$((PROMPT_NUM + 1))
  echo "Processing prompt $PROMPT_NUM: $prompt"
  
  compitum route \
    --prompt "$prompt" \
    --trace \
    > "$OUTPUT_DIR/trace_${PROMPT_NUM}.json"
  
  # Extract drift for convergence plot
  DRIFT=$(jq -r '.drift_signal' "$OUTPUT_DIR/trace_${PROMPT_NUM}.json")
  echo "$PROMPT_NUM,$DRIFT" >> "$OUTPUT_DIR/drift_series.csv"
  
done < prompts.txt

# Generate convergence report
echo "Convergence Summary:"
python3 << EOF
import json
import glob

drifts = []
for f in sorted(glob.glob("$OUTPUT_DIR/trace_*.json")):
    with open(f) as trace:
        cert = json.load(trace)
        drifts.append(cert['drift_signal'])

avg_drift = sum(drifts) / len(drifts)
print(f"Average drift: {avg_drift:.4f}")
print(f"Drift trend: {'✅ Descending' if drifts[-1] < drifts[0] else '⚠️ Check config'}")
print(f"All negative? {'✅ Yes' if all(d < 0 for d in drifts) else '❌ Some positive'}")
EOF
```

**Run It**:
```bash
chmod +x batch_route.sh
./batch_route.sh
```

</details>

<details>
<summary><strong>📈 Visualization Recipe</strong></summary>

**Plot Convergence** (`plot_convergence.py`):
```python
#!/usr/bin/env python3
import json
import glob
import matplotlib.pyplot as plt

# Load all traces
traces = []
for f in sorted(glob.glob("batch_results/trace_*.json")):
    with open(f) as trace_file:
        traces.append(json.load(trace_file))

# Extract metrics
steps = list(range(1, len(traces) + 1))
drifts = [t['drift_signal'] for t in traces]
entropies = [t['entropy'] for t in traces]
utilities = [t['utility'] for t in traces]

# Create plot
fig, axes = plt.subplots(3, 1, figsize=(10, 8))

# Drift signal (should be negative)
axes[0].plot(steps, drifts, 'o-', color='#2e7d32')
axes[0].axhline(y=0, color='red', linestyle='--', alpha=0.5)
axes[0].set_ylabel('Drift Signal ΔE')
axes[0].set_title('Energy Descent (Lyapunov Property)')
axes[0].grid(alpha=0.3)

# Entropy (should stay high)
axes[1].plot(steps, entropies, 's-', color='#1565c0')
axes[1].axhline(y=1.0, color='orange', linestyle='--', alpha=0.5, label='log(2) threshold')
axes[1].set_ylabel('Entropy H')
axes[1].set_title('Exploration Diversity')
axes[1].legend()
axes[1].grid(alpha=0.3)

# Utility (should increase)
axes[2].plot(steps, utilities, '^-', color='#7b1fa2')
axes[2].set_ylabel('Utility U')
axes[2].set_xlabel('Route Number')
axes[2].set_title('Overall Performance')
axes[2].grid(alpha=0.3)

plt.tight_layout()
plt.savefig('batch_results/convergence_plot.png', dpi=150)
print("✅ Plot saved to batch_results/convergence_plot.png")
```

**Run Visualization**:
```bash
python3 plot_convergence.py
```

</details>

---

### Recipe 3: Interactive REPL for Experimentation

**Goal**: Explore routing interactively, tweak configs on-the-fly.

**Time**: 2 minutes setup  
**Difficulty**: ⭐⭐ Intermediate  
**Philosophy Link**: Embodies [Montessori exploration](./Philosophy.md#montessori-parallel)—play in bounded space

<details>
<summary><strong>🔧 REPL Setup</strong></summary>

**Launch Interactive Python**:
```python
#!/usr/bin/env python3
"""
Compitum Interactive REPL
Explore routing with live feedback
"""
from compitum import Router, Config
import json

# Load router
config = Config.from_yaml('configs/default.yaml')
router = Router(config)

print("🍳 Compitum REPL Ready!")
print("Commands: route(prompt), config.show(), config.set(key, value), exit()")

def route(prompt: str, trace: bool = True):
    """Route a prompt and show certificate"""
    result = router.route(prompt)
    cert = result.certificate
    
    if trace:
        print("\n📜 Certificate:")
        print(json.dumps(cert, indent=2))
    else:
        print(f"✅ Model: {cert['selected_model']}")
        print(f"   Utility: {cert['utility']:.2f}")
        print(f"   Drift: {cert['drift_signal']:.3f}")
        print(f"   Entropy: {cert['entropy']:.2f}")
    
    return cert

def show_config():
    """Display current configuration"""
    print("\n⚙️ Current Config:")
    print(json.dumps(config.to_dict(), indent=2))

def set_constraint(name: str, value: float):
    """Update constraint bound"""
    config.constraints[name] = value
    router.reload_config(config)
    print(f"✅ Updated {name} = {value}")

# Example session
if __name__ == "__main__":
    import code
    code.interact(local=locals(), banner="")
```

**Usage Examples**:
```python
# Quick route
>>> route("What is machine learning?", trace=False)
✅ Model: claude-sonnet-4.5
   Utility: 8.3
   Drift: -0.02
   Entropy: 1.92

# Experiment with constraints
>>> set_constraint('latency', 1.0)  # Tighter latency
>>> route("Explain quantum computing", trace=False)
✅ Model: gpt-4o-mini  # Switched to faster model!
   Utility: 7.1
   Drift: -0.01
   Entropy: 2.1

# Full trace for analysis
>>> cert = route("Solve x^2 - 4 = 0")
📜 Certificate:
{
  "prompt": "Solve x^2 - 4 = 0",
  ...
}
```

</details>

---

## 📊 ANALYSIS RECIPES

### Recipe 4: Certificate Deep Dive with Visualization

**Goal**: Transform certificates into actionable insights with plots and tables.

**Time**: 10 minutes  
**Difficulty**: ⭐⭐⭐ Advanced  
**Philosophy Link**: Makes [shadow prices](./Philosophy.md#contribution-7) visible

<details>
<summary><strong>📊 Comprehensive Analysis Script</strong></summary>

**Create Analysis Tool** (`analyze_certificate.py`):
```python
#!/usr/bin/env python3
"""
Certificate Analysis Toolkit
Visualize signals, constraints, and trade-offs
"""
import json
import sys
import matplotlib.pyplot as plt
import numpy as np
from pathlib import Path

def load_certificate(path):
    """Load and validate certificate"""
    with open(path) as f:
        cert = json.load(f)
    
    required = ['utility', 'drift_signal', 'constraints', 'shadow_prices']
    missing = [k for k in required if k not in cert]
    if missing:
        raise ValueError(f"Certificate missing: {missing}")
    
    return cert

def plot_constraint_analysis(cert, output_dir='analysis'):
    """Create constraint visualization"""
    Path(output_dir).mkdir(exist_ok=True)
    
    # Extract constraint data
    constraints = cert['constraints']
    names = list(constraints.keys())
    bounds = [c['bound'] for c in constraints.values()]
    actuals = [c['actual'] for c in constraints.values()]
    slacks = [c['slack'] for c in constraints.values()]
    shadows = [cert['shadow_prices'].get(n, 0) for n in names]
    
    # Create subplot grid
    fig, axes = plt.subplots(2, 2, figsize=(12, 10))
    fig.suptitle('Certificate Analysis: Constraints & Signals', fontsize=16)
    
    # 1. Constraint usage bar chart
    x = np.arange(len(names))
    width = 0.35
    axes[0, 0].bar(x - width/2, bounds, width, label='Bound', color='#ff9800', alpha=0.7)
    axes[0, 0].bar(x + width/2, actuals, width, label='Actual', color='#4caf50', alpha=0.7)
    axes[0, 0].set_ylabel('Value')
    axes[0, 0].set_title('Constraint Bounds vs. Actual')
    axes[0, 0].set_xticks(x)
    axes[0, 0].set_xticklabels(names, rotation=45, ha='right')
    axes[0, 0].legend()
    axes[0, 0].grid(alpha=0.3)
    
    # 2. Slack availability
    colors = ['#4caf50' if s >= 0.1 else '#ff9800' if s >= 0 else '#f44336' for s in slacks]
    axes[0, 1].barh(names, slacks, color=colors, alpha=0.7)
    axes[0, 1].axvline(x=0, color='red', linestyle='--', linewidth=2)
    axes[0, 1].set_xlabel('Slack (≥0 = feasible)')
    axes[0, 1].set_title('Constraint Slack Analysis')
    axes[0, 1].grid(alpha=0.3, axis='x')
    
    # 3. Shadow prices (sensitivity)
    colors_shadow = ['#f44336' if s > 0.5 else '#ff9800' if s > 0.1 else '#4caf50' for s in shadows]
    axes[1, 0].bar(names, shadows, color=colors_shadow, alpha=0.7)
    axes[1, 0].axhline(y=0.5, color='red', linestyle='--', alpha=0.5, label='High tension')
    axes[1, 0].axhline(y=0.1, color='orange', linestyle='--', alpha=0.5, label='Active')
    axes[1, 0].set_ylabel('Shadow Price λ')
    axes[1, 0].set_title('Constraint Sensitivity (Higher = More Limiting)')
    axes[1, 0].set_xticklabels(names, rotation=45, ha='right')
    axes[1, 0].legend()
    axes[1, 0].grid(alpha=0.3)
    
    # 4. Key metrics summary
    metrics_text = f"""
    🎯 Route Quality Metrics
    
    Utility:        {cert['utility']:.2f}
    Free Energy:    {cert['free_energy']:.2f}
    Drift Signal:   {cert['drift_signal']:.3f} {'✅' if cert['drift_signal'] < 0 else '⚠️'}
    Entropy:        {cert['entropy']:.2f} {'✅' if cert['entropy'] > 1.0 else '⚠️'}
    
    📊 Utility Components:
    """
    for k, v in cert.get('utility_components', {}).items():
        metrics_text += f"    {k}: {v:.2f}\n"
    
    metrics_text += f"\n🚦 Status:\n"
    metrics_text += f"    Feasible: {'✅ Yes' if cert['feasible'] else '❌ No'}\n"
    metrics_text += f"    Boundary: {'⚠️ Near edge' if cert.get('boundary_flag') else '✅ Safe'}\n"
    metrics_text += f"    Model: {cert['selected_model']}\n"
    
    axes[1, 1].text(0.05, 0.95, metrics_text, 
                     transform=axes[1, 1].transAxes,
                     fontsize=10, verticalalignment='top',
                     fontfamily='monospace',
                     bbox=dict(boxstyle='round', facecolor='wheat', alpha=0.3))
    axes[1, 1].axis('off')
    
    plt.tight_layout()
    output_path = Path(output_dir) / 'certificate_analysis.png'
    plt.savefig(output_path, dpi=150, bbox_inches='tight')
    print(f"✅ Analysis saved to {output_path}")
    
    return output_path

def print_recommendations(cert):
    """Generate actionable recommendations"""
    print("\n🔍 Recommendations:\n")
    
    # Check drift
    if cert['drift_signal'] > 0:
        print("⚠️  DRIFT POSITIVE: Energy increasing! Check:")
        print("    - Is trust radius too large?")
        print("    - Are constraints over-relaxed?")
        print("    - Consider tightening bounds or reducing step size")
    elif cert['drift_signal'] < -0.05:
        print("✅ Strong energy descent—system converging well")
    
    # Check entropy
    if cert['entropy'] < 1.0:
        print("\n⚠️  LOW ENTROPY: Risk of collapse! Suggestions:")
        print(f"    - Increase temperature τ (current path may be stuck)")
        print(f"    - Check for tight constraints limiting exploration")
    elif cert['entropy'] > 2.5:
        print("\n⚠️  HIGH ENTROPY: Too scattered. Consider:")
        print("    - Decrease temperature τ for more focused selection")
        print("    - Tighten constraint bounds to narrow search")
    else:
        print("✅ Entropy healthy—good exploration/exploitation balance")
    
    # Check shadows
    high_shadows = {k: v for k, v in cert['shadow_prices'].items() if v > 0.5}
    if high_shadows:
        print("\n🔧 HIGH SHADOW PRICES detected:")
        for name, value in high_shadows.items():
            constraint = cert['constraints'][name]
            print(f"    - {name}: λ={value:.2f}")
            print(f"      Current: {constraint['actual']:.3f} / {constraint['bound']:.3f}")
            print(f"      💡 Relaxing by 20% would gain ~{value * 0.2:.2f} utility")
    
    # Check boundary
    if cert.get('boundary_flag'):
        print("\n⚠️  BOUNDARY FLAG: Near constraint edge")
        print("    - Solution may be uncertain")
        print("    - Consider relaxing tight constraints")
        print("    - Or accept trade-off if intentional")
    
    # Violations
    violations = {k: v for k, v in cert['constraints'].items() if v['slack'] < 0}
    if violations:
        print("\n❌ CONSTRAINT VIOLATIONS:")
        for name, data in violations.items():
            print(f"    - {name}: Exceeded by {-data['slack']:.3f}")
    
    print("\n" + "="*60)

def main():
    if len(sys.argv) < 2:
        print("Usage: python analyze_certificate.py <trace.json>")
        sys.exit(1)
    
    cert_path = sys.argv[1]
    cert = load_certificate(cert_path)
    
    # Generate visualizations
    plot_constraint_analysis(cert)
    
    # Print recommendations
    print_recommendations(cert)
    
    # Summary stats
    print(f"\n📊 Certificate Summary:")
    print(f"   Selected Model: {cert['selected_model']}")
    print(f"   Overall Utility: {cert['utility']:.2f}")
    print(f"   Feasibility: {'✅ Yes' if cert['feasible'] else '❌ No'}")

if __name__ == "__main__":
    main()
```

**Usage**:
```bash
# Analyze a single certificate
python3 analyze_certificate.py pythagorean_trace.json

# Batch analysis
for trace in traces/*.json; do
  python3 analyze_certificate.py "$trace"
done
```

</details>

---

## 🏗️ INTEGRATION RECIPES

### Recipe 5: Building LLM Context Packs

**Goal**: Create token-budgeted context for fine-tuning or RAG systems.

**Time**: 5 minutes  
**Difficulty**: ⭐⭐ Intermediate  
**Philosophy Link**: Geometric embeddings for [coherence](./Philosophy.md#contribution-4)

<details>
<summary><strong>🔧 Context Pack Builder</strong></summary>

**Basic Usage**:
```bash
# Create 1MB pack from current repo
python tools/build_llm_context_pack.py \
  --out context_pack.jsonl \
  --target-size 1MB \
  --include "src/**/*.py" "docs/**/*.md" \
  --exclude "tests/**" "**/__pycache__/**"

# Verify output
wc -l context_pack.jsonl
du -h context_pack.jsonl
```

**Advanced Configuration**:
```bash
# Custom token budget with priorities
python tools/build_llm_context_pack.py \
  --out custom_pack.jsonl \
  --target-size 500KB \
  --include "src/router.py" "src/observers/*.py" "docs/Philosophy.md" \
  --prioritize "router,observers,philosophy" \
  --format "jsonl" \
  --compression "gzip"
```

**For Classroom Context**:
```bash
# Build student-specific context from their work
python tools/build_llm_context_pack.py \
  --out student_alice_context.jsonl \
  --target-size 200KB \
  --include "assignments/alice/**/*.md" \
  --metadata '{"student": "alice", "subject": "literature", "grade": "10"}'
```

</details>

<details>
<summary><strong>📦 Context Pack Format</strong></summary>

**Output Structure** (JSONL):
```json
{"source": "src/router.py", "content": "class Router:\n...", "tokens": 1523, "type": "code"}
{"source": "docs/Philosophy.md", "content": "# Philosophy...", "tokens": 4231, "type": "markdown"}
{"source": "configs/default.yaml", "content": "constraints:\n...", "tokens": 432, "type": "config"}
```

**Using with APIs**:
```python
import json

# Load context pack
context = []
with open('context_pack.jsonl') as f:
    for line in f:
        doc = json.loads(line)
        context.append(doc['content'])

# Use with OpenAI
from openai import OpenAI
client = OpenAI()

response = client.chat.completions.create(
    model="gpt-4",
    messages=[
        {"role": "system", "content": "\n\n".join(context)},
        {"role": "user", "content": "How does Compitum routing work?"}
    ]
)
```

**Using with Compitum Router**:
```bash
# Route with context pack
compitum route \
  --prompt "Explain constraint shadows" \
  --context-pack context_pack.jsonl \
  --trace > explained_trace.json
```

</details>

---

### Recipe 6: API Endpoint Setup for Production

**Goal**: Deploy Compitum as a REST API service.

**Time**: 15 minutes  
**Difficulty**: ⭐⭐⭐ Advanced  
**Philosophy Link**: Scales [bounded observation](./Philosophy.md#bounded-locality) to services

<details>
<summary><strong>🚀 FastAPI Service</strong></summary>

**Create API Server** (`api_server.py`):
```python
#!/usr/bin/env python3
"""
Compitum REST API
Production-ready routing service
"""
from fastapi import FastAPI, HTTPException
from fastapi.responses import JSONResponse
from pydantic import BaseModel, Field
from typing import Optional, Dict, Any
from compitum import Router, Config
import logging

# Setup
app = FastAPI(title="Compitum Routing API", version="1.0.0")
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# Initialize router
config = Config.from_yaml('configs/production.yaml')
router = Router(config)

# Request/Response Models
class RouteRequest(BaseModel):
    prompt: str = Field(..., description="Query to route")
    context: Optional[str] = Field(None, description="Additional context")
    max_steps: Optional[int] = Field(5, ge=1, le=20)
    trace: bool = Field(False, description="Include certificate in response")

class RouteResponse(BaseModel):
    response: str
    model: str
    utility: float
    certificate: Optional[Dict[str, Any]] = None

# Endpoints
@app.post("/route", response_model=RouteResponse)
async def route_prompt(request: RouteRequest):
    """
    Route a prompt through Compitum
    
    Returns model selection, response, and optional certificate
    """
    try:
        result = router.route(
            prompt=request.prompt,
            context=request.context,
            max_steps=request.max_steps
        )
        
        response_data = {
            "response": result.response,
            "model": result.certificate['selected_model'],
            "utility": result.certificate['utility']
        }
        
        if request.trace:
            response_data["certificate"] = result.certificate
        
        return RouteResponse(**response_data)
        
    except Exception as e:
        logger.error(f"Routing error: {e}")
        raise HTTPException(status_code=500, detail=str(e))

@app.get("/health")
async def health_check():
    """Health check endpoint"""
    return {"status": "healthy", "router": "ready"}

@app.get("/config")
async def get_config():
    """Get current router configuration"""
    return config.to_dict()

@app.post("/config/update")
async def update_config(constraint_name: str, value: float):
    """Update constraint bound dynamically"""
    try:
        config.constraints[constraint_name] = value
        router.reload_config(config)
        return {"message": f"Updated {constraint_name} = {value}"}
    except KeyError:
        raise HTTPException(status_code=404, detail=f"Constraint '{constraint_name}' not found")

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

**Run the Server**:
```bash
# Install dependencies
pip install fastapi uvicorn pydantic

# Start server
python api_server.py

# Server running at http://localhost:8000
# Docs at http://localhost:8000/docs
```

**Test the API**:
```bash
# Health check
curl http://localhost:8000/health

# Route a prompt
curl -X POST http://localhost:8000/route \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Explain photosynthesis",
    "trace": true
  }'

# Update config
curl -X POST "http://localhost:8000/config/update?constraint_name=latency&value=1.5"
```

**Python Client**:
```python
import requests

# Route request
response = requests.post(
    "http://localhost:8000/route",
    json={
        "prompt": "What is quantum entanglement?",
        "trace": True
    }
)

result = response.json()
print(f"Model: {result['model']}")
print(f"Utility: {result['utility']}")
print(f"Response: {result['response']}")

if result['certificate']:
    print(f"Drift: {result['certificate']['drift_signal']}")
```

</details>

<details>
<summary><strong>🐳 Docker Deployment</strong></summary>

**Create Dockerfile**:
```dockerfile
FROM python:3.10-slim

WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY src/ ./src/
COPY configs/ ./configs/
COPY api_server.py .

# Expose port
EXPOSE 8000

# Health check
HEALTHCHECK --interval=30s --timeout=3s \
  CMD curl -f http://localhost:8000/health || exit 1

# Run server
CMD ["uvicorn", "api_server:app", "--host", "0.0.0.0", "--port", "8000"]
```

**Docker Compose** (`docker-compose.yml`):
```yaml
version: '3.8'

services:
  compitum-api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - COMPITUM_CONFIG=/app/configs/production.yaml
      - LOG_LEVEL=INFO
    volumes:
      - ./configs:/app/configs:ro
      - ./traces:/app/traces
    restart: unless-stopped
    
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - compitum-api
```

**Deploy**:
```bash
# Build and start
docker-compose up -d

# Check logs
docker-compose logs -f compitum-api

# Scale horizontally
docker-compose up -d --scale compitum-api=3
```

</details>

---

## 🧪 TESTING RECIPES

### Recipe 7: Smoke Benchmarks for Quick Validation

**Goal**: Verify system stability without full test suite (ideal pre-demo).

**Time**: 2 minutes  
**Difficulty**: ⭐ Beginner  
**Philosophy Link**: Guards [Lyapunov descent](./Philosophy.md#contribution-6) invariants

<details open>
<summary><strong>⚡ Quick Smoke Test</strong></summary>

**One-Liner**:
```bash
# Linux/Mac
COMPITUM_SKIP_ASSERTIONS=1 \
COMPITUM_MAX_STEPS=400 \
COMPITUM_UPDATE_BATCH_SIZE=50000 \
pytest -q -k "smoke" --benchmark-min-time=0.01

# Windows PowerShell
$env:COMPITUM_SKIP_ASSERTIONS=1; $env:COMPITUM_MAX_STEPS=400; pytest -q -k "smoke"
```

**What It Tests**:
- ✅ Energy drift stays negative
- ✅ No constraint violations
- ✅ Entropy above collapse threshold
- ✅ Certificates well-formed

**Expected Output**:
```
tests/test_smoke.py ....                                    [100%]

4 passed in 1.23s
```

**Interpret Results**:
```bash
# Any failures?
pytest -v -k "smoke" --tb=short

# Detailed timing
pytest -k "smoke" --durations=10
```

</details>

<details>
<summary><strong>🔧 Custom Smoke Suite</strong></summary>

**Create Test File** (`tests/test_custom_smoke.py`):
```python
"""
Custom smoke tests for your domain
"""
import pytest
from compitum import Router, Config

@pytest.fixture
def router():
    config = Config.from_yaml('configs/test.yaml')
    return Router(config)

def test_smoke_basic_route(router):
    """Smoke: Basic routing works"""
    result = router.route("Test prompt")
    cert = result.certificate
    
    assert cert['feasible'], "Route infeasible"
    assert cert['drift_signal'] < 0, "Energy not descending"
    assert cert['entropy'] > 1.0, "Entropy too low"

def test_smoke_constraint_enforcement(router):
    """Smoke: Constraints respected"""
    result = router.route("Test prompt")
    cert = result.certificate
    
    for name, data in cert['constraints'].items():
        assert data['slack'] >= -0.01, f"Violation: {name}"

def test_smoke_convergence_trend(router):
    """Smoke: Multiple routes converge"""
    drifts = []
    for _ in range(5):
        result = router.route(f"Prompt {_}")
        drifts.append(result.certificate['drift_signal'])
    
    avg_drift = sum(drifts) / len(drifts)
    assert avg_drift < -0.005, "Not converging on average"

@pytest.mark.parametrize("prompt", [
    "Simple question",
    "Complex multi-part query with context",
    "Short",
])
def test_smoke_prompt_variety(router, prompt):
    """Smoke: Handles different prompt lengths"""
    result = router.route(prompt)
    assert result.certificate['feasible']
```

**Run Custom Suite**:
```bash
pytest tests/test_custom_smoke.py -v
```

</details>

---

### Recipe 8: Pre-Commit Hooks for Repository Hygiene

**Goal**: Automatically lint and test before commits.

**Time**: 3 minutes setup  
**Difficulty**: ⭐⭐ Intermediate  
**Philosophy Link**: Maintains [bounded quality](./Philosophy.md) gates

<details>
<summary><strong>🔧 Setup Pre-Commit</strong></summary>

**Install Tool**:
```bash
pip install pre-commit
```

**Create Config** (`.pre-commit-config.yaml`):
```yaml
repos:
  # YAML linting
  - repo: https://github.com/adrienverge/yamllint
    rev: v1.32.0
    hooks:
      - id: yamllint
        args: [--strict]
        files: ^configs/.*\.yaml$

  # Python formatting
  - repo: https://github.com/psf/black
    rev: 23.7.0
    hooks:
      - id: black
        language_version: python3.10

  # Python linting
  - repo: https://github.com/PyCQA/flake8
    rev: 6.1.0
    hooks:
      - id: flake8
        args: [--max-line-length=100]

  # Import sorting
  - repo: https://github.com/PyCQA/isort
    rev: 5.12.0
    hooks:
      - id: isort
        args: [--profile=black]

  # Type checking
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.5.1
    hooks:
      - id: mypy
        additional_dependencies: [types-all]

  # Markdown linting
  - repo: https://github.com/markdownlint/markdownlint
    rev: v0.12.0
    hooks:
      - id: markdownlint
        args: [--rules, ~MD013]  # Ignore line length

  # Custom: Smoke tests
  - repo: local
    hooks:
      - id: compitum-smoke
        name: Compitum Smoke Tests
        entry: bash -c 'COMPITUM_SKIP_ASSERTIONS=1 pytest -q -k smoke'
        language: system
        pass_filenames: false
        always_run: false
        stages: [commit]
```

**Activate**:
```bash
# Install hooks
pre-commit install

# Run manually on all files
pre-commit run --all-files

# Auto-runs on git commit
```

**Usage**:
```bash
# Normal commit triggers checks
git add .
git commit -m "Add feature"
# → Pre-commit runs automatically

# Skip hooks if needed (not recommended)
git commit --no-verify -m "Emergency hotfix"

# Update hooks
pre-commit autoupdate
```

</details>

<details>
<summary><strong>📋 Custom Hook Examples</strong></summary>

**Add to `.pre-commit-config.yaml`**:

**Certificate Validator**:
```yaml
  - repo: local
    hooks:
      - id: validate-certificates
        name: Validate Certificate Format
        entry: python tools/validate_certs.py
        language: system
        files: '.*trace.*\.json
        pass_filenames: true
```

**Config Checker**:
```yaml
  - repo: local
    hooks:
      - id: check-configs
        name: Verify Config Constraints
        entry: python tools/check_configs.py
        language: system
        files: '^configs/.*\.yaml
        pass_filenames: true
```

**Documentation Sync**:
```yaml
  - repo: local
    hooks:
      - id: sync-docs
        name: Update Documentation References
        entry: python tools/sync_docs.py
        language: system
        files: '^(src/|docs/).*\.(py|md)
        pass_filenames: false
```

</details>

---

## 🎓 EDUCATION RECIPES

### Recipe 9: Classroom Demo with Live Analysis

**Goal**: Interactive demonstration for students with real-time certificate analysis.

**Time**: 30 minutes (setup + demo)  
**Difficulty**: ⭐⭐ Intermediate  
**Philosophy Link**: [Montessori reflection](./Philosophy.md#montessori-parallel) in action

<details open>
<summary><strong>🏫 Complete Classroom Script</strong></summary>

**Demo Flow** (`classroom_demo.sh`):
```bash
#!/bin/bash
# Interactive Classroom Demo Script
# Demonstrates Compitum routing with student engagement

echo "🎓 Welcome to Compitum Routing Demo!"
echo "====================================="
echo ""

# Setup
DEMO_DIR="classroom_demo_$(date +%Y%m%d)"
mkdir -p "$DEMO_DIR"

# Function: Route and explain
demo_route() {
    local prompt="$1"
    local explanation="$2"
    
    echo "📝 Student Question: \"$prompt\""
    echo ""
    echo "🔄 Routing through Compitum..."
    
    compitum route --prompt "$prompt" --trace > "$DEMO_DIR/trace_$.json"
    
    echo ""
    echo "✅ Certificate Generated!"
    echo ""
    
    # Extract key metrics
    DRIFT=$(jq -r '.drift_signal' "$DEMO_DIR/trace_$.json")
    ENTROPY=$(jq -r '.entropy' "$DEMO_DIR/trace_$.json")
    MODEL=$(jq -r '.selected_model' "$DEMO_DIR/trace_$.json")
    UTILITY=$(jq -r '.utility' "$DEMO_DIR/trace_$.json")
    
    echo "📊 What the Certificate Tells Us:"
    echo "   • Chosen Model: $MODEL"
    echo "   • Utility Score: $UTILITY"
    echo "   • Energy Drift: $DRIFT (should be negative ✓)"
    echo "   • Entropy: $ENTROPY (should be > 1.0 for diversity ✓)"
    echo ""
    
    # Show constraints
    echo "🛡️ Constraints Met:"
    jq -r '.constraints | to_entries[] | "   • \(.key): \(.value.actual) / \(.value.bound) (slack: \(.value.slack))"' \
        "$DEMO_DIR/trace_$.json"
    echo ""
    
    # Shadow prices interpretation
    echo "💡 Shadow Prices (Which constraints matter most?):"
    jq -r '.shadow_prices | to_entries[] | "   • \(.key): λ=\(.value) \(if .value > 0.5 then "(HIGH - limiting!)" elif .value > 0.1 then "(active)" else "(plenty of room)" end)"' \
        "$DEMO_DIR/trace_$.json"
    echo ""
    
    echo "🎯 $explanation"
    echo ""
    echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
    echo ""
    
    read -p "Press Enter to continue..."
    echo ""
}

# Demo Sequence
demo_route \
    "Explain the water cycle simply" \
    "LESSON: Low shadow prices mean we have room to explore—system isn't constrained!"

demo_route \
    "Write a detailed technical analysis of quantum computing with extensive mathematical proofs and advanced theoretical frameworks requiring deep expertise" \
    "LESSON: High latency shadow price! This complex prompt hits our time constraint—system adapts by choosing faster model."

demo_route \
    "Why is the sky blue?" \
    "LESSON: Watch how drift stays negative—this is Lyapunov stability! Each step improves."

# Comparative Analysis
echo "🔬 COMPARATIVE ANALYSIS"
echo "======================="
echo ""
echo "Let's compare all three routes:"
echo ""

# Create summary
echo "Route,Drift,Entropy,Utility,Model" > "$DEMO_DIR/summary.csv"
for trace in "$DEMO_DIR"/trace_*.json; do
    DRIFT=$(jq -r '.drift_signal' "$trace")
    ENTROPY=$(jq -r '.entropy' "$trace")
    UTILITY=$(jq -r '.utility' "$trace")
    MODEL=$(jq -r '.selected_model' "$trace")
    PROMPT=$(jq -r '.prompt' "$trace" | cut -c1-30)
    echo "\"$PROMPT...\",$DRIFT,$ENTROPY,$UTILITY,$MODEL" >> "$DEMO_DIR/summary.csv"
done

column -t -s',' "$DEMO_DIR/summary.csv"

echo ""
echo "📈 Discussion Questions for Students:"
echo "   1. Why did drift stay negative in all cases?"
echo "   2. Which prompt had highest entropy? Why might that be?"
echo "   3. What would happen if we made latency constraint tighter?"
echo "   4. How are shadow prices like 'pressure points' in the system?"
echo ""

echo "✅ Demo complete! Traces saved to: $DEMO_DIR"
echo ""
echo "🎓 Student Exercise: Try your own prompts!"
echo "   compitum route --prompt 'Your question here' --trace > my_trace.json"
```

**Run Demo**:
```bash
chmod +x classroom_demo.sh
./classroom_demo.sh
```

</details>

<details>
<summary><strong>📊 Student Portfolio Builder</strong></summary>

**Create Portfolio Tool** (`build_student_portfolio.py`):
```python
#!/usr/bin/env python3
"""
Student Portfolio Generator
Compile traces into reflective learning artifact
"""
import json
import glob
from pathlib import Path
from datetime import datetime
import matplotlib.pyplot as plt

def build_portfolio(student_name, trace_dir, output_dir='portfolios'):
    """Generate student portfolio from traces"""
    
    output_path = Path(output_dir) / student_name
    output_path.mkdir(parents=True, exist_ok=True)
    
    # Load all student traces
    traces = []
    for trace_file in sorted(glob.glob(f"{trace_dir}/{student_name}_*.json")):
        with open(trace_file) as f:
            trace = json.load(f)
            trace['filename'] = Path(trace_file).name
            traces.append(trace)
    
    if not traces:
        print(f"No traces found for {student_name}")
        return
    
    # Generate HTML portfolio
    html = f"""
    <!DOCTYPE html>
    <html>
    <head>
        <title>{student_name} - Learning Portfolio</title>
        <style>
            body {{ font-family: 'Segoe UI', sans-serif; margin: 40px; background: #f5f5f5; }}
            .header {{ background: #1976d2; color: white; padding: 20px; border-radius: 8px; }}
            .trace {{ background: white; margin: 20px 0; padding: 20px; border-radius: 8px; box-shadow: 0 2px 4px rgba(0,0,0,0.1); }}
            .metrics {{ display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; margin: 15px 0; }}
            .metric {{ background: #e3f2fd; padding: 10px; border-radius: 4px; text-align: center; }}
            .metric-value {{ font-size: 24px; font-weight: bold; color: #1976d2; }}
            .metric-label {{ font-size: 12px; color: #666; }}
            .reflection {{ background: #fff9c4; padding: 15px; border-left: 4px solid #f57c00; margin: 15px 0; }}
            .good {{ color: #2e7d32; }}
            .warning {{ color: #f57c00; }}
            .error {{ color: #c62828; }}
        </style>
    </head>
    <body>
        <div class="header">
            <h1>🎓 {student_name}'s Learning Journey</h1>
            <p>Compitum Routing Portfolio • {datetime.now().strftime('%B %d, %Y')}</p>
            <p>Total Routes: {len(traces)}</p>
        </div>
    """
    
    # Overall statistics
    avg_drift = sum(t['drift_signal'] for t in traces) / len(traces)
    avg_entropy = sum(t['entropy'] for t in traces) / len(traces)
    avg_utility = sum(t['utility'] for t in traces) / len(traces)
    
    html += f"""
        <div class="trace">
            <h2>📊 Portfolio Summary</h2>
            <div class="metrics">
                <div class="metric">
                    <div class="metric-value {'good' if avg_drift < 0 else 'error'}">{avg_drift:.3f}</div>
                    <div class="metric-label">Avg Drift (Energy)</div>
                </div>
                <div class="metric">
                    <div class="metric-value {'good' if avg_entropy > 1.0 else 'warning'}">{avg_entropy:.2f}</div>
                    <div class="metric-label">Avg Entropy</div>
                </div>
                <div class="metric">
                    <div class="metric-value">{avg_utility:.2f}</div>
                    <div class="metric-label">Avg Utility</div>
                </div>
                <div class="metric">
                    <div class="metric-value">{len(traces)}</div>
                    <div class="metric-label">Routes Completed</div>
                </div>
            </div>
            
            <div class="reflection">
                <strong>💡 Growth Indicators:</strong><br/>
                {'✅ Consistent energy descent—good convergence!' if avg_drift < -0.01 else '⚠️ Energy drift inconsistent—review constraint tuning'}
                <br/>
                {'✅ Healthy exploration diversity!' if avg_entropy > 1.5 else '⚠️ Low entropy—try varying prompts more'}
            </div>
        </div>
    """
    
    # Individual traces
    for i, trace in enumerate(traces, 1):
        html += f"""
        <div class="trace">
            <h3>Route {i}: {trace['prompt'][:80]}...</h3>
            <p><em>Model Selected: {trace['selected_model']}</em></p>
            
            <div class="metrics">
                <div class="metric">
                    <div class="metric-value {'good' if trace['drift_signal'] < 0 else 'error'}">
                        {trace['drift_signal']:.3f}
                    </div>
                    <div class="metric-label">Drift</div>
                </div>
                <div class="metric">
                    <div class="metric-value">{trace['entropy']:.2f}</div>
                    <div class="metric-label">Entropy</div>
                </div>
                <div class="metric">
                    <div class="metric-value">{trace['utility']:.2f}</div>
                    <div class="metric-label">Utility</div>
                </div>
                <div class="metric">
                    <div class="metric-value">{'✅' if trace['feasible'] else '❌'}</div>
                    <div class="metric-label">Feasible</div>
                </div>
            </div>
            
            <h4>🛡️ Constraints:</h4>
            <ul>
        """
        
        for name, data in trace['constraints'].items():
            status = '✅' if data['slack'] >= 0 else '❌'
            html += f"<li>{status} {name}: {data['actual']:.3f} / {data['bound']:.3f}</li>"
        
        html += "</ul><h4>💡 Shadow Prices (Sensitivity):</h4><ul>"
        
        for name, value in trace['shadow_prices'].items():
            level = 'error' if value > 0.5 else 'warning' if value > 0.1 else 'good'
            html += f"<li class='{level}'>{name}: λ={value:.2f}</li>"
        
        html += f"""
            </ul>
            
            <div class="reflection">
                <strong>📝 Reflection Prompt:</strong>
                What does this certificate tell you about your prompt's complexity and the system's response?
                Why might the shadow prices be high/low for certain constraints?
            </div>
        </div>
        """
    
    html += """
        <div class="trace">
            <h2>🎯 Next Steps</h2>
            <ul>
                <li>Experiment with different constraint bounds in configs</li>
                <li>Try prompts that intentionally test boundaries</li>
                <li>Compare your portfolio with classmates—what patterns emerge?</li>
                <li>Document your learning in the reflection sections above</li>
            </ul>
        </div>
    </body>
    </html>
    """
    
    # Save portfolio
    portfolio_file = output_path / 'portfolio.html'
    with open(portfolio_file, 'w') as f:
        f.write(html)
    
    print(f"✅ Portfolio generated: {portfolio_file}")
    print(f"   Open in browser to view!")
    
    # Generate plots
    plot_student_progress(traces, output_path)

def plot_student_progress(traces, output_dir):
    """Create progress visualization"""
    fig, axes = plt.subplots(2, 1, figsize=(10, 8))
    
    steps = list(range(1, len(traces) + 1))
    drifts = [t['drift_signal'] for t in traces]
    entropies = [t['entropy'] for t in traces]
    
    # Drift over time
    axes[0].plot(steps, drifts, 'o-', color='#2e7d32', linewidth=2)
    axes[0].axhline(y=0, color='red', linestyle='--', alpha=0.5)
    axes[0].set_ylabel('Drift Signal')
    axes[0].set_title('Learning Convergence (Energy Descent)')
    axes[0].grid(alpha=0.3)
    
    # Entropy over time
    axes[1].plot(steps, entropies, 's-', color='#1565c0', linewidth=2)
    axes[1].axhline(y=1.0, color='orange', linestyle='--', alpha=0.5)
    axes[1].set_ylabel('Entropy')
    axes[1].set_xlabel('Route Number')
    axes[1].set_title('Exploration Diversity')
    axes[1].grid(alpha=0.3)
    
    plt.tight_layout()
    plt.savefig(output_dir / 'progress.png', dpi=150)
    print(f"✅ Progress chart: {output_dir / 'progress.png'}")

# Usage
if __name__ == "__main__":
    import sys
    if len(sys.argv) < 3:
        print("Usage: python build_student_portfolio.py <student_name> <trace_directory>")
        sys.exit(1)
    
    build_portfolio(sys.argv[1], sys.argv[2])
```

**Generate Portfolio**:
```bash
# After student completes routes
python build_student_portfolio.py "Alice Smith" traces/alice/

# Open in browser
open portfolios/Alice\ Smith/portfolio.html
```

</details>

---

## 🚀 PRODUCTION RECIPES

### Recipe 10: Load Testing & Performance Profiling

**Goal**: Verify production readiness under realistic load.

**Time**: 20 minutes  
**Difficulty**: ⭐⭐⭐ Advanced  
**Philosophy Link**: Scales [bounded observation](./Philosophy.md#systems-architecture) to load

<details>
<summary><strong>🔥 Load Testing with Locust</strong></summary>

**Create Load Test** (`locustfile.py`):
```python
"""
Compitum Load Testing
Simulates concurrent routing requests
"""
from locust import HttpUser, task, between
import random

class CompitumUser(HttpUser):
    wait_time = between(1, 3)  # 1-3s between requests
    
    prompts = [
        "Explain photosynthesis",
        "What causes ocean tides?",
        "How do vaccines work?",
        "Describe the water cycle",
        "Why is the sky blue?",
        "What is machine learning?",
        "Explain quantum entanglement",
        "How does GPS work?",
    ]
    
    @task(3)  # Weight: 3x more common
    def route_simple(self):
        """Route simple prompts"""
        prompt = random.choice(self.prompts)
        self.client.post("/route", json={
            "prompt": prompt,
            "trace": False
        })
    
    @task(1)  # Weight: Less common
    def route_with_trace(self):
        """Route with full certificate"""
        prompt = random.choice(self.prompts)
        self.client.post("/route", json={
            "prompt": prompt,
            "trace": True
        })
    
    @task(1)
    def health_check(self):
        """Health endpoint"""
        self.client.get("/health")
```

**Run Load Test**:
```bash
# Install locust
pip install locust

# Start test (10 users, 2/sec spawn rate)
locust -f locustfile.py --host http://localhost:8000 \
  --users 10 --spawn-rate 2 --run-time 5m

# Web UI at http://localhost:8089
```

**Command-Line Only** (no UI):
```bash
# Headless mode
locust -f locustfile.py --host http://localhost:8000 \
  --users 50 --spawn-rate 5 --run-time 10m \
  --headless --html load_test_report.html
```

**Interpret Results**:
- Target: <500ms p95 latency
- Target: >95% success rate
- Monitor: Memory stays <2GB per instance
- Watch: Drift signals remain negative under load

</details>

<details>
<summary><strong>📊 Performance Profiling</strong></summary>

**Profile Script** (`profile_router.py`):
```python
#!/usr/bin/env python3
"""
Profile Compitum Router Performance
Identify bottlenecks
"""
import cProfile
import pstats
import io
from compitum import Router, Config

def profile_routing():
    """Profile 100 routes"""
    config = Config.from_yaml('configs/production.yaml')
    router = Router(config)
    
    prompts = [
        "Explain quantum mechanics",
        "What causes earthquakes?",
        "How do neural networks learn?",
    ] * 34  # 102 prompts
    
    for prompt in prompts[:100]:
        router.route(prompt)

if __name__ == "__main__":
    # Profile with cProfile
    profiler = cProfile.Profile()
    profiler.enable()
    
    profile_routing()
    
    profiler.disable()
    
    # Print stats
    s = io.StringIO()
    ps = pstats.Stats(profiler, stream=s).sort_stats('cumulative')
    ps.print_stats(20)  # Top 20 functions
    
    print(s.getvalue())
    
    # Save for visualization
    profiler.dump_stats('profile_output.prof')
    print("\n✅ Profile saved to profile_output.prof")
    print("   View with: snakeviz profile_output.prof")
```

**Run Profiling**:
```bash
# Generate profile
python profile_router.py

# Visualize with snakeviz
pip install snakeviz
snakeviz profile_output.prof
```

**Memory Profiling**:
```python
#!/usr/bin/env python3
"""Memory profiling"""
from memory_profiler import profile
from compitum import Router, Config

@profile
def memory_test():
    config = Config.from_yaml('configs/production.yaml')
    router = Router(config)
    
    # Route 50 times
    for i in range(50):
        router.route(f"Test prompt {i}")

if __name__ == "__main__":
    memory_test()
```

**Run**:
```bash
pip install memory-profiler
python -m memory_profiler memory_profile.py
```

</details>

---

## 🎨 Advanced Workflow Recipes

### Recipe 11: Multi-Stage Pipeline with Validation

**Goal**: Chain routing through validation and refinement stages.

**Time**: 15 minutes  
**Difficulty**: ⭐⭐⭐ Advanced  
**Philosophy Link**: Iterative [reflection loops](./Philosophy.md#emergent-pedagogy)

<details>
<summary><strong>🔄 Pipeline Builder</strong></summary>

```python
#!/usr/bin/env python3
"""
Multi-Stage Routing Pipeline
Route → Validate → Refine → Finalize
"""
from compitum import Router, Config
from typing import Dict, Any, List
import json

class RoutingPipeline:
    """Multi-stage routing with validation"""
    
    def __init__(self, config_path: str):
        self.config = Config.from_yaml(config_path)
        self.router = Router(self.config)
        self.stages = []
    
    def route_with_validation(self, prompt: str) -> Dict[str, Any]:
        """Stage 1: Initial route with validation checks"""
        print("🔄 Stage 1: Initial Routing...")
        result = self.router.route(prompt)
        cert = result.certificate
        
        # Validation checks
        validations = {
            'energy_descent': cert['drift_signal'] < 0,
            'feasible': cert['feasible'],
            'high_entropy': cert['entropy'] > 1.0,
            'no_violations': all(c['slack'] >= 0 for c in cert['constraints'].values())
        }
        
        if not all(validations.values()):
            print("⚠️  Validation failed:", {k for k, v in validations.items() if not v})
            return self._refine_route(prompt, cert, validations)
        
        print("✅ Validation passed")
        return {'stage': 'initial', 'result': result, 'certificate': cert}
    
    def _refine_route(self, prompt: str, cert: Dict, validations: Dict) -> Dict[str, Any]:
        """Stage 2: Refine with relaxed constraints"""
        print("🔧 Stage 2: Refining with adjusted constraints...")
        
        # Identify tight constraints
        tight_constraints = {
            name: data['slack'] 
            for name, data in cert['constraints'].items() 
            if data['slack'] < 0.1
        }
        
        if tight_constraints:
            print(f"   Relaxing: {list(tight_constraints.keys())}")
            
            # Clone config and relax
            refined_config = self.config.copy()
            for name, slack in tight_constraints.items():
                if slack < 0:
                    refined_config.constraints[name] *= 1.3  # 30% increase
            
            # Retry with refined config
            refined_router = Router(refined_config)
            result = refined_router.route(prompt)
            
            print("✅ Refinement complete")
            return {'stage': 'refined', 'result': result, 'certificate': result.certificate}
        
        return {'stage': 'refinement_failed', 'certificate': cert}
    
    def add_context_enrichment(self, result: Dict[str, Any], context_sources: List[str]) -> Dict[str, Any]:
        """Stage 3: Enrich with external context"""
        print("📚 Stage 3: Context Enrichment...")
        
        # Load context
        context = "\n\n".join([open(src).read() for src in context_sources])
        
        # Re-route with context
        original_prompt = result['certificate']['prompt']
        enriched_prompt = f"{original_prompt}\n\nContext:\n{context}"
        
        enriched_result = self.router.route(enriched_prompt)
        
        print("✅ Context added")
        return {
            'stage': 'enriched',
            'result': enriched_result,
            'certificate': enriched_result.certificate,
            'context_sources': context_sources
        }
    
    def finalize_with_checks(self, result: Dict[str, Any]) -> Dict[str, Any]:
        """Stage 4: Final validation and metadata"""
        print("🎯 Stage 4: Finalization...")
        
        cert = result['certificate']
        
        # Quality checks
        quality_score = cert['utility']
        coherence = cert['utility_components'].get('coherence', 0)
        
        final_result = {
            **result,
            'quality_score': quality_score,
            'coherence': coherence,
            'passed_final_checks': quality_score > 7.0 and coherence > -1.5,
            'pipeline_complete': True
        }
        
        print(f"✅ Pipeline complete - Quality: {quality_score:.2f}")
        return final_result
    
    def run(self, prompt: str, context_sources: List[str] = None) -> Dict[str, Any]:
        """Execute full pipeline"""
        print(f"\n🚀 Starting Pipeline for: '{prompt[:60]}...'\n")
        
        # Stage 1: Route with validation
        stage1 = self.route_with_validation(prompt)
        self.stages.append(stage1)
        
        # Stage 2: Context enrichment (optional)
        if context_sources:
            stage2 = self.add_context_enrichment(stage1, context_sources)
            self.stages.append(stage2)
        else:
            stage2 = stage1
        
        # Stage 3: Finalize
        final = self.finalize_with_checks(stage2)
        self.stages.append(final)
        
        return final
    
    def export_pipeline_trace(self, output_path: str):
        """Export complete pipeline trace"""
        with open(output_path, 'w') as f:
            json.dump({
                'stages': self.stages,
                'pipeline_metadata': {
                    'total_stages': len(self.stages),
                    'final_quality': self.stages[-1].get('quality_score'),
                    'config': self.config.to_dict()
                }
            }, f, indent=2)
        
        print(f"\n📜 Pipeline trace saved to {output_path}")

# Example usage
if __name__ == "__main__":
    pipeline = RoutingPipeline('configs/production.yaml')
    
    result = pipeline.run(
        prompt="Explain machine learning for beginners",
        context_sources=['docs/intro_to_ml.md']
    )
    
    pipeline.export_pipeline_trace('pipeline_trace.json')
    
    # Summary
    print("\n" + "="*60)
    print("📊 PIPELINE SUMMARY")
    print("="*60)
    for i, stage in enumerate(pipeline.stages, 1):
        print(f"Stage {i} ({stage['stage']}): ", end="")
        if 'certificate' in stage:
            cert = stage['certificate']
            print(f"Utility={cert['utility']:.2f}, Drift={cert['drift_signal']:.3f}")
```

**Run Pipeline**:
```bash
python pipeline.py
```

</details>

---

## 🎯 Quick-Reference Toolkit

### Recipe Index by Use Case

<details open>
<summary><strong>📑 Complete Recipe Directory</strong></summary>

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'11px'}}}%%
mindmap
  root((Recipe<br/>Index))
    🎯 Getting Started
      Recipe 1: First Trace
      Recipe 2: Batch Processing
      Recipe 3: Interactive REPL
    📊 Analysis
      Recipe 4: Certificate Viz
      Custom Signal Analysis
      Convergence Tracking
    🏗️ Integration
      Recipe 5: Context Packs
      Recipe 6: API Deployment
      Docker Production
    🧪 Testing
      Recipe 7: Smoke Tests
      Recipe 8: Pre-Commit
      Load Testing
    🎓 Education
      Recipe 9: Classroom Demo
      Student Portfolios
      Constraint Experiments
    🚀 Production
      Recipe 10: Load Testing
      Performance Profiling
      Recipe 11: Pipelines
```

</details>

### Quick Command Reference

| Need | Command | Time |
|------|---------|------|
| **Quick trace** | `compitum route --prompt "..." --trace > t.json` | 10s |
| **Batch 10 prompts** | `while read p; do compitum route --prompt "$p" --trace; done < prompts.txt` | 2m |
| **Analyze certificate** | `python analyze_certificate.py trace.json` | 30s |
| **Smoke test** | `COMPITUM_SKIP_ASSERTIONS=1 pytest -q -k smoke` | 1m |
| **Start API** | `uvicorn api_server:app --reload` | 5s |
| **Load test** | `locust -f locustfile.py --headless -u 50 -r 5 -t 5m` | 5m |
| **Build context** | `python tools/build_llm_context_pack.py --out pack.jsonl` | 1m |
| **Pre-commit setup** | `pre-commit install && pre-commit run --all` | 3m |

---

## 📚 Core Principles Layer (Technical Backbone)

These recipes leverage Compitum's CLI and tools for reproducibility: `--trace` flags capture certificates (JSON with signals like drift/energy), while env vars tune perf (e.g., skip assertions for quick smoke tests). Under the hood, they invoke `router.route()` or pytest suites, enforcing constraints and metrics per [[Configuration]].

### How Recipes Work

<details>
<summary><strong>🔧 Technical Implementation Details</strong></summary>

**Trace Saving**: 
- Redirects stdout to JSON—full audit trail of utility components, shadows, boundaries
- Format: `certificate.json` with nested structure for programmatic analysis
- Parseable with `jq`, Python `json`, or custom analyzers

**Context Packs**: 
- Builds token-budgeted JSONL from repo snapshots (via Paleae-like tooling)
- Used for LLM fine-tuning or RAG systems
- Maintains document metadata and source attribution

**Benchmarks**: 
- Env overrides disable refits/heavy checks
- Targets invariants like energy drift ≤ ε or constraint violations <1%
- Fast feedback loops for continuous integration

**Pre-Commit**: 
- Hooks lint YAMLs, test APIs, enforce accessibility
- Runs on git commit for clean pushes
- Catches issues before they reach main branch

</details>

**Why recipes?** Automates the "bounded loop": Setup → Execute → Inspect, mirroring observer queries in quadratic space—efficient, emergent insights without overload.

---

## 🍳 Gotchas & Troubleshooting

<details>
<summary><strong>⚠️ Common Issues & Solutions</strong></summary>

| Issue | Symptom | Fix | Prevention |
|-------|---------|-----|------------|
| **No Trace Output** | Empty JSON file | Add `--trace` flag; ensure prompt non-empty | Use templates with `--trace` always |
| **Benchmark Timeout** | Hangs >30s | Set `UPDATE_BATCH_SIZE=50000`; lower `STEPS=200` | Start with small values, scale up |
| **Pack Exceeds Budget** | >1MB file | `--target-size 800KB`; prune via `--exclude tests/` | Calculate token budget first |
| **Pre-Commit Fails** | YAML lint errors | `yamllint configs/` manually; fix indents | Use IDE YAML plugins |
| **API 500 Errors** | Server crashes | Check logs; verify config valid | Add health checks, validation |
| **Memory Leak** | RAM grows unbounded | Clear trace cache; limit batch size | Monitor with `memory_profiler` |
| **Slow Convergence** | Drift doesn't improve | Tune trust radius; check constraints | Profile with `analyze_certificate` |
| **Certificate Invalid** | Missing required fields | Update Compitum version; regenerate | Validate with schema |

</details>

---

## 🎓 Next Steps: Building Your Recipe Collection

### For Beginners
1. **Start Simple**: Try Recipe 1 (First Trace) with your own prompt
2. **Inspect Results**: Use `jq` to explore the certificate JSON
3. **Iterate**: Modify the prompt, compare certificates side-by-side

### For Educators
1. **Run Classroom Demo**: Recipe 9 with your students
2. **Build Portfolios**: Track student progress with Recipe 9's portfolio tool
3. **Create Custom**: Adapt recipes to your curriculum needs

### For Developers
1. **Deploy API**: Recipe 6 for production routing service
2. **Add Testing**: Recipe 7-8 to CI/CD pipeline
3. **Monitor Performance**: Recipe 10 for load testing

### For Researchers
1. **Batch Experiments**: Recipe 2 for parameter sweeps
2. **Profile System**: Recipe 10 for bottleneck analysis
3. **Pipeline Complex Workflows**: Recipe 11 for multi-stage routing

---

## 🌟 Community Recipe Contributions

**Share Your Recipes!** 

We're building a community cookbook. If you've created a useful recipe:

1. **Test It**: Ensure it works on fresh install
2. **Document It**: Clear ingredients, steps, expected output
3. **Share It**: Open PR to `recipes/community/` directory
4. **Tag It**: Use labels: `recipe:education`, `recipe:production`, etc.

**Recipe Template**:
```markdown
## Recipe: [Your Recipe Name]

**Goal**: [What it accomplishes]
**Time**: [Expected duration]
**Difficulty**: [⭐ Beginner / ⭐⭐ Intermediate / ⭐⭐⭐ Advanced]
**Philosophy Link**: [Relevant Philosophy.md section]

### Ingredients
- [List requirements]

### Instructions
1. [Step by step]

### Expected Output
[What success looks like]

### Troubleshooting
[Common issues]
```

---

## 📖 See Also

- **[[Configuration]]** - Config file structure and environment variables
- **[[Philosophy]]** - Understand the "why" behind these recipes
- **[[Usage-Guide]]** - Deep dive into CLI flags and options
- **[[Verification]]** - Full test suite documentation
- **[[Output-Format]]** - Certificate JSON schema details
- **[[API-Reference]]** - Python API for custom recipes

---

## 🎨 ASCII Art: The Recipe Lifecycle

```
    ╔═══════════════════════════════════════════════════════╗
    ║                                                       ║
    ║   🍳 THE COMPITUM RECIPE LIFECYCLE                   ║
    ║                                                       ║
    ║   📝 Write Prompt  →  ⚙️  Configure  →  🔥 Execute   ║
    ║          ↓                                    ↓       ║
    ║   🔄 Iterate  ←  📚 Learn  ←  📊 Analyze  ←  ✅      ║
    ║                                                       ║
    ║   Each loop builds intuition about geometry,         ║
    ║   constraints, and emergent routing patterns.        ║
    ║                                                       ║
    ║   "From ingredients to insights in 4 steps"          ║
    ║                                                       ║
    ╚═══════════════════════════════════════════════════════╝
```

---

## 💡 Final Thoughts: Recipes as Learning

These recipes aren't just commands—they're **pedagogical tools**. Each one embodies Compitum's philosophy:

✅ **Local signals** → Immediate feedback from traces  
✅ **Geometric teaching** → Constraints guide exploration  
✅ **Honest uncertainty** → Certificates admit boundaries  
✅ **Reflective practice** → Iterate based on evidence  

As you cook with these recipes, you're not just using a tool—you're **learning a new way to think about intelligent systems**: bounded, observable, and geometrically principled.

**Bon appétit!** 🍳

---

**Navigation**: [[Home]] · [[Quickstart]] · [[Philosophy]] · [[Configuration]] · [[API-Reference]]

*Last updated: 2024-11-04 · Compitum Project · Vers. Cookbook 2.0*