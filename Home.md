# Home: Compitum Wiki Landing—Your Bounded Map to Routing Insights
> **Quick-Scan Infobox**
> | Aspect | Details |
> |--------|---------|
> | **Target User** | Educators igniting classroom curiosities, developers forging custom flows, explorers charting geometric wilds—no gatekeeping, just gears. |
> | **Core Goal** | Your compass in curved space: Frictionless jumps to bootstrap, tweak, and unpack Compitum's emergent magic. |
> | **Time to First Nav** | 2 mins: Eye the TOC, leap to [[Getting-Started]] for a spark—cert in hand. |
> | **Key Analogy** | An OSRS world map reborn: Quest pins (recipes), lore scrolls (philosophy), gear grids (configs)—utility etched in every edge. |
> | **Live Resources** | Docs: [paultiffany.github.io/compitum](https://paultiffany.github.io/compitum/); Repo: [github.com/PaulTiffany/compitum](https://github.com/PaulTiffany/compitum). |
<!-- Hero: Tess Loop – Bounded Emergence in Motion -->
<div class="hero-tess" style="
  position: relative; 
  width: 100%; 
  height: 60vh; 
  overflow: hidden; 
  border-radius: 12px; 
  margin: 2rem 0;
  box-shadow: 0 8px 32px rgba(27, 94, 32, 0.2); /* Subtle green glow */
">
  <video 
    autoplay 
    muted 
    loop 
    playsinline 
    style="
      width: 100%; 
      height: 100%; 
      object-fit: cover; 
      filter: saturate(1.1) contrast(1.05); /* Manifold mood */
    "
    poster="./assets/tess-poster.jpg"  <!-- Optional: Static frame for fast load -->
  >
    <source src="https://raw.githubusercontent.com/PaulTiffany/compitum/main/assets/tess.mp4" type="video/mp4">
    <!-- Fallback: Graceful degrade -->
    <a href="https://raw.githubusercontent.com/PaulTiffany/compitum/main/assets/tess.mp4" style="display:block; text-align:center; padding:2rem;">
      Tess Loop: Geometric Grace in Motion – <em>Download to Dive</em>
    </a>
  </video>
  
  <!-- Overlay: Call to the Curve -->
  <div class="hero-overlay" style="
    position: absolute; 
    top: 0; left: 0; right: 0; bottom: 0; 
    background: linear-gradient(135deg, rgba(232, 245, 233, 0.8), rgba(255, 243, 224, 0.6)); /* Ethereal wash */
    display: flex; 
    flex-direction: column; 
    justify-content: center; 
    align-items: center; 
    text-align: center; 
    color: #1b5e20; 
    padding: 2rem;
  ">
    <h1 style="font-size: 3rem; margin: 0; font-weight: 300; text-shadow: 0 2px 4px rgba(0,0,0,0.1);">
      Compitum: Routes in Curved Insight
    </h1>
    <p style="font-size: 1.2rem; margin: 1rem 0; max-width: 600px; line-height: 1.5;">
      Geometric guards, mechanistic murmurs—unleash bounded emergence, one facet at a time.
    </p>
    <a href="[[Getting-Started]]" 
       style="
         background: #1b5e20; 
         color: white; 
         padding: 1rem 2rem; 
         border-radius: 50px; 
         text-decoration: none; 
         font-weight: 500; 
         transition: transform 0.2s ease; 
       "
       onmouseover="this.style.transform='scale(1.05)'"
       onmouseout="this.style.transform='scale(1)'"
    >
      Ignite Your First Route → 
    </a>
  </div>
</div>

---
## 🎛️ Core Principles Layer: The Manifold Mirror
This wiki pulses like Compitum itself: A network of bounded nodes (pages) woven by observer links (cross-refs), each unveiling the system's sinews—SPD metrics bending embedding arcs, linear constraints \( A x \leq b \) etching feasible frontiers, process signals (drift pulses, shadow whispers) fueling instantaneous descent. No vaporware vibes; every claim cashes out in code—`router.route()` spits certs with Lyapunov-locked traces, composable as sonnets.

- **Wiki Warp**: Bootstrap at [[Getting-Started]] for ignition; spiral to [[Usage-Guide]] for rhythms, [[Configuration]] for reins. Plumb depths via [[Philosophy]] (RL's quiet fire) and [[Design-Notes]] (Riemannian revelations).
- **Compitum Core**: Query router in quadratic realms: Prompts embed to \( \mathbb{R}^D \), models sieve through \( A x \leq b \) (cost veils, latency leashes), selections quench free energy \( E = \alpha q - \sum \beta c \) with mechanistic murmurs—no judges, just evidence etched (coherence constellations, boundary beacons).
- **Living Lattice**: Markdown-forged, GitHub-galvanized; PRs polish like gradient graces—low-rank for lightning scans, full SPD for starlit dives.

*Why this weave?* Bounded bites (infobox beacons, table trails) unlock unbounded burrows (collapsible caverns)—mirroring Compitum's gaze: Local precision, emergent panoramas, zero overload eclipses.

```mermaid
graph TD
    GS[[Getting-Started]] --> UG[[Usage-Guide]]
    UG --> CONF[[Configuration]]
    CONF --> API[[API-Reference]]
    GS --> PHIL[[Philosophy]]
    PHIL --> DN[[Design-Notes]]
    DN --> VER[[Verification]]
    UG --> COOK[[Cookbook]]
    COOK --> TROU[[Troubleshooting]]
    CONF --> OF[[Output-Format]]
    OF --> GLOSS[[Glossary]]
    API --> INTG[[Integration-Guide]]
    VER --> ROAD[[Roadmap]]
    PHIL --> ACC[[Accessibility]]
    subgraph "Onboard Orbit"
        GS
        UG
        CONF
    end
    subgraph "Practical Pulses"
        COOK
        TROU
        INTG
    end
    subgraph "Deep Dives"
        PHIL
        DN
        VER
        ACC
    end
    subgraph "Meta Maps"
        OF
        GLOSS
        ROAD
    end
    
    style GS fill:#e8f5e9,stroke:#1b5e20
    style PHIL fill:#fff3e0,stroke:#ef6c00
    style COOK fill:#e1f5fe,stroke:#01579b
```

**Figure 1**: Wiki as Wayfinder Graph—Core orbits spawn practical pulses, deep dives, meta maps. Click a node? Your quest awaits.

<details>
<summary>🔍 Cert Snapshot: Wiki in Miniature (Unfurl for Code Cravers)</summary>

A route's JSON cert? The system's haiku—compact cosmos:

```json
{
  "prompt": "Quadratic quest: Solve x² + 2x - 3 = 0",
  "free_energy": -0.15,  // Quenched quest cost
  "shadow_prices": [0.2], // Slack's secret value
  "drift_signal": 0.03,   // Stability's soft sigh
  "boundary": false       // Frontier? Not yet.
}
```

*Pro Tip:* `grep -r "certificate" .` in repo? Unearths 20+ threads—e.g., [[Output-Format]] schemas, ripe for remix.
</details>

---
## 👥 Approachable Layer: Sparks for the Classroom Cartographer
Slip into Compitum like a fresh module drop: Wiki as your weathered syllabus—zero bloat, all blueprints. Recipes in [[Cookbook]]? Your lab stations. "Why this setup?" in [[Philosophy]]? The fireside chat on flow. Educators: It's your facilitation forge—route prompts to unearth themes, signals as living rubrics (drift dips = discovery dawns). Echoes OSRS wiki's charm: Gear glyphs for glances (infoboxes), lore lairs for lore (expands).

- **Classroom Constellation**: Dispatch [[Getting-Started]] as warm-up—students route riddles, dissect shadows: "Ease the budget bound for bolder brains?"
- **Analogy Aurora**: TOC as skill constellation: Core crafts unlock advanced auras—forge your flow, one facet at a time.
- **Hurdle Halo**: Link labyrinth? Anchor at [[Glossary]]—your lexicon lantern, illuminating "SPD" to "signal symphony."

*Educator Ember:* Batch a cohort's curios—portfolios bloom with bespoke drifts. From abstract arcs to animated assemblies.

---
## 📋 Quick-Reference Toolkit: Constellation Compass
| Category | Pages | Focus | Jump If... |
|----------|--------|-------|------------|
| **Onboarding** | [[Getting-Started]], [[Usage-Guide]] | Ignite installs, CLI cantrips, cert conjurings. | "Spark my first route?" |
| **Tuning** | [[Configuration]], [[Output-Format]], [[Trace-Glossary]] | YAML yokes, JSON jewels, signal lexicons. | "Reign in the reins?" |
| **Practical** | [[Cookbook]], [[Integration-Guide]], [[Troubleshooting]] | Recipe runes, bench bindings, snag sorcery. | "Remix or rescue?" |
| **Core** | [[API-Reference]], [[Verification]] | Module mysteries, invariant incantations. | "Extend the ether?" |
| **Deeper** | [[Philosophy]], [[Design-Notes]], [[Accessibility]] | Ethereal ethos, rationale runes, inclusive incantations. | "Unveil the veil?" |
| **Meta** | [[Roadmap]], [[Release-Process]], [[FAQ]], [[Glossary]] | Horizon hexes, deploy dances, query quells, term tomes. | "Horizons or hints?" |

<details>
<summary>⚠️ Nav Nebula: Snags & Stars (Unveil for Wayward Wanderers)</summary>

| Snag | Symptom | Starshot | Metaphor |
|------|---------|----------|----------|
| **Link Eclipse** | 404 fog on [[Page]]. | Repo TOC trawl; "filename.md" hunt. | Faded flare—refocus the field. |
| **Tab Tempest** | Browser barrage. | Orbit order: Start → Usage → Config cadence. | Feast frenzy—savor one course. |
| **Term Twilight** | "Shadow?" Shrouded. | [[Glossary]] glow-up—Ctrl+F clarity. | Lexicon lost—lamp the ledger. |
| **Version Vortex** | v1.0 drift. | Tag tether; [[Roadmap]] radar. | Trail twist—scry the signs. |

*Nav Nectar:* Seed searches with "site:github.com/PaulTiffany/compitum [term]"—wiki whispers widen.
</details>

---
## 🌟 What is Compitum? (Elevator Ember: Ignite the Pitch)
Compitum: Query alchemist in quadratic quests—prompts alight in SPD-sculpted manifolds, models muster through \( A x \leq b \) veils (cost cloaks, latency lassos), paths picked by free-energy fades \( E = \alpha q - \sum \beta c \), audited by signal symphonies (sans sage judges). Updates orbit trust rings, explorations etch entropy—certificates chronicle the *why* of the way, not mere *whats*. Tailored for teaching titans: Abstract axioms to animated assemblies, local logics birthing boundless blooms.

*In a Breath:* Bounded router for boundless minds—geometric grace, mechanistic murmurs, emergent edges.

---
## 🚀 Next Steps: Orbit Your Odyssey
- **Ignite Instant**: Trail [[Getting-Started]]—whisper a quadratic whisper, cradle the cert's cadence.
- **Node Nomad**: Venture [[Philosophy]] for foundational fire, or [[Cookbook]] for culinary conjurings.
- **Forge Forward**: Stub spied? Fork the flame—PR with "wiki-enhance," co-craft the cosmos.

**Cosmic Companions**: TOC tapestry above; [[FAQ]] for fleeting flares; repo/docs for forge-fresh forges.

*Last Lit: November 05, 2025 · Compitum v1.0+ · Eternal Ember*  
---  
*Wiki as waypoint: Wander, weave, wonder—the manifold awaits your mark.*