\# Home: Compitum Wiki Landing—Your Bounded Map to Routing Insights



> \*\*Quick-Scan Infobox\*\*  

> | Aspect | Details |  

> |--------|---------|  

> | \*\*Target User\*\* | Educators, developers, and explorers; from CLI newbies to geometry tinkerers. |  

> | \*\*Core Goal\*\* | Orient you in the quadratic space: Quick paths to run, tune, and understand Compitum's mechanistic loops. |  

> | \*\*Time to First Nav\*\* | 2 mins: Scan contents, jump to \[\[Getting-Started]] for a route. |  

> | \*\*Key Analogy\*\* | Like an OSRS world map: Pins for quests (recipes), lore (philosophy), and gear (configs)—no filler, all utility. |  

> | \*\*Live Resources\*\* | Docs: \[https://paultiffany.github.io/compitum/](https://paultiffany.github.io/compitum/); Repo: \[https://github.com/PaulTiffany/compitum](https://github.com/PaulTiffany/compitum). |  



\## Core Principles Layer (Technical Backbone)

This wiki is Compitum's self-contained navigator: A graph of bounded nodes (pages) linked by observer queries (cross-refs), where each doc exposes the system's geometry—SPD metrics warping embedding distances, constraints \\( A x \\leq b \\) filtering feasible paths, and process signals (drift, shadows) as instantaneous rewards. No hand-wavy prose; every section ties to auditable code (e.g., `router.route()` outputs certs with Lyapunov-stable traces). The structure mirrors the tool: Hierarchical (contents TOC), modular (stubs for stubs), and emergent (links surface patterns like signal-to-config flows).



\- \*\*Wiki Flow\*\*: Start at \[\[Getting-Started]] for bootstrap; branch to \[\[Usage-Guide]] for loops, \[\[Configuration]] for bounds. Deepen via \[\[Philosophy]] (RL ethos) and \[\[Design-Notes]] (Riemannian rationale).  

\- \*\*Compitum Essence\*\*: A router for queries in quadratic space: Embed prompts to \\( \\mathbb{R}^D \\), select models via free-energy min \\( E = \\alpha q - \\sum \\beta c \\) under constraints, update stably with trust radii \\( r\_t \\). Outputs: Certificates auditing decisions—no judges, just mechanistic evidence (coherence KDEs, boundary entropies).  

\- \*\*Evolution\*\*: Markdown-driven, GitHub-hosted; PRs refine like iterative fits—low-rank for brevity, full SPD for depth.



\*Why this structure?\* Bounded for skim (infoboxes/tables), unbounded for dives (collapsibles)—echoes Compitum's observer design, preventing info overload.



<details>

<summary>Tech Dive: Cert as Wiki Microcosm (Collapsible for Tinkerers)</summary>



A route cert JSON is the system's "home page":  

```json

{

&nbsp; "prompt": "Quadratic proof query",

&nbsp; "free\_energy": -0.15,  // Min'd objective

&nbsp; "shadow\_prices": \[0.2], // Constraint sensitivities

&nbsp; "drift\_signal": 0.03,  // Stability check

&nbsp; "boundary": false      // Diagnostics flag

}

```

\*Pro Tip:\* Grep repo for "certificate" → Surfaces 20+ ties (e.g., \[\[Output-Format]] schemas).



</details>



\## Approachable Layer (Relatable Hooks for Educators)

Step into Compitum like a new classroom module: The wiki's your syllabus—no fluff means straight to the activities (recipes in \[\[Cookbook]]), with side notes on "why this desk arrangement?" (\[\[Philosophy]] on geometry). For teachers, it's a facilitation kit: Route student prompts to spot emergent themes, use signals as rubrics (low drift = aligned learning paths). Think OSRS wiki: Quick gear stats (infoboxes), quest spoilers optional (expand for math).



\- \*\*Classroom Tie-In\*\*: Assign \[\[Getting-Started]] as HW—kids route a math riddle, discuss cert shadows: "Loosen cost for creativity?"

\- \*\*Analogy Echo\*\*: Contents list as a skill tree: Core (usage/config) unlocks advanced (verification/roadmap)—level up your routes.

\- \*\*Common Hurdle\*\*: Lost in links? Bookmark \[\[Glossary]]—it's the spellbook for "SPD" to "process reward."



\## Quick-Reference Toolkit (Contents Navigator)

| Category | Pages | Focus | Jump If... |  

|----------|--------|-------|------------|  

| \*\*Onboarding\*\* | \[\[Getting-Started]], \[\[Usage-Guide]] | Install, CLI, first certs. | "How do I run it?" |  

| \*\*Tuning\*\* | \[\[Configuration]], \[\[Output-Format]], \[\[Trace-Glossary]] | YAMLs, JSON schemas, field defs. | "Customize bounds?" |  

| \*\*Practical\*\* | \[\[Cookbook]], \[\[Integration-Guide]], \[\[Troubleshooting]] | Recipes, benches, fixes. | "Batch demos or debug?" |  

| \*\*Core\*\* | \[\[API-Reference]], \[\[Verification]] | Modules, tests/invariants. | "Extend or validate?" |  

| \*\*Deeper\*\* | \[\[Philosophy]], \[\[Design-Notes]], \[\[Accessibility]] | Ethos, rationale, inclusivity. | "Why geometry? Inclusive outputs?" |  

| \*\*Meta\*\* | \[\[Roadmap]], \[\[Release-Process]], \[\[FAQ]], \[\[Glossary]] | Plans, deploys, Q\&A, terms. | "Future? Quick answers?" |  



<details>

<summary>Gotchas Table (Collapsible: Nav Snags)</summary>



| Issue | Symptom | Fix | Analogy |  

|-------|---------|-----|---------|  

| \*\*Dead Link\*\* | 404 on \[\[Page]]. | Check repo TOC; search "filename.md". | Wrong map pin—re-center. |  

| \*\*Overload\*\* | Too many tabs. | Prioritize: Started → Usage → Config loop. | Buffet line—sample first plate. |  

| \*\*Term Jumble\*\* | "What's a shadow?" | Ctrl+F in \[\[Glossary]]. | Lost word—flip to index. |  

| \*\*Outdated?\*\* | v1.0 mismatch. | Pin to tag; watch \[\[Roadmap]]. | Old trail—scout updates. |  



</details>



\## What is Compitum? (Elevator Pitch Layer)

Compitum routes queries through a geometrically constrained space: Prompts embed into SPD-warped manifolds, models filter via linear bounds \\( A x \\leq b \\), selections minimize free energy with auditable signals (no human judges). Updates stay stable (trust regions), explorations preserve entropy—yielding certificates that explain \*why\* this path, not just \*what\*. Built for educators: Turn abstract proofs into bounded debates, emergent patterns from local rules.



\## Next Steps: Your Loop

\- \*\*First Route\*\*: Follow \[\[Getting-Started]]—prompt something quadratic, unpack the cert.

\- \*\*Explore a Node\*\*: Pick \[\[Philosophy]] for the "why," or \[\[Cookbook]] for a recipe remix.

\- \*\*Contribute\*\*: Spot a stub? Fork and flesh—label "wiki-enhance" for collab.



See also: All contents above; \[\[FAQ]] for "Where next?"; external docs/repo for builds.

