# Cookbook: Ready-to-Run Recipes for Compitum Tasks

> **Quick-Scan Infobox**  
> | Aspect | Details |  
> |--------|---------|  
> | **Target User** | Educators preparing demonstrations, developers integrating components—basic command-line and Python knowledge assumed. |  
> | **Core Goal** | Provide steps for common tasks, from single routes to performance checks, with focus on inspection and adjustment. |  
> | **Time to First Recipe** | 1 minute: Copy a command, run it in the terminal. |  
> | **Key Analogy** | A set of prepared instructions: Select based on need, follow sequentially, review results to understand adjustments. |  
> | **Customization Tip** | Replace placeholders (such as prompts) with your values; test on small inputs first. |  
> | **Known Limitation** | Recipes assume a working installation; high-load tasks may need hardware adjustments. |  

---

## Core Workflow: Steps for Using Recipes

This section outlines the sequence for most recipes: Prepare inputs and settings, run the command or script, review the output, and adjust based on signals. Each step connects to Compitum's components, such as constraints and certificates, to build understanding.

```mermaid
graph TB
    subgraph Prep["1. Prepare Inputs"]
        I1["Define prompt<br/>Example: 'Classify quadratic roots'"]
        I2["Select config<br/>configs/edu_demo.yaml"]
        I3["Set variables<br/>COMPITUM_TRACE=1"]
        I4["Choose recipe<br/>From sections below"]
    end
   
    subgraph Run["2. Execute"]
        C1["Run command<br/>compitum route ..."]
        C2["Compute signals<br/>Free energy, shadow prices"]
        C3["Select option<br/>Based on utility"]
    end
   
    subgraph Review["3. Inspect Results"]
        S1["Certificate JSON<br/>Audit details"]
        S2["Metrics summary<br/>Free energy: -0.03"]
        S3["Flags<br/>Boundary: Safe"]
        S4["Shadow prices<br/>Latency: 0.2"]
    end
   
    subgraph Adjust["4. Refine"]
        L1["Review traces<br/>jq '.drift_signal'"]
        L2["Update settings<br/>Adjust constraints"]
        L3["Repeat process<br/>For next task"]
    end
   
    Prep --> Run
    Run --> Review
    Review --> Adjust
    Adjust -.-> Prep
   
    style Prep fill:#e3f2fd,stroke:#01579b
    style Run fill:#e8f5e9,stroke:#1b5e20
    style Review fill:#fff3e0,stroke:#ef6c00
    style Adjust fill:#fce4ec,stroke:#c2185b
```
*Caption: Sequence of steps for a recipe, showing preparation to refinement. Alt text: Flow diagram with four subgraphs for inputs, execution, review, and adjustment, connected in a loop with fewer than 15 nodes.*

This workflow ensures each use reveals how geometry and controls affect outcomes. Limitation: Outputs vary with data; compare across runs for patterns.

---

## Recipe Categories

### Index of Recipes

```mermaid
mindmap
  root((Cookbook))
    Quickstart Recipes
      Single Route Trace
      Batch Processing
      Interactive REPL
    Analysis Recipes
      Certificate Inspection
      Metric Extraction
      Convergence Plots
    Integration Recipes
      Context Pack Building
      API Endpoint Setup
      Webhook Routing
    Testing Recipes
      Smoke Benchmarks
      Stability Verification
      Pre-Commit Checks
    Education Recipes
      Classroom Demo
      Student Portfolio
      Constraint Experiments
    Production Recipes
      Docker Deploy
      Load Testing
      Monitoring Setup
```
*Caption: Hierarchical view of recipe groups and examples. Alt text: Mind map with root "Cookbook" branching to categories and sub-items.*

---

## Quickstart Recipes

### Recipe 1: Single Route Trace
**Goal**: Process one prompt and save the certificate for review.  
**Time**: 30 seconds.  
**Difficulty**: Beginner.  
**Link to Concepts**: Shows immediate signals, as in philosophy's feedback mechanisms.

**Ingredients**:  
- A prompt (any task or question).  
- Terminal access.  

**Steps**:  
```bash
# Run route and save trace
compitum route \
  --prompt "Explain the Pythagorean theorem for 8th graders" \
  --trace \
  > pythagorean_trace.json
# View structure
cat pythagorean_trace.json | jq '.'
```

**Expected Output**:  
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
*Note: Values depend on current models and settings; negative drift indicates descent.*

**Review Points**:  
- Drift signal less than 0: Confirms free energy decrease.  
- All slacks at least 0: Verifies feasibility.  
- Shadow prices: Identify active constraints.  
- Boundary flag: Checks for narrow margins.  

**Educational Use**:  
```bash
# For a class prompt
compitum route \
  --prompt "Why did the Roman Empire fall?" \
  --trace \
  | tee rome_trace.json \
  | jq '.utility_components'
# Output:  
# {"quality": 0.85, "coherence": -0.8, "diversity": 0.92}  
# Discuss: Low coherence suggests need for focused prompts.
```
*Montessori Parallel*: Like matching blocks, the certificate provides self-check—students review signals to refine their questions.

**Customizations**:  
- Custom config: `COMPITUM_CONFIG=configs/strict_edu.yaml compitum route --prompt "..." --trace > trace.json`.  
- Add context: `compitum route --prompt "Summarize this paper" --context paper.txt --trace > summary_trace.json`.  
- Limit steps: `compitum route --prompt "..." --max-steps 3 --trace > quick_trace.json`.  

**Trace Review with jq**:  
```bash
# Drift value
jq '.drift_signal' trace.json
# Output: -0.03  
# Constraints with low slack
jq '.constraints | to_entries[] | select(.value.slack < 0.1)' trace.json
# Output: [{"key":"cost","value":{"bound":0.01,"actual":0.009,"slack":0.001}}] (if applicable)
```

**Limitation**: Single runs may not show trends; use batch for patterns.

### Recipe 2: Batch Processing with Convergence Tracking
**Goal**: Handle multiple prompts and monitor changes over runs.  
**Time**: 5 minutes.  
**Difficulty**: Intermediate.  
**Link to Concepts**: Tracks free energy descent for stability.

**Ingredients**:  
- File of prompts (`prompts.txt`).  

**Create Prompts File** (`prompts.txt`):  
```
Explain photosynthesis simply
What causes ocean tides?
How do vaccines work?
Describe the water cycle
Why is the sky blue?
```

**Batch Script** (`batch_route.sh`):  
```bash
#!/bin/bash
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
 
  DRIFT=$(jq -r '.drift_signal' "$OUTPUT_DIR/trace_${PROMPT_NUM}.json")
  echo "$PROMPT_NUM,$DRIFT" >> "$OUTPUT_DIR/drift_series.csv"
 
done < prompts.txt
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
print(f"Drift trend: {'Descending' if drifts[-1] < drifts[0] else 'Check config'}")
print(f"All negative? {'Yes' if all(d < 0 for d in drifts) else 'Some positive'}")
EOF
```
**Expected Output from Python**:  
```
Average drift: -0.0250
Drift trend: Descending
All negative? Yes
```

**Run**:  
```bash
chmod +x batch_route.sh
./batch_route.sh
```

**Visualization Script** (`plot_convergence.py`):  
```python
#!/usr/bin/env python3
import json
import glob
import matplotlib.pyplot as plt
traces = []
for f in sorted(glob.glob("batch_results/trace_*.json")):
    with open(f) as trace_file:
        traces.append(json.load(trace_file))
steps = list(range(1, len(traces) + 1))
drifts = [t['drift_signal'] for t in traces]
entropies = [t['entropy'] for t in traces]
utilities = [t['utility'] for t in traces]
fig, axes = plt.subplots(3, 1, figsize=(10, 8))
axes[0].plot(steps, drifts, 'o-', color='green')
axes[0].axhline(y=0, color='red', linestyle='--', alpha=0.5)
axes[0].set_ylabel('Drift Signal ΔE')
axes[0].set_title('Free Energy Descent')
axes[0].grid(alpha=0.3)
axes[1].plot(steps, entropies, 's-', color='blue')
axes[1].axhline(y=1.0, color='orange', linestyle='--', alpha=0.5)
axes[1].set_ylabel('Entropy H')
axes[1].set_title('Diversity Measure')
axes[1].grid(alpha=0.3)
axes[2].plot(steps, utilities, '^-', color='purple')
axes[2].set_ylabel('Utility U')
axes[2].set_xlabel('Route Number')
axes[2].set_title('Performance Over Time')
axes[2].grid(alpha=0.3)
plt.tight_layout()
plt.savefig('batch_results/convergence_plot.png', dpi=150)
print("Plot saved to batch_results/convergence_plot.png")
```
**Run**: `python3 plot_convergence.py`. *Output: PNG file with three plots showing trends.*

**Limitation**: Assumes consistent settings; varying prompts may affect comparisons.

### Recipe 3: Interactive REPL for Experimentation
**Goal**: Adjust and test routes in a loop.  
**Time**: 2 minutes setup.  
**Difficulty**: Intermediate.  
**Link to Concepts**: Supports bounded exploration.

**REPL Script** (`repl.py`):  
```python
#!/usr/bin/env python3
from compitum import Router, Config
import json
config = Config.from_yaml('configs/default.yaml')
router = Router(config)
print("Compitum REPL Ready.")
print("Commands: route(prompt), config.show(), config.set(key, value), exit()")
def route(prompt: str, trace: bool = True):
    result = router.route(prompt)
    cert = result.certificate
    if trace:
        print("\nCertificate:")
        print(json.dumps(cert, indent=2))
    else:
        print(f"Model: {cert['selected_model']}")
        print(f"Utility: {cert['utility']:.2f}")
        print(f"Drift: {cert['drift_signal']:.3f}")
        print(f"Entropy: {cert['entropy']:.2f}")
    return cert
def show_config():
    print("\nCurrent Config:")
    print(json.dumps(config.to_dict(), indent=2))
def set_constraint(name: str, value: float):
    config.constraints[name] = value
    router.reload_config(config)
    print(f"Updated {name} = {value}")
if __name__ == "__main__":
    import code
    code.interact(local=locals(), banner="")
```

**Usage Examples**:  
```python
>>> route("What is machine learning?", trace=False)
Model: claude-sonnet-4.5
Utility: 8.3
Drift: -0.02
Entropy: 1.92
>>> set_constraint('latency', 1.0)
Updated latency = 1.0
>>> route("Explain quantum computing", trace=False)
Model: gpt-4o-mini
Utility: 7.1
Drift: -0.01
Entropy: 2.1
>>> cert = route("Solve x^2 - 4 = 0")
Certificate:
{
  "prompt": "Solve x^2 - 4 = 0",
  ...
}
```
*Note: Full JSON as in Recipe 1.*

**Limitation**: Interactive mode suits small tests; for scale, use batch.

---

## Analysis Recipes

### Recipe 4: Certificate Inspection with Plots
**Goal**: Visualize certificate details for decisions.  
**Time**: 10 minutes.  
**Difficulty**: Advanced.  
**Link to Concepts**: Highlights shadow prices for sensitivity.

**Analysis Script** (`analyze_certificate.py`):  
```python
#!/usr/bin/env python3
import json
import sys
import matplotlib.pyplot as plt
import numpy as np
from pathlib import Path
def load_certificate(path):
    with open(path) as f:
        cert = json.load(f)
    required = ['utility', 'drift_signal', 'constraints', 'shadow_prices']
    missing = [k for k in required if k not in cert]
    if missing:
        raise ValueError(f"Missing fields: {missing}")
    return cert
def plot_constraint_analysis(cert, output_dir='analysis'):
    Path(output_dir).mkdir(exist_ok=True)
    constraints = cert['constraints']
    names = list(constraints.keys())
    bounds = [c['bound'] for c in constraints.values()]
    actuals = [c['actual'] for c in constraints.values()]
    slacks = [c['slack'] for c in constraints.values()]
    shadows = [cert['shadow_prices'].get(n, 0) for n in names]
    fig, axes = plt.subplots(2, 2, figsize=(12, 10))
    fig.suptitle('Certificate Analysis: Constraints and Signals', fontsize=16)
    x = np.arange(len(names))
    width = 0.35
    axes[0, 0].bar(x - width/2, bounds, width, label='Bound', color='orange', alpha=0.7)
    axes[0, 0].bar(x + width/2, actuals, width, label='Actual', color='green', alpha=0.7)
    axes[0, 0].set_ylabel('Value')
    axes[0, 0].set_title('Bounds vs. Actual')
    axes[0, 0].set_xticks(x)
    axes[0, 0].set_xticklabels(names, rotation=45, ha='right')
    axes[0, 0].legend()
    axes[0, 0].grid(alpha=0.3)
    colors = ['green' if s >= 0.1 else 'orange' if s >= 0 else 'red' for s in slacks]
    axes[0, 1].barh(names, slacks, color=colors, alpha=0.7)
    axes[0, 1].axvline(x=0, color='red', linestyle='--', linewidth=2)
    axes[0, 1].set_xlabel('Slack (≥0 = feasible)')
    axes[0, 1].set_title('Slack Analysis')
    axes[0, 1].grid(alpha=0.3, axis='x')
    colors_shadow = ['red' if s > 0.5 else 'orange' if s > 0.1 else 'green' for s in shadows]
    axes[1, 0].bar(names, shadows, color=colors_shadow, alpha=0.7)
    axes[1, 0].axhline(y=0.5, color='red', linestyle='--', alpha=0.5, label='High tension')
    axes[1, 0].axhline(y=0.1, color='orange', linestyle='--', alpha=0.5, label='Active')
    axes[1, 0].set_ylabel('Shadow Price λ')
    axes[1, 0].set_title('Sensitivity (Higher = More Limiting)')
    axes[1, 0].set_xticklabels(names, rotation=45, ha='right')
    axes[1, 0].legend()
    axes[1, 0].grid(alpha=0.3)
    metrics_text = f"""
Route Quality Metrics

Utility: {cert['utility']:.2f}
Free Energy: {cert['free_energy']:.2f}
Drift Signal: {cert['drift_signal']:.3f} {'Descent' if cert['drift_signal'] < 0 else 'Check'}
Entropy: {cert['entropy']:.2f} {'Healthy' if cert['entropy'] > 1.0 else 'Low'}

Utility Components:
"""
    for k, v in cert.get('utility_components', {}).items():
        metrics_text += f" {k}: {v:.2f}\n"
    metrics_text += f"""

Status:
Feasible: {'Yes' if cert['feasible'] else 'No'}
Boundary: {'Near edge' if cert.get('boundary_flag') else 'Safe'}
Model: {cert['selected_model']}
"""
    axes[1, 1].text(0.05, 0.95, metrics_text,
                     transform=axes[1, 1].transAxes,
                     fontsize=10, verticalalignment='top',
                     fontfamily='monospace',
                     bbox=dict(boxstyle='round', facecolor='wheat', alpha=0.3))
    axes[1, 1].axis('off')
    plt.tight_layout()
    output_path = Path(output_dir) / 'certificate_analysis.png'
    plt.savefig(output_path, dpi=150, bbox_inches='tight')
    print(f"Analysis saved to {output_path}")
    return output_path
def print_recommendations(cert):
    print("\nRecommendations:\n")
    if cert['drift_signal'] > 0:
        print("Drift positive: Energy increasing. Check trust radius or constraints.")
    elif cert['drift_signal'] < -0.05:
        print("Strong descent—system stable.")
    if cert['entropy'] < 1.0:
        print("Low entropy: Increase temperature τ.")
    elif cert['entropy'] > 2.5:
        print("High entropy: Decrease τ.")
    else:
        print("Entropy balanced.")
    high_shadows = {k: v for k, v in cert['shadow_prices'].items() if v > 0.5}
    if high_shadows:
        print("High shadow prices:")
        for name, value in high_shadows.items():
            constraint = cert['constraints'][name]
            print(f" {name}: λ={value:.2f}, actual {constraint['actual']:.3f} / bound {constraint['bound']:.3f}")
            print(f" Relaxing by 20% gains ~{value * 0.2:.2f} utility.")
    if cert.get('boundary_flag'):
        print("Boundary flag: Near edge—relax constraints or accept.")
    violations = {k: v for k, v in cert['constraints'].items() if v['slack'] < 0}
    if violations:
        print("Violations:")
        for name, data in violations.items():
            print(f" {name}: Exceeded by {-data['slack']:.3f}")
    print("\n" + "="*60)
def main():
    if len(sys.argv) < 2:
        print("Usage: python analyze_certificate.py <trace.json>")
        sys.exit(1)
    cert_path = sys.argv[1]
    cert = load_certificate(cert_path)
    plot_constraint_analysis(cert)
    print_recommendations(cert)
    print(f"\nSummary:")
    print(f"Model: {cert['selected_model']}")
    print(f"Utility: {cert['utility']:.2f}")
    print(f"Feasible: {'Yes' if cert['feasible'] else 'No'}")
if __name__ == "__main__":
    main()
```
**Expected Output**:  
```
Analysis saved to analysis/certificate_analysis.png
Recommendations:

Entropy balanced.
High shadow prices:
 cost: λ=0.55, actual 0.009 / bound 0.01
 Relaxing by 20% gains ~0.11 utility.

============================================================
Summary:
Model: claude-sonnet-4.5
Utility: 7.8
Feasible: Yes
```
*Note: PNG shows bars and text summary; adjust for your data.*

**Run**: `python3 analyze_certificate.py pythagorean_trace.json`.  

**Limitation**: Plots assume matplotlib; for batch, loop over files.

---

## Integration Recipes

### Recipe 5: Building Context Packs
**Goal**: Assemble budgeted context for routing or other uses.  
**Time**: 5 minutes.  
**Difficulty**: Intermediate.  
**Link to Concepts**: Uses SPD metrics for coherence in additions.

**Basic Command**:  
```bash
# Build from repo
python tools/build_llm_context_pack.py \
  --out context_pack.jsonl \
  --target-size 1MB \
  --include "src/**/*.py" "docs/**/*.md" \
  --exclude "tests/**" "**/__pycache__/**"
# Check size
wc -l context_pack.jsonl
du -h context_pack.jsonl
```
**Expected Output**:  
```
500 context_pack.jsonl
1.0M	context_pack.jsonl
```

**Advanced**:  
```bash
# With priorities
python tools/build_llm_context_pack.py \
  --out custom_pack.jsonl \
  --target-size 500KB \
  --include "src/router.py" "src/observers/*.py" "docs/Philosophy.md" \
  --prioritize "router,observers,philosophy" \
  --format "jsonl"
```

**For Education**:  
```bash
# Student work
python tools/build_llm_context_pack.py \
  --out student_alice_context.jsonl \
  --target-size 200KB \
  --include "assignments/alice/**/*.md" \
  --metadata '{"student": "alice", "subject": "literature", "grade": "10"}'
```

**Output Format** (JSONL):  
```json
{"source": "src/router.py", "content": "class Router:\n...", "tokens": 1523, "type": "code"}
{"source": "docs/Philosophy.md", "content": "# Philosophy...", "tokens": 4231, "type": "markdown"}
```

**Use with Router**:  
```bash
compitum route \
  --prompt "Explain constraint shadows" \
  --context-pack context_pack.jsonl \
  --trace > explained_trace.json
```

**Limitation**: Token counts approximate; verify with tokenizer for precision.

### Recipe 6: API Endpoint Setup
**Goal**: Expose routing as a service.  
**Time**: 15 minutes.  
**Difficulty**: Advanced.  
**Link to Concepts**: Applies bounded locality to requests.

**Server Script** (`api_server.py`):  
```python
#!/usr/bin/env python3
from fastapi import FastAPI, HTTPException
from fastapi.responses import JSONResponse
from pydantic import BaseModel, Field
from typing import Optional, Dict, Any
from compitum import Router, Config
import logging
app = FastAPI(title="Compitum Routing API", version="1.0.0")
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)
config = Config.from_yaml('configs/production.yaml')
router = Router(config)
class RouteRequest(BaseModel):
    prompt: str = Field(..., description="Query to route")
    context: Optional[str] = Field(None, description="Additional context")
    max_steps: Optional[int] = Field(5, ge=1, le=20)
    trace: bool = Field(False, description="Include certificate")
class RouteResponse(BaseModel):
    response: str
    model: str
    utility: float
    certificate: Optional[Dict[str, Any]] = None
@app.post("/route", response_model=RouteResponse)
async def route_prompt(request: RouteRequest):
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
    return {"status": "healthy", "router": "ready"}
@app.get("/config")
async def get_config():
    return config.to_dict()
@app.post("/config/update")
async def update_config(constraint_name: str, value: float):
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

**Run**:  
```bash
pip install fastapi uvicorn pydantic
python api_server.py
```

**Test**:  
```bash
# Health
curl http://localhost:8000/health
# Output: {"status":"healthy","router":"ready"}  
# Route
curl -X POST http://localhost:8000/route \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Explain photosynthesis", "trace": true}'
# Output: JSON with response, model, utility, certificate (as in Recipe 1)
# Update
curl -X POST "http://localhost:8000/config/update?constraint_name=latency&value=1.5"
# Output: {"message":"Updated latency = 1.5"}
```

**Client Example**:  
```python
import requests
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
*Output: Model: gpt-4o, Utility: 8.2, etc.*

**Dockerfile**:  
```dockerfile
FROM python:3.10-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY src/ ./src/
COPY configs/ ./configs/
COPY api_server.py .
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=3s \
  CMD curl -f http://localhost:8000/health || exit 1
CMD ["uvicorn", "api_server:app", "--host", "0.0.0.0", "--port", "8000"]
```

**Deploy**: `docker-compose up -d` (with compose file for volumes, ports).

**Limitation**: Handles moderate load; scale with multiple instances for high traffic.

---

## Testing Recipes

### Recipe 7: Smoke Benchmarks
**Goal**: Confirm basic function without full tests.  
**Time**: 2 minutes.  
**Difficulty**: Beginner.  
**Link to Concepts**: Verifies free energy descent.

**Command**:  
```bash
COMPITUM_SKIP_ASSERTIONS=1 \
COMPITUM_MAX_STEPS=400 \
pytest -q -k "smoke" --benchmark-min-time=0.01
```
**Expected Output**:  
```
tests/test_smoke.py .... [100%]
4 passed in 1.23s
```

**Custom Test** (`tests/test_custom_smoke.py`):  
```python
import pytest
from compitum import Router, Config
@pytest.fixture
def router():
    config = Config.from_yaml('configs/test.yaml')
    return Router(config)
def test_smoke_basic_route(router):
    result = router.route("Test prompt")
    cert = result.certificate
    assert cert['feasible'], "Route infeasible"
    assert cert['drift_signal'] < 0, "Energy not descending"
    assert cert['entropy'] > 1.0, "Entropy too low"
def test_smoke_constraint_enforcement(router):
    result = router.route("Test prompt")
    cert = result.certificate
    for name, data in cert['constraints'].items():
        assert data['slack'] >= -0.01, f"Violation: {name}"
def test_smoke_convergence_trend(router):
    drifts = []
    for _ in range(5):
        result = router.route(f"Prompt {_}")
        drifts.append(result.certificate['drift_signal'])
    avg_drift = sum(drifts) / len(drifts)
    assert avg_drift < -0.005, "Not converging"
@pytest.mark.parametrize("prompt", [
    "Simple question",
    "Complex multi-part query with context",
    "Short",
])
def test_smoke_prompt_variety(router, prompt):
    result = router.route(prompt)
    assert result.certificate['feasible']
```

**Run**: `pytest tests/test_custom_smoke.py -v`. *Output: Passed/Failed details.*

**Limitation**: Skips deep checks; follow with full verification.

### Recipe 8: Pre-Commit Hooks
**Goal**: Check code and configs before commits.  
**Time**: 3 minutes setup.  
**Difficulty**: Intermediate.  
**Link to Concepts**: Enforces quality bounds.

**Install**: `pip install pre-commit`.  

**Config** (`.pre-commit-config.yaml`):  
```yaml
repos:
  - repo: https://github.com/adrienverge/yamllint
    rev: v1.32.0
    hooks:
      - id: yamllint
        args: [--strict]
        files: ^configs/.*\.yaml$
  - repo: https://github.com/psf/black
    rev: 23.7.0
    hooks:
      - id: black
        language_version: python3.10
  - repo: https://github.com/PyCQA/flake8
    rev: 6.1.0
    hooks:
      - id: flake8
        args: [--max-line-length=100]
  - repo: https://github.com/PyCQA/isort
    rev: 5.12.0
    hooks:
      - id: isort
        args: [--profile=black]
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.5.1
    hooks:
      - id: mypy
        additional_dependencies: [types-all]
  - repo: https://github.com/igorshubovych/markdownlint-cli
    rev: v0.40.0
    hooks:
      - id: mdl
        args: [--style, relaxed]
  - repo: local
    hooks:
      - id: compitum-smoke
        name: Compitum Smoke Tests
        entry: bash -c 'COMPITUM_SKIP_ASSERTIONS=1 pytest -q -k smoke'
        language: system
        pass_filenames: false
        stages: [commit]
```

**Activate**:  
```bash
pre-commit install
pre-commit run --all-files
```
*Output: Linting results, e.g., "Black reformatted X files".*

**Custom Hooks Example**: Add to config for certificate validation, etc.

**Limitation**: System-dependent; test on clean clone.

---

## Education Recipes

### Recipe 9: Classroom Demonstration with Analysis
**Goal**: Show routing live, with group review.  
**Time**: 30 minutes.  
**Difficulty**: Intermediate.  
**Link to Concepts**: Applies reflection loops.

**Demo Script** (`classroom_demo.sh`):  
```bash
#!/bin/bash
DEMO_DIR="classroom_demo_$(date +%Y%m%d)"
mkdir -p "$DEMO_DIR"
demo_route() {
    local prompt="$1"
    local explanation="$2"
    echo "Student Question: \"$prompt\""
    echo ""
    echo "Routing..."
    compitum route --prompt "$prompt" --trace > "$DEMO_DIR/trace_$$.json"
    echo ""
    echo "Certificate Generated!"
    echo ""
    DRIFT=$(jq -r '.drift_signal' "$DEMO_DIR/trace_$$.json")
    ENTROPY=$(jq -r '.entropy' "$DEMO_DIR/trace_$$.json")
    MODEL=$(jq -r '.selected_model' "$DEMO_DIR/trace_$$.json")
    UTILITY=$(jq -r '.utility' "$DEMO_DIR/trace_$$.json")
    echo "Metrics:"
    echo " • Model: $MODEL"
    echo " • Utility: $UTILITY"
    echo " • Drift: $DRIFT (negative = descent)"
    echo " • Entropy: $ENTROPY (>1.0 = diverse)"
    echo ""
    echo "Constraints:"
    jq -r '.constraints | to_entries[] | " • \(.key): \(.value.actual) / \(.value.bound) (slack: \(.value.slack))"' \
        "$DEMO_DIR/trace_$$.json"
    echo ""
    echo "Shadow Prices:"
    jq -r '.shadow_prices | to_entries[] | " • \(.key): λ=\(.value) \(if .value > 0.5 then "(limiting)" elif .value > 0.1 then "(active)" else "(room)" end)"' \
        "$DEMO_DIR/trace_$$.json"
    echo ""
    echo "$explanation"
    echo ""
    echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
    echo ""
    read -p "Press Enter to continue..."
    echo ""
}
demo_route \
    "Explain the water cycle simply" \
    "Low shadow prices indicate flexibility for exploration."
demo_route \
    "Write a detailed technical analysis of quantum computing with extensive mathematical proofs and advanced theoretical frameworks requiring deep expertise" \
    "High latency shadow price shows adaptation to time limits."
demo_route \
    "Why is the sky blue?" \
    "Negative drift confirms stability across steps."
echo "Comparative Analysis"
echo "======================="
echo ""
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
echo "Discussion Questions:"
echo " 1. Why negative drift in all?"
echo " 2. Highest entropy prompt?"
echo " 3. Effect of tighter latency?"
echo " 4. Shadow prices as indicators?"
echo ""
echo "Demo complete! Traces in: $DEMO_DIR"
```
**Expected Output**: Metrics and tables for each prompt, CSV summary like:  
```
Route                    Drift  Entropy  Utility  Model
"Explain the water..."  -0.02  1.85     7.5      claude-sonnet-4.5
```

**Run**: `chmod +x classroom_demo.sh; ./classroom_demo.sh`.  

*Montessori Parallel*: Students observe signals like material errors, adjusting independently for growth.

**Portfolio Builder** (`build_student_portfolio.py`):  
```python
#!/usr/bin/env python3
import json
import glob
from pathlib import Path
from datetime import datetime
import matplotlib.pyplot as plt
def build_portfolio(student_name, trace_dir, output_dir='portfolios'):
    output_path = Path(output_dir) / student_name
    output_path.mkdir(parents=True, exist_ok=True)
    traces = []
    for trace_file in sorted(glob.glob(f"{trace_dir}/{student_name}_*.json")):
        with open(trace_file) as f:
            trace = json.load(f)
            trace['filename'] = Path(trace_file).name
            traces.append(trace)
    if not traces:
        print(f"No traces for {student_name}")
        return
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
        <h1>{student_name}'s Learning Journey</h1>
        <p>Compitum Portfolio • {datetime.now().strftime('%B %d, %Y')}</p>
        <p>Total Routes: {len(traces)}</p>
    </div>
"""
    avg_drift = sum(t['drift_signal'] for t in traces) / len(traces)
    avg_entropy = sum(t['entropy'] for t in traces) / len(traces)
    avg_utility = sum(t['utility'] for t in traces) / len(traces)
    html += f"""
        <div class="trace">
            <h2>Portfolio Summary</h2>
            <div class="metrics">
                <div class="metric">
                    <div class="metric-value {'good' if avg_drift < 0 else 'error'}">{avg_drift:.3f}</div>
                    <div class="metric-label">Avg Drift</div>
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
                    <div class="metric-label">Routes</div>
                </div>
            </div>
            <div class="reflection">
                <strong>Growth Notes:</strong><br/>
                {'Consistent descent' if avg_drift < -0.01 else 'Inconsistent drift—tune constraints'}
                <br/>
                {'Diverse exploration' if avg_entropy > 1.5 else 'Low diversity—vary prompts'}
            </div>
        </div>
    """
    for i, trace in enumerate(traces, 1):
        html += f"""
        <div class="trace">
            <h3>Route {i}: {trace['prompt'][:80]}...</h3>
            <p><em>Model: {trace['selected_model']}</em></p>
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
                    <div class="metric-value">{'Yes' if trace['feasible'] else 'No'}</div>
                    <div class="metric-label">Feasible</div>
                </div>
            </div>
            <h4>Constraints:</h4>
            <ul>
        """
        for name, data in trace['constraints'].items():
            status = 'Yes' if data['slack'] >= 0 else 'No'
            html += f"<li>{status} {name}: {data['actual']:.3f} / {data['bound']:.3f}</li>"
        html += "</ul><h4>Shadow Prices:</h4><ul>"
        for name, value in trace['shadow_prices'].items():
            level = 'error' if value > 0.5 else 'warning' if value > 0.1 else 'good'
            html += f"<li class='{level}'>{name}: λ={value:.2f}</li>"
        html += f"""
            </ul>
            <div class="reflection">
                <strong>Reflection Prompt:</strong>
                What does this certificate indicate about prompt complexity?
                Why high or low shadow prices for constraints?
            </div>
        </div>
        """
    html += """
        <div class="trace">
            <h2>Next Steps</h2>
            <ul>
                <li>Adjust constraint bounds</li>
                <li>Test boundary prompts</li>
                <li>Compare with peers</li>
                <li>Reflect on patterns</li>
            </ul>
        </div>
    </body>
    </html>
    """
    portfolio_file = output_path / 'portfolio.html'
    with open(portfolio_file, 'w') as f:
        f.write(html)
    print(f"Portfolio: {portfolio_file}")
    plot_student_progress(traces, output_path)
def plot_student_progress(traces, output_dir):
    fig, axes = plt.subplots(2, 1, figsize=(10, 8))
    steps = list(range(1, len(traces) + 1))
    drifts = [t['drift_signal'] for t in traces]
    entropies = [t['entropy'] for t in traces]
    axes[0].plot(steps, drifts, 'o-', color='green', linewidth=2)
    axes[0].axhline(y=0, color='red', linestyle='--', alpha=0.5)
    axes[0].set_ylabel('Drift Signal')
    axes[0].set_title('Convergence Over Routes')
    axes[0].grid(alpha=0.3)
    axes[1].plot(steps, entropies, 's-', color='blue', linewidth=2)
    axes[1].axhline(y=1.0, color='orange', linestyle='--', alpha=0.5)
    axes[1].set_ylabel('Entropy')
    axes[1].set_xlabel('Route Number')
    axes[1].set_title('Diversity Over Time')
    axes[1].grid(alpha=0.3)
    plt.tight_layout()
    plt.savefig(output_dir / 'progress.png', dpi=150)
    print(f"Chart: {output_dir / 'progress.png'}")
if __name__ == "__main__":
    import sys
    if len(sys.argv) < 3:
        print("Usage: python build_student_portfolio.py <student_name> <trace_directory>")
        sys.exit(1)
    build_portfolio(sys.argv[1], sys.argv[2])
```
**Run**: `python build_student_portfolio.py "Alice Smith" traces/alice/`. *Output: HTML and PNG files.*

**Limitation**: Requires traces named by student; organize files accordingly.

---

## Production Recipes

### Recipe 10: Load Testing and Profiling
**Goal**: Test under load for readiness.  
**Time**: 20 minutes.  
**Difficulty**: Advanced.  
**Link to Concepts**: Extends observation to scale.

**Load Test** (`locustfile.py`):  
```python
from locust import HttpUser, task, between
import random
class CompitumUser(HttpUser):
    wait_time = between(1, 3)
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
    @task(3)
    def route_simple(self):
        prompt = random.choice(self.prompts)
        self.client.post("/route", json={
            "prompt": prompt,
            "trace": False
        })
    @task(1)
    def route_with_trace(self):
        prompt = random.choice(self.prompts)
        self.client.post("/route", json={
            "prompt": prompt,
            "trace": True
        })
    @task(1)
    def health_check(self):
        self.client.get("/health")
```

**Run**:  
```bash
pip install locust
locust -f locustfile.py --host http://localhost:8000 \
  --users 10 --spawn-rate 2 --run-time 5m
```
*Targets: <500ms 95th percentile latency, >95% success.*

**Headless**:  
```bash
locust -f locustfile.py --host http://localhost:8000 \
  --users 50 --spawn-rate 5 --run-time 10m \
  --headless --html load_test_report.html
```
*Output: HTML report with stats.*

**Profile Script** (`profile_router.py`):  
```python
#!/usr/bin/env python3
import cProfile
import pstats
import io
from compitum import Router, Config
def profile_routing():
    config = Config.from_yaml('configs/production.yaml')
    router = Router(config)
    prompts = [
        "Explain quantum mechanics",
        "What causes earthquakes?",
        "How do neural networks learn?",
    ] * 34
    for prompt in prompts[:100]:
        router.route(prompt)
if __name__ == "__main__":
    profiler = cProfile.Profile()
    profiler.enable()
    profile_routing()
    profiler.disable()
    s = io.StringIO()
    ps = pstats.Stats(profiler, stream=s).sort_stats('cumulative')
    ps.print_stats(20)
    print(s.getvalue())
    profiler.dump_stats('profile_output.prof')
    print("Profile saved to profile_output.prof")
```
**Run**: `python profile_router.py`. *Output: Top functions by time, e.g., "router.route 100 calls 5.2s". View with `snakeviz profile_output.prof`.*

**Memory Profile**:  
```python
#!/usr/bin/env python3
from memory_profiler import profile
from compitum import Router, Config
@profile
def memory_test():
    config = Config.from_yaml('configs/production.yaml')
    router = Router(config)
    for i in range(50):
        router.route(f"Test prompt {i}")
if __name__ == "__main__":
    memory_test()
```
**Run**: `pip install memory-profiler; python -m memory_profiler memory_profile.py`. *Output: Line-by-line memory use, e.g., "Line #    Mem usage  Increment".*

**Limitation**: Locust simulates; real traffic may differ—monitor in deployment.

---

## Advanced Workflow Recipes

### Recipe 11: Multi-Stage Pipeline with Checks
**Goal**: Sequence routing, validation, and refinement.  
**Time**: 15 minutes.  
**Difficulty**: Advanced.  
**Link to Concepts**: Builds iterative loops.

**Pipeline Script** (`pipeline.py`):  
```python
#!/usr/bin/env python3
from compitum import Router, Config
from typing import Dict, Any, List
import json
class RoutingPipeline:
    def __init__(self, config_path: str):
        self.config = Config.from_yaml(config_path)
        self.router = Router(self.config)
        self.stages = []
    def route_with_validation(self, prompt: str) -> Dict[str, Any]:
        print("Stage 1: Initial Routing...")
        result = self.router.route(prompt)
        cert = result.certificate
        validations = {
            'energy_descent': cert['drift_signal'] < 0,
            'feasible': cert['feasible'],
            'high_entropy': cert['entropy'] > 1.0,
            'no_violations': all(c['slack'] >= 0 for c in cert['constraints'].values())
        }
        if not all(validations.values()):
            print("Validation failed:", {k for k, v in validations.items() if not v})
            return self._refine_route(prompt, cert, validations)
        print("Validation passed")
        return {'stage': 'initial', 'result': result, 'certificate': cert}
    def _refine_route(self, prompt: str, cert: Dict, validations: Dict) -> Dict[str, Any]:
        print("Stage 2: Refining...")
        tight_constraints = {
            name: data['slack']
            for name, data in cert['constraints'].items()
            if data['slack'] < 0.1
        }
        if tight_constraints:
            print(f"Relaxing: {list(tight_constraints.keys())}")
            refined_config = self.config.copy()
            for name, slack in tight_constraints.items():
                if slack < 0:
                    refined_config.constraints[name] *= 1.3
            refined_router = Router(refined_config)
            result = refined_router.route(prompt)
            print("Refinement complete")
            return {'stage': 'refined', 'result': result, 'certificate': result.certificate}
        return {'stage': 'refinement_failed', 'certificate': cert}
    def add_context_enrichment(self, result: Dict[str, Any], context_sources: List[str]) -> Dict[str, Any]:
        print("Stage 3: Context Enrichment...")
        context = "\n\n".join([open(src).read() for src in context_sources])
        original_prompt = result['certificate']['prompt']
        enriched_prompt = f"{original_prompt}\n\nContext:\n{context}"
        enriched_result = self.router.route(enriched_prompt)
        print("Context added")
        return {
            'stage': 'enriched',
            'result': enriched_result,
            'certificate': enriched_result.certificate,
            'context_sources': context_sources
        }
    def finalize_with_checks(self, result: Dict[str, Any]) -> Dict[str, Any]:
        print("Stage 4: Finalization...")
        cert = result['certificate']
        quality_score = cert['utility']
        coherence = cert['utility_components'].get('coherence', 0)
        final_result = {
            **result,
            'quality_score': quality_score,
            'coherence': coherence,
            'passed_final_checks': quality_score > 7.0 and coherence > -1.5,
            'pipeline_complete': True
        }
        print(f"Pipeline complete - Quality: {quality_score:.2f}")
        return final_result
    def run(self, prompt: str, context_sources: List[str] = None) -> Dict[str, Any]:
        print(f"\nStarting Pipeline for: '{prompt[:60]}...'\n")
        stage1 = self.route_with_validation(prompt)
        self.stages.append(stage1)
        if context_sources:
            stage2 = self.add_context_enrichment(stage1, context_sources)
            self.stages.append(stage2)
        else:
            stage2 = stage1
        final = self.finalize_with_checks(stage2)
        self.stages.append(final)
        return final
    def export_pipeline_trace(self, output_path: str):
        with open(output_path, 'w') as f:
            json.dump({
                'stages': self.stages,
                'pipeline_metadata': {
                    'total_stages': len(self.stages),
                    'final_quality': self.stages[-1].get('quality_score'),
                    'config': self.config.to_dict()
                }
            }, f, indent=2)
        print(f"Pipeline trace saved to {output_path}")
if __name__ == "__main__":
    pipeline = RoutingPipeline('configs/production.yaml')
    result = pipeline.run(
        prompt="Explain machine learning for beginners",
        context_sources=['docs/intro_to_ml.md']
    )
    pipeline.export_pipeline_trace('pipeline_trace.json')
    print("\n" + "="*60)
    print("PIPELINE SUMMARY")
    print("="*60)
    for i, stage in enumerate(pipeline.stages, 1):
        print(f"Stage {i} ({stage['stage']}): ", end="")
        if 'certificate' in stage:
            cert = stage['certificate']
            print(f"Utility={cert['utility']:.2f}, Drift={cert['drift_signal']:.3f}")
```
**Expected Output**:  
```
Starting Pipeline for: 'Explain machine learning for beginners...'

Stage 1: Initial Routing...
Validation passed
Stage 3: Context Enrichment...
Context added
Stage 4: Finalization...
Pipeline complete - Quality: 8.1
Pipeline trace saved to pipeline_trace.json

============================================================
PIPELINE SUMMARY
============================================================
Stage 1 (initial): Utility=7.5, Drift=-0.02
Stage 2 (enriched): Utility=8.1, Drift=-0.01
Stage 3 (enriched): Utility=8.1, Drift=-0.01
```

**Run**: `python pipeline.py`.  

**Limitation**: Context files must exist; handle errors for missing sources.

---

## Quick-Reference Toolkit

### Recipe Index by Use Case

```mermaid
mindmap
  root((Recipe
Index))
    Getting Started
      Recipe 1: First Trace
      Recipe 2: Batch Processing
      Recipe 3: Interactive REPL
    Analysis
      Recipe 4: Certificate Viz
      Custom Signal Analysis
      Convergence Tracking
    Integration
      Recipe 5: Context Packs
      Recipe 6: API Deployment
      Docker Production
    Testing
      Recipe 7: Smoke Tests
      Recipe 8: Pre-Commit
      Load Testing
    Education
      Recipe 9: Classroom Demo
      Student Portfolios
      Constraint Experiments
    Production
      Recipe 10: Load Testing
      Performance Profiling
      Recipe 11: Pipelines
```
*Caption: Mind map of recipes by category. Alt text: Branching diagram from index to sub-recipes.*

### Command Summary

| Need | Command | Time |
|------|---------|------|
| Quick trace | `compitum route --prompt "..." --trace > t.json` | 10s |
| Batch 10 prompts | `while read p; do compitum route --prompt "$p" --trace; done < prompts.txt` | 2m |
| Analyze certificate | `python analyze_certificate.py trace.json` | 30s |
| Smoke test | `COMPITUM_SKIP_ASSERTIONS=1 pytest -q -k smoke` | 1m |
| Start API | `uvicorn api_server:app --reload` | 5s |
| Load test | `locust -f locustfile.py --headless -u 50 -r 5 -t 5m` | 5m |
| Build context | `python tools/build_llm_context_pack.py --out pack.jsonl` | 1m |
| Pre-commit setup | `pre-commit install && pre-commit run --all` | 3m |

---

## Technical Details

Recipes use CLI for traces (JSON certificates with drift, shadow prices) and environment variables for tuning. They call `router.route()` or tests, respecting constraints per configuration.  

**Implementation Notes**:  
- Traces: Stdout to JSON for analysis with jq or scripts.  
- Packs: Token-limited JSONL from sources.  
- Benchmarks: Skip heavy computations for speed.  
- Hooks: Lint and test on commit.  

**Limitation**: Relies on installation; verify paths.

---

## Common Issues and Fixes

| Issue | Symptom | Fix | Prevention |
|-------|---------|-----|------------|
| No trace output | Empty file | Add `--trace`; check prompt | Include flag in templates |
| Benchmark timeout | Hangs >30s | Set `UPDATE_BATCH_SIZE=50000`; `STEPS=200` | Use small defaults |
| Pack over budget | >1MB | `--target-size 800KB`; exclude tests | Estimate tokens |
| Pre-commit fails | Lint errors | Run `yamllint configs/` | IDE plugins |
| API errors | 500 status | Check logs; validate config | Add checks |
| Memory growth | Unbounded RAM | Limit batch; clear cache | Profile regularly |
| Slow descent | Drift unchanged | Adjust radius; review constraints | Use analysis tool |
| Invalid certificate | Missing fields | Update version; regenerate | Schema validation |

---

## Next Steps: Extend Recipes

**For Beginners**:  
1. Run Recipe 1 with a prompt.  
2. Use jq on the JSON.  
3. Compare two runs.  

**For Educators**:  
1. Use Recipe 9 in class.  
2. Generate portfolios.  
3. Adapt for subjects.  

**For Developers**:  
1. Deploy Recipe 6.  
2. Add Recipes 7-8 to pipeline.  
3. Test load with 10.  

**For Researchers**:  
1. Sweep parameters with 2.  
2. Profile with 10.  
3. Chain with 11.  

**Contribute Recipes**: Test, document, PR to `recipes/community/`. Use template: Goal, time, difficulty, link, ingredients, steps, output, troubleshooting.

**Related Pages**: [[Configuration]] for settings; [[Philosophy]] for rationale; [[Usage-Guide]] for flags; [[Verification]] for tests; [[Output-Format]] for JSON; [[API-Reference]] for code.

*Last Updated: November 08, 2025 · Compitum v1.0+*