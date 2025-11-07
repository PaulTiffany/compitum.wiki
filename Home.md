<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Home · Compitum Wiki</h1>
<h2>Quick-Scan Infobox</h2>

Aspect | Details
-- | --
Target user | Educators designing principled activities; developers building stable, auditable routing systems
Core goal | Explain what Compitum is, how it works, and where to start—without requiring RL background
Time to first insight | 5 minutes: run the quickstart and read the certificate
What you get | A router that makes verifiable choices using mechanistic signals (free energy, constraint slacks, coherence) and clear certificates
Limitations | Early-stage research code; small set of observers out of the box; performance depends on your embedding/model pool
Live resources | Docs site and repo links on the project README


<hr>
<h2>1) What Compitum Is</h2>
<p>Compitum is a <strong>bounded model router</strong>.<br>
It chooses a model for a prompt by solving a small, constrained problem with <strong>local signals</strong> instead of judge-dependent rewards.</p>
<ul>
<li>
<p><strong>Signals</strong> (measured every step): free energy change, constraint slacks, entropy, and a geometry-based coherence score.</p>
</li>
<li>
<p><strong>Constraints</strong>: latency, cost, diversity, safety, or your domain rules, encoded as linear bounds.</p>
</li>
<li>
<p><strong>Certificate</strong>: a machine-readable explanation of the decision (what was selected, <strong>why</strong>, and what would change if a constraint were relaxed—its <strong>shadow price</strong>).</p>
</li>
</ul>
<p>This wiki teaches the ideas and how to use them, one page at a time.</p>
<hr>
<h2>2) Five-Minute Quickstart</h2>
<h3>Code (minimal example)</h3>
<pre><code class="language-python">from compitum import Router, Observers, Constraints, EmbeddingPool

# 1) Pool and constraints
pool = EmbeddingPool.from_defaults()              # small set of text models
constraints = Constraints(
    latency_s_max=2.0,
    cost_usd_max=0.01,
    diversity_k_min=2,
)

# 2) Observers (mechanistic signals)
observers = Observers.default()                   # energy, coherence (KDE), boundary, entropy

# 3) Router
router = Router(pool=pool, observers=observers, constraints=constraints)

# 4) Route a prompt
prompt = "Summarize the key differences between mitosis and meiosis for grade 9."
decision = router.route(prompt)

# 5) Read the certificate
print(decision.certificate.to_json(indent=2))
</code></pre>
<h3>Expected output (trimmed)</h3>
<pre><code class="language-json">{
  "selected_model": "model_B",
  "utility": 7.9,
  "signals": {
    "free_energy": -0.18,
    "coherence": -0.9,
    "entropy": 1.7
  },
  "constraints": {
    "latency_s": {"bound": 2.0, "actual": 1.6, "slack": 0.4},
    "cost_usd": {"bound": 0.01, "actual": 0.008, "slack": 0.002},
    "diversity_k": {"bound": 2, "actual": 2, "slack": 0}
  },
  "shadow_price": {
    "cost_usd": 0.62
  },
  "boundary_flag": false
}
</code></pre>
<p><strong>How to read this:</strong> The choice met all constraints. The <strong>shadow price</strong> on cost is moderate, meaning loosening cost slightly might yield more utility.</p>
<hr>
<h2>3) The One-Page Picture</h2>
<p><strong>Alt text:</strong> Flow from prompt to decision with observers supplying signals; constraints bound the optimization; certificate explains the outcome.</p>
<pre><code class="language-mermaid">%% GitHub-safe; &lt;=15 nodes; palette applied in styles
graph TB
  A["Prompt"] --&gt; B["Embed prompt"]
  B --&gt; C["Evaluate candidate models"]
  C --&gt; D["Collect signals&lt;br/&gt;(free energy, coherence, entropy)"]
  D --&gt; E["Check constraints&lt;br/&gt;(latency, cost, diversity)"]
  E --&gt; F["Select model"]
  F --&gt; G["Certificate&lt;br/&gt;(decision + shadow price)"]

  subgraph Obs["Observers (signals)"]
    O1["Energy drift"]
    O2["KDE coherence"]
    O3["Entropy"]
    O4["Boundary check"]
  end

  D --- O1
  D --- O2
  D --- O3
  D --- O4

  style Obs fill:#fff3e0,stroke:#ef6c00,stroke-width:2px     %% Signals
  style A fill:#e3f2fd,stroke:#1565c0                         %% Learning
  style B fill:#e3f2fd,stroke:#1565c0
  style C fill:#e3f2fd,stroke:#1565c0
  style D fill:#fff3e0,stroke:#ef6c00
  style E fill:#e8f5e9,stroke:#2e7d32                         %% Control
  style F fill:#e8f5e9,stroke:#2e7d32
  style G fill:#fce4ec,stroke:#c2185b                         %% Output
</code></pre>
<p><strong>Caption:</strong> Signals are local and mechanistic; constraints bound the search; the certificate makes the decision auditable.</p>
<hr>
<h2>4) Montessori Parallel (For Educators)</h2>
<p><strong>Montessori:</strong> “Prepared environment” with <strong>control of error</strong>—materials and task design make the next step obvious.<br>
<strong>Compitum:</strong> A prepared <strong>geometric environment</strong>—an <strong>SPD metric</strong> shapes what is “near,” and constraints define safe exploration. Signals mark progress, not a grader.</p>
<p><strong>Alt text:</strong> Side-by-side mapping from classroom ideas to router concepts.</p>
<pre><code class="language-mermaid">graph LR
  subgraph Classroom
    M1["Prepared environment"]
    M2["Control of error"]
    M3["Freedom within limits"]
  end

  subgraph Router
    R1["SPD metric (what counts as near)"]
    R2["Signals (free energy, coherence)"]
    R3["Constraints (latency, cost, diversity)"]
  end

  M1 --&gt; R1
  M2 --&gt; R2
  M3 --&gt; R3

  style Classroom fill:#e8f5e9,stroke:#2e7d32
  style Router fill:#e3f2fd,stroke:#1565c0
</code></pre>
<p><strong>Classroom starter:</strong> Route a short-answer prompt. Ask students to interpret the <strong>certificate</strong>: Which constraint was tight? What does the <strong>shadow price</strong> suggest?</p>
<hr>
<h2>5) Where To Go Next</h2>
<ul>
<li>
<p><strong>Getting Started</strong> — install, run the quick demo, and read your first <strong>certificate</strong>.</p>
</li>
<li>
<p><strong>Usage Guide</strong> — routing options, observers, and outputs.</p>
</li>
<li>
<p><strong>Configuration</strong> — constraints, temperature, and SPD <strong>metric</strong> settings.</p>
</li>
<li>
<p><strong>Philosophy</strong> — why local signals and bounded control are preferable to judge-dependent rewards.</p>
</li>
<li>
<p><strong>Cookbook</strong> — worked examples (education, summarization, tool use).</p>
</li>
<li>
<p><strong>Verification</strong> — invariants and tests; how we check the signals.</p>
</li>
<li>
<p><strong>Glossary</strong> — definitions for terms used throughout the docs.</p>
</li>
</ul>
<blockquote>
<p>Time estimates<br>
• 5–10 minutes: Quickstart + certificate<br>
• 20–30 minutes: Configure constraints and re-route a small set<br>
• 45–60 minutes: Classroom pilot or integration into a simple app</p>
</blockquote>
<hr>
<h2>6) Terminology (used consistently in this wiki)</h2>
<ul>
<li>
<p><strong>shadow price</strong> — marginal utility gained if a bound is relaxed.</p>
</li>
<li>
<p><strong>free energy</strong> — the scalar we try to decrease step-by-step.</p>
</li>
<li>
<p><strong>SPD metric</strong> — a positive-definite matrix that defines distance in embedding space.</p>
</li>
<li>
<p><strong>certificate</strong> — the machine-readable explanation of a routing decision.</p>
</li>
</ul>
<hr>
<h2>7) Known Limitations</h2>
<ul>
<li>
<p>Certificates explain the router’s <strong>choice</strong>, not the internals of the external models you route to.</p>
</li>
<li>
<p>Coherence uses embedding geometry; results depend on the embedding model you select.</p>
</li>
<li>
<p>Current observers focus on text tasks; domain-specific observers are encouraged and documented in the extension guide.</p>
</li>
</ul>
<hr>
<h2>8) Reproducibility Notes</h2>
<ul>
<li>
<p>Set random seeds in your embedding or scoring layers when available.</p>
</li>
<li>
<p>Log certificates to a directory per run.</p>
</li>
<li>
<p>Keep constraint files in version control; compare <strong>shadow price</strong> trends across runs.</p>
</li>
</ul>
<hr>
<p><em>Last updated: 2025-11-07 · Compitum Wiki Home</em></p></body></html><!--EndFragment-->
</body>
</html>