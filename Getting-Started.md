> Note: Notebooks are now available in-repo.
>
> - Notebooks folder (branch): https://github.com/PaulTiffany/compitum/tree/main/notebooks
> - Starter notebook: https://github.com/PaulTiffany/compitum/blob/main/notebooks/Getting_Started.ipynb
> - Notebook setup guide: https://github.com/PaulTiffany/compitum/blob/main/notebooks/README.md
>
# Getting Started: From Repo Clone to First Routed Loop  > **Quick-Scan Infobox**   > | Aspect | Details |   > |--------|---------|   > | **Target User** | New educators and developers; no prior Compitum exposureGÇöPython basics assumed. |   > | **Core Goal** | Set up a local environment, run a demo route, and review the certificate output for initial understanding. |   > | **Time to First Route** | 10 minutes: Clone, install, demo, inspect JSON. |   > | **Key Analogy** | Preparing a lab station: Assemble components, run the process, note the observations (signals) for refinement. |   > | **Prerequisites** | Git, Python 3.10+; optional: Text editor for JSON viewing. |   > | **Known Limitation** | Installation assumes Unix-like shell; Windows users adjust activation commands. |    ---  ## Onboarding Journey  This sequence guides from setup to first output, with each step building toward a complete route.  ```mermaid graph LR     A[Clone Repository] --> B[Set Up Virtual Environment]     B --> C[Install Dependencies]     C --> D[Run Demo Route]     D --> E[Inspect Certificate]     E --> F[Review Insights]         style A fill:#e3f2fd,stroke:#01579b     style B fill:#e8f5e9,stroke:#1b5e20     style C fill:#fff3e0,stroke:#ef6c00     style D fill:#fce4ec,stroke:#c2185b     style E fill:#e3f2fd,stroke:#01579b     style F fill:#e8f5e9,stroke:#1b5e20 ``` *Caption: Linear flow from clone to insights, highlighting key actions. Alt text: Horizontal graph with six nodes connected left to right, using palette colors for stages.*  Follow these to achieve a working route; if a step fails, refer to troubleshooting.  ---  ## Core Principles Layer: Technical Backbone  Onboarding prioritizes reproducibility: Editable installation for development, command-line entry for simplicity, and trace-enabled routes to reveal signals early.  ### System Architecture  The core processes prompts through embedding, filtering, minimization, and certification.  ```mermaid flowchart TD     subgraph Input         A[User Prompt] --> B[Embedding Layer]         B --> C[D=35 Space]     end         subgraph Router["Router Core"]         C --> D[Constraint Filter]         D --> E["A x Gëñ b"]         E --> F[Free Energy Min]         F --> G["E = +¦q - +ú+¦c"]     end         subgraph Output         G --> H[Model Selection]         H --> I[Certificate JSON]         I --> J[Quality Scalars]         I --> K[Feasibility Flags]         I --> L[Boundary Diagnostics]         I --> M[Drift Signal]     end         style Router fill:#e3f2fd,stroke:#01579b     style Input fill:#e8f5e9,stroke:#1b5e20     style Output fill:#fff3e0,stroke:#ef6c00 ``` *Caption: Flow from input to output, showing constraint and energy steps. Alt text: Flowchart with three subgraphs (Input, Router, Output), 14 nodes total, using blue for router, green for input, amber for output.*  ### Installation Flow  The process isolates dependencies in a virtual environment.  ```mermaid sequenceDiagram     participant User     participant Venv as Virtual Environment     participant Pip as Package Manager     participant Compitum as Compitum System         User->>Venv: Create & Activate     Venv->>User: Isolated Environment Ready     User->>Pip: pip install -e ".[dev]"     Pip->>Compitum: Install Core Dependencies     Pip->>Compitum: Install Dev Tools     Compitum->>User: Ready for Development ``` *Caption: Sequence of installation actions. Alt text: Vertical sequence with four participants and six messages.*  Dependencies include numpy/scipy for metrics, yaml for configurations, and pytest for checks. The editable mode (-e) links source changes directly.  ### Demo Mechanics  A demo calls the router: Embed the prompt, apply constraints, minimize free energy, and output a certificate with scalars, flags, diagnostics, and drift.  This command-line approach supports quick tests, scaling to batches.  <details>   <summary>Code Detail: Parsing Your First Certificate (Expand for Steps)</summary>    After running the demo, load and check the JSON.    ```python # In your virtual environment   import json   from compitum.boundary import is_boundary  # From installation   with open('demo_trace.json', 'r') as f:  # From CLI redirect       cert = json.load(f)   print(f"Free energy: {cert['free_energy']:.3f} | Feasible: {cert['feasible']}")   if is_boundary(cert['utilities']):       print("Boundary detectedGÇöreview for adjustments.")   # Check invariant   assert cert['drift_signal'] <= 0.1, "Review stability."   ```   *Expected Output*:   ```   Free energy: -0.234 | Feasible: True   ```   *Note: If boundary flagged, utilities show close values; adjust temperature in config.*    Save as parse_cert.py; run with `python parse_cert.py` post-demo. Limitation: Assumes JSON saved; handle errors for empty files.   </details>    ### Signal Interpretation Guide  Use this to assess outputs.  ```mermaid graph TD     A[Certificate Signals] --> B{Drift < 0?}     B -->|Yes| C[Descent Confirmed]     B -->|No| D[Stability Review Needed]         A --> E{Shadow > 0.5?}     E -->|Yes| F[Loosen Bounds]     E -->|No| G[Constraints Balanced]         A --> H{Free Energy?}     H -->|Low| I[Smooth Process]     H -->|High| J[Tension Present] ``` *Caption: Decision tree for key signals. Alt text: Graph with signals branching to three checks (drift, shadow, energy), 10 nodes, using green for positive, orange for review.*  ---  ## Approachable Layer: Relatable Hooks for Educators  Onboarding aligns with classroom preparation: Set up, test, reflect.  | Phase | Educational Parallel | Technical Counterpart |   |-------|----------------------|-----------------------|   | Install | Arrange lab bench | Virtual environment isolation |   | Demo Route | Pose initial question | Prompt processing |   | Certificate | Group review notes | Signal breakdown |   | Low Energy | Steady progress | Optimal selection |   | Boundaries | Focused discussion | Constraint margins |    ### Classroom Integration Flow  ```mermaid journey     title Classroom Usage Sequence     section Preparation       Clone and Install: 5: Teacher       Test Demo Route: 4: Teacher     section In Class       Submit Prompts: 5: Students       Run Batch Routes: 4: Group       Share Certificates: 5: Group     section Discussion       Review Shadow Prices: 4: Group       Explore Trade-offs: 5: Group       Adjust Parameters: 3: Advanced ``` *Caption: Timeline for classroom use, with effort levels. Alt text: Journey map with three sections and eight steps, pink for output stages.*  ### Classroom Tie-In Example  Process prompts like "Visualize binomial via Pascal's triangle" or "Explain recursion using fractals." Review certificates:    **Facilitator Note**: "These shadow prices indicate latency impact. What changes if we increase the bound?"    Students observe: Higher bounds may select deeper models, balancing time and detail.    *Montessori Parallel*: Like sorting cylinders, certificates self-indicate fitGÇömismatches (negative slack) prompt regrouping, building observation skills.  **Limitation**: Batch runs assume stable network; offline mode for disconnected classes.  ---  ## Quick-Reference Toolkit: Onboarding Steps  ### Step-by-Step Commands  | Step | Command | Purpose | Expected Output | Tip |   |------|---------|---------|-----------------|-----|   | 1. Clone and Environment | `git clone https://github.com/PaulTiffany/compitum.git && cd compitum && python -m venv .venv && source .venv/bin/activate` | Fetch and isolate | `(.venv) $` prompt | Windows: `.venv\Scripts\Activate.ps1` |   | 2. Install | `pip install -e ".[dev]"` | Load packages | "Successfully installed compitum-0.1.0" | Includes docs tools |   | 3. Demo | `compitum route --prompt "Prove binomial via generating functions." --trace > demo.json` | Process and save | JSON file created | Use your prompt |   | 4. Verify | `compitum --help` | Confirm CLI | Flags listed | Or `pytest -q` for tests |    ### Installation Decision Tree  ```mermaid graph TD     A[Start] --> B{Python 3.10+?}     B -->|No| C[Install Python]     B -->|Yes| D{Git Installed?}     C --> D     D -->|No| E[Install Git]     D -->|Yes| F[Clone]     E --> F     F --> G[Create Venv]     G --> H{Activated?}     H -->|No| I[Troubleshoot]     H -->|Yes| J[Install]     I --> H     J --> K{Success?}     K -->|No| L[Check Fixes]     K -->|Yes| M[Ready]         style M fill:#e8f5e9,stroke:#1b5e20     style L fill:#fff3e0,stroke:#ef6c00     style I fill:#fff3e0,stroke:#ef6c00 ``` *Caption: Branching choices for setup. Alt text: Decision tree with 15 nodes, green for ready, amber for checks.*  <details>   <summary>Troubleshooting Table (Expand for Details)</summary>    | Issue | Symptom | Fix | Parallel |   |-------|---------|-----|----------|   | Venv Failure | "No module named venv" | Install python3-venv (Linux) | Missing basic supply |   | Pip Errors | "Wheel build fail" | Upgrade pip/setuptools/wheel | Dull toolGÇösharpen |   | Empty Certificate | Blank JSON | Add --trace; non-empty prompt | Unmarked paperGÇöadd notes |   | Docs Unavailable | 404 on site | Run make docs; view _build/html | Unprinted guideGÇöproduce |    *Pie Chart Note*: Issues often stem from environment (35%), dependencies (25%); start with venv checks. Limitation: Platform-specific; test on target OS.   </details>    ---  ## Certificate Analysis Workflow  Review outputs systematically.  ```mermaid graph LR     A[Certificate JSON] --> B[Parse Signals]     B --> C{Quality?}     C -->|Adequate| D[Proceed]     C -->|Low| E[Debug]         B --> F{Boundary?}     F -->|Clear| D     F -->|Unclear| G[Adjust]         B --> H{Drift?}     H -->|Stable| D     H -->|Unstable| I[Constraints]         E --> J[Retry]     G --> J     I --> J     J --> A         style D fill:#e8f5e9,stroke:#1b5e20     style E fill:#fff3e0,stroke:#ef6c00     style G fill:#fff3e0,stroke:#ef6c00     style I fill:#fff3e0,stroke:#ef6c00 ``` *Caption: Loop for analysis and refinement. Alt text: Graph with JSON input branching to checks, looping back on issues, 12 nodes.*  ### Sample Certificate Structure  ```json {   "prompt": "Prove binomial via generating functions.",   "selected_model": "model_optimal_v2",   "free_energy": -0.234,   "feasible": true,   "shadow_prices": [0.12, 0.08],   "drift_signal": 0.03,   "quality_score": 0.89,   "latency_ms": 145,   "boundary_gap": 0.15,   "entropy": 0.42 } ``` *Note: Feasible true requires all slacks >=0; entropy >1.0 suggests diversity.*  **Limitation**: Structure fixed; custom fields need config changes.  ---  ## Next Steps: Your Loop  ```mermaid graph TD     A[Installation Complete] --> B[Run Demo]     B --> C{High Drift?}     C -->|Yes| D[Set trust_radius=0.5]     C -->|No| E[Review]     D --> B     E --> F[Batch Process]     F --> G[Visualize]     G --> H[Deeper Study]     H --> I[Configs]     H --> J[Contribute]         style A fill:#e3f2fd,stroke:#01579b     style E fill:#e8f5e9,stroke:#1b5e20     style J fill:#fce4ec,stroke:#c2185b ``` *Caption: Path from setup to extension. Alt text: Graph with 10 nodes, blue start, green review, pink contribute.*  ### Progression Path  1. **Run and Observe**: Execute demo; note drift.   2. **Scale**: Batch prompts; plot signals.   3. **Extend**: Use [[Usage-Guide]] for flags; submit PRs.    **Limitation**: Batch may increase time; limit to 10 initially.  ---  ## Additional Resources  ```mermaid mindmap   root((Resources))     Documentation       Getting Started       Usage Guide       CLI Reference       Configuration       Glossary     Community       GitHub Issues       Discussions       Contributing     Learning       Tutorials       Cookbook       Examples       Best Practices     Tools       CLI       Python API       Trace Viewer       Config Editor ``` *Caption: Map of resources. Alt text: Mind map with root and four branches, each with sub-items.*  ### Key Links - Full Documentation: https://paultiffany.github.io/compitum/   - Repository: https://github.com/PaulTiffany/compitum   - CLI Details: [[API-Reference]]   - Configurations: [[Configuration]]   - Terms: [[Glossary]]    ---  ## Educational Framework  ### Learning Objectives Alignment  | Level | Objective | Feature | Assessment |   |-------|-----------|---------|------------|   | Beginner | Routing basics | Demo route | JSON output |   | Intermediate | Constraint analysis | Certificate review | Shadow interpretation |   | Advanced | Parameter optimization | Config tuning | Metric improvements |   | Expert | Feature contribution | PR process | Code integration |    ### Success Metrics  After this guide:   - Install in <10 minutes.   - Generate and interpret a certificate.   - Identify boundaries.   - Batch process.   - Navigate docs.    ```mermaid graph LR     A[Complete Guide] --> B{Can Route?}     B -->|Yes| C{Understand Certificate?}     B -->|No| D[Review Install]     C -->|Yes| E{Scale Ready?}     C -->|No| F[Review Analysis]     E -->|Yes| G[Success]     E -->|No| H[Practice]         D --> A     F --> C     H --> E         style G fill:#e8f5e9,stroke:#1b5e20 ``` *Caption: Metrics as decision tree. Alt text: Graph with guide input branching to checks, green success.*  *Last Tuned: November 08, 2025 -+ Compitum v1.0+*    **Questions?** Use [GitHub Discussions](https://github.com/orgs/community/discussions) or [Issues](https://github.com/PaulTiffany/compitum/issues/new/choose).



## Getting Started Notebook

<!-- NOTEBOOK:getting_started:BEGIN -->
<details><summary>Getting Started (rendered)</summary>

[Open on GitHub](https://github.com/PaulTiffany/compitum/blob/main/notebooks/Getting_Started.ipynb) | [Open in nbviewer](https://nbviewer.org/github/PaulTiffany/compitum/blob/main/notebooks/Getting_Started.ipynb) | [Launch in Binder](https://mybinder.org/v2/gh/PaulTiffany/compitum/main?labpath=notebooks/Getting_Started.ipynb)

# Getting Started with Compitum

This notebook helps you verify your environment and shows a minimal import of the Compitum package.

- Repository: https://github.com/PaulTiffany/compitum
- Wiki: https://github.com/PaulTiffany/compitum/wiki


## Environment Setup

From the repository root, install Jupyter and Compitum in editable mode (once per environment):

```bash
# Windows (PowerShell)
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install jupyter
pip install -e .
python -m ipykernel install --user --name compitum-venv --display-name "Python (compitum)"
jupyter notebook
```

After activation, select the "Python (compitum)" kernel for this notebook.


```python
# Python and pip versions
import sys, subprocess
print(sys.version)
subprocess.run([sys.executable, '-m', 'pip', '--version'], check=False)

```

    3.10.19 (main, Oct 10 2025, 01:01:37) [GCC 13.3.0]
    pip 25.3 from /opt/hostedtoolcache/Python/3.10.19/x64/lib/python3.10/site-packages/pip (python 3.10)





    CompletedProcess(args=['/opt/hostedtoolcache/Python/3.10.19/x64/bin/python', '-m', 'pip', '--version'], returncode=0)




```python
# Minimal Compitum import and version check
import compitum
print('Compitum version:', getattr(compitum, '__version__', 'unknown'))
print('Compitum modules:', compitum.__all__)

```

    Compitum version: 0.1.1
    Compitum modules: ['router', 'metric', 'constraints', 'coherence', 'boundary', 'control', 'energy']


## Next Steps

- Explore API docs in `src/compitum/`.
- Check `examples/` for scripts that use the router and metrics.
- See the Wiki for walkthroughs and deeper explanations.



</details>
<!-- NOTEBOOK:getting_started:END -->




