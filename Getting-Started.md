> Note: Notebooks are available in the repository.

>

> - Notebooks folder: https://github.com/PaulTiffany/compitum/tree/main/notebooks

> - Starter notebook: https://github.com/PaulTiffany/compitum/blob/main/notebooks/Getting_Started.ipynb

> - Notebook README: https://github.com/PaulTiffany/compitum/blob/main/notebooks/README.md



# Getting Started: From Repo Clone to First Routed Loop



Quick-Scan Infobox

| Aspect | Details |

|--------|---------|

| Target user | New educators and developers; Python basics assumed |

| Core goal | Set up a local environment, run a demo route, and review the certificate output for initial understanding |

| Time to first route | 10 minutes: clone, install, demo, inspect JSON |

| Key analogy | Preparing a lab station: assemble components, run the process, note observations (signals) |

| Prerequisites | Git, Python 3.10+; optional: text editor for JSON viewing |

| Known limitation | Installation assumes Unix-like shell; Windows users adjust activation commands |



---



## Onboarding Journey



This sequence guides from setup to first output, with each step building toward a complete route.



```mermaid

graph LR

    A[Clone repository] --> B[Set up virtual environment]

    B --> C[Install dependencies]

    C --> D[Run demo route]

    D --> E[Inspect certificate]

    E --> F[Review insights]

    style A fill:#e3f2fd,stroke:#01579b

    style B fill:#e8f5e9,stroke:#1b5e20

    style C fill:#fff3e0,stroke:#ef6c00

    style D fill:#fce4ec,stroke:#c2185b

    style E fill:#e3f2fd,stroke:#01579b

    style F fill:#e8f5e9,stroke:#1b5e20

```

Caption: Linear flow from clone to insights, highlighting key actions. Alt text: Horizontal graph with six nodes.



Follow these steps to achieve a working route; if a step fails, refer to troubleshooting.



---



## Core Principles Layer: Technical Backbone



Onboarding prioritizes reproducibility: editable installation for development, command-line entry for simplicity, and trace-enabled routes to reveal signals early.



### System Architecture



The router processes prompts through embedding, filtering, minimization, and certification.



```mermaid

flowchart TD

    subgraph Input

        A[User prompt] --> B[Embedding layer]

        B --> C[D=35 space]

    end



    subgraph Router["Router core"]

        C --> D[Constraint filter]

        D --> E["A x ≤ b"]

        E --> F[Free energy minimization]

        F --> G["E = α q - Σ β c"]

    end



    subgraph Output

        G --> H[Model selection]

        H --> I[Certificate JSON]

        I --> J[Quality scalars]

        I --> K[Feasibility flags]

        I --> L[Boundary diagnostics]

        I --> M[Drift signal]

    end



    style Router fill:#e3f2fd,stroke:#01579b

    style Input fill:#e8f5e9,stroke:#1b5e20

    style Output fill:#fff3e0,stroke:#ef6c00

```

Caption: Flow from input to output, showing constraint and energy steps. Alt text: Flowchart with three subgraphs (Input, Router, Output).



### Installation Flow



The process isolates dependencies in a virtual environment.



```mermaid

sequenceDiagram

    participant User

    participant Venv as Virtual environment

    participant Pip as Package manager

    participant Compitum as Compitum system



    User->>Venv: Create and activate

    Venv->>User: Isolated environment ready

    User->>Pip: pip install -e ".[dev]"

    Pip->>Compitum: Install core dependencies

    Pip->>Compitum: Install dev tools

    Compitum->>User: Ready for development

```

Caption: Sequence of installation actions. Alt text: Vertical sequence with four participants and six messages.



Dependencies include numpy/scipy for metrics, yaml for configurations, and pytest for checks. The editable mode (-e) links source changes directly.



### Demo Mechanics



The demo embeds the prompt, applies constraints, minimizes free energy, and writes a certificate with scalars, flags, diagnostics, and drift.



Command-line demo

```bash

compitum route --prompt "Prove binomial via generating functions." --trace > demo_trace.json

```



Code detail: parse your first certificate

```python

import json

from compitum.boundary import is_boundary



with open("demo_trace.json", "r", encoding="utf-8") as f:

    cert = json.load(f)



print(f"Free energy: {cert['free_energy']:.3f} | Feasible: {cert['feasible']}")

if is_boundary(cert['utilities']):

    print("Boundary detected — review for adjustments.")

```

Expected output

```

Free energy: -0.234 | Feasible: True

```

Note: If boundary is flagged, utilities show close values; adjust temperature in config.



---



## Notebook (Rendered)



<!-- NOTEBOOK:getting_started:BEGIN -->

Rendered notebook will be embedded here by CI.

<!-- NOTEBOOK:getting_started:END -->



---



## Approachable Layer: Educational Tie-In



Montessori parallel: as with cylinder blocks, initial mismatches prompt careful observation and adjustment. Repeated use builds reliable form recognition and independence.



Time estimate: 5–10 minutes to first insight (install, run one demo, inspect JSON).



---



## Troubleshooting




- CLI not found: ensure virtual environment is active and compitum is installed with `pip install -e .`.

- Import errors: reinstall in a clean environment and confirm Python 3.10+.

- Determinism: set seeds where applicable; minor variance is expected but drift should be stable.



