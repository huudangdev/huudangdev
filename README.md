###### TECHNICAL MONOGRAPH · AGENT SYSTEMS, EPISODIC MEMORY & VERIFICATION HARNESSES

# Persistent Multi-Agent Engineering via Git-Native Knowledge Vaults and Four-Beat Cognitive Loops

**Nguyễn Trần Hữu Đăng** · Systems Engineering & AI Architecture @ Apero · Ho Chi Minh City  
[`mailto:dang.nguyentranhuu@gmail.com`](mailto:dang.nguyentranhuu@gmail.com) · [`linkedin.com/in/nguyentranhuudang`](https://www.linkedin.com/in/nguyentranhuudang/) · [`github.com/huudangdev`](https://github.com/huudangdev)

---

### Abstract

Stateless Large Language Model (LLM) invocations degrade on long-horizon software engineering tasks due to **inter-session context evaporation** and **unverified state mutation**. Existing memory architectures often rely on local desktop daemons (`localhost` MCP servers), introducing a single point of failure when headless coding agents execute inside isolated sandboxes or worktrees.

In this work, we present a **vault-first, daemon-free cognitive architecture** deployed across production engineering workflows at **Apero**:
1. **Five-Layered Heliocentric Runtime ($\mathcal{L}_1 \dots \mathcal{L}_5$)**: Decoupling raw inference and capability boundaries ($\mathcal{L}_1$) from multi-agent swarm orchestration ($\mathcal{L}_2$), four-beat asynchronous memory consolidation ($\mathcal{L}_3$), sandboxed worktree execution ($\mathcal{L}_4$), and Git-native episodic storage ($\mathcal{L}_5$).
2. **Five Independent Obsidian Git Vaults (`apero-wiki-ahw`)**: Partitioning institutional knowledge into `vaults/forge` (build history, architectural decisions, post-mortems), `vaults/dev` (framework invariants), `vaults/research` (literature & benchmarks), `vaults/work` (AP specifications & contracts), and `vaults/personal` (epistemic notes). Target selection is resolved in $O(1)$ without LLM overhead via a 6-rule deterministic first-match working-directory classifier $\mathcal{R}(\text{cwd}) \to V_{\text{vault}}$ (`wiki route`: explicit `--vault` override $\succ$ `.wiki.json` binding $\succ$ repo-root signature $\succ$ path-prefix match $\succ$ domain remote match $\succ$ `personal` fallback).
3. **Four-Beat Asynchronous Loop & Capability Split**: Enforcing an OS-level privilege boundary between read-only inference ($\text{llm}() : \mathcal{V} \times \mathcal{Q} \to \text{Context}$, achieving **$t_{\text{recall}} = 188\text{ ms}$** vs. a $500\text{ ms}$ SLA budget) and post-commit state mutation ($\text{llm\_write}() : \text{Diff} \times \text{Trace} \to \Delta \mathcal{V}$), verified by a 5-gate adversarial harness ($62/62$ passing test suites).

---

### §1. Runtime Topology & Architectural Thesis

Rather than categorizing software systems by surface syntax, we model autonomous software engineering as a **coupled dynamical system**. At the origin sits deterministic human architectural intent; orbiting in concentric Keplerian shells ($\mathcal{L}_1 \dots \mathcal{L}_5$, $T_k \propto a_k^{3/2}$) are five isolated runtime boundaries that govern how multi-agent swarms perceive, mutate, and verify codebases.

<img src="./assets/solar/solar-orbits-light.svg" width="100%" alt="Figure 1.1: Heliocentric Runtime Topology of the Five-Layer Cognitive Architecture" />

<br/>

<img src="./assets/solar/solar-about-light.svg" width="100%" alt="Section 1.2: Principal Investigator & Research Thesis" />

---

### §2. Stratified Knowledge Graph & Four-Beat Memory Loop (`apero-wiki-ahw`)

When $N \ge 10$ heterogeneous coding agents (Claude Code, Gemini Antigravity, Cursor, Codex) operate concurrently across isolated Git worktrees, episodic memory cannot depend on a mutable SQLite lock or a running GUI daemon. We formulate institutional memory as a **directed stratified state-transition graph** $G = (V_{\text{vault}} \cup B_{\text{loop}} \cup S_{\text{sys}}, E)$ with $|V| = 15$ vertices, $|E_{\text{dir}}| = 16$ directed transition edges, and $|E_{\text{hub}}| = 14$ radial routing spokes persisted entirely as plain Markdown files across five independent Git repositories:

- **Beat 1 — Post-Commit Session Ingest ($\text{llm\_write}$)**: Git `post-commit` hooks extract session transcripts, AST diffs, and failure traces, invoking `llm_write()` out-of-band to append structured Markdown episodes into `vaults/forge`.
- **Beat 2 — Tier-1 Synchronous Recall ($t_{\text{recall}} = 188\text{ ms}$)**: Prior to tool execution, agents invoke `wiki brief` (`llm -p`), reading a pre-compiled context manifest in $188\text{ ms}$ ($62.4\%$ headroom below the $500\text{ ms}$ latency SLA).
- **Beat 3 — Tier-2 Asynchronous Task Briefing**: A background daemon queries hybrid `BM25 + Vector + Graph` indices to pre-warm task-specific synthesis caches without blocking the primary agent turn.
- **Beat 4 — Gated Pattern Distillation**: Periodic consolidation promotes recurring operational traces into reusable `.agents` skills only when support exceeds the promotion threshold ($\ge 15$ distinct patterns with $\ge 3$ verified sessions each).

<img src="./assets/solar/vault-graph-light.svg" width="100%" alt="Figure 2.1: Stratified Graph Topology of Apero Wiki (AHW) Five-Vault Memory and Four-Beat Loop" />

<img src="./assets/solar/vault-legend-light.svg" width="100%" alt="Figure 2.1 Legend: 5 Git Obsidian Vaults, 4-Beat Loop, Hybrid RAG, 5-Gate Verifier" />

---

### §3. Reference Implementations & Empirical Systems

The formal primitives in §1–§2 are instantiated across four open-source production systems:

<p align="center">
  <a href="https://github.com/huudangdev/apero-ahw-skills"><img src="./assets/solar/solar-card-0-light.svg" width="49%" alt="System 3.1: apero-wiki-ahw & skills — Five-vault Obsidian Markdown memory and 4-beat async loop" /></a>
  <a href="https://github.com/huudangdev/.agents"><img src="./assets/solar/solar-card-1-light.svg" width="49%" alt="System 3.2: .agents (Swarm Harness) — 130+ composable agent skills and 5-Gate Adversarial Tri-Audit" /></a>
</p>
<p align="center">
  <a href="https://github.com/huudangdev/open-design"><img src="./assets/solar/solar-card-2-light.svg" width="49%" alt="System 3.3: open-design — Local-first generative UI engine binding 20+ coding agent CLIs" /></a>
  <a href="https://github.com/huudangdev/Understand-Anything"><img src="./assets/solar/solar-card-3-light.svg" width="49%" alt="System 3.4: Understand-Anything — Polyglot AST and dependency knowledge graph compiler" /></a>
</p>

---

### §4. Five-Gate Adversarial Verification & 3D Spatiotemporal Contribution Topology

Every mutation across $\mathcal{L}_1 \dots \mathcal{L}_5$ traverses a **5-Gate Adversarial Verification Pipeline** enforcing Segregation of Duties (SoD — zero self-approval): **Gate 1** (Multi-Agent Contract Synthesis), **Gate 2** (TDD Red Counterexample Proof), **Gate 3** (Worktree Sandbox Implementation & Zero-Lint Gate), **Gate 4** (Adversarial Tri-Audit: Scope, Security, Anti-Cheat), and **Gate 5** (Exact-HEAD End-to-End Verification across $62/62$ test suites).

To visualize longitudinal engineering throughput ("**The City Built This Year**"), Figure 4.2 projects the 52-week commit history onto a **3D isometric spatiotemporal lattice** $(w, d, z_{w,d}) \in \{1..52\} \times \{1..7\} \times \mathbb{N}_0$, where prism elevation $z_{w,d}$ encodes daily verified commit density (reaching $\max z_{w,d} = 121$ commits/day across $\sum z_{w,d} = 2,177$ annual contributions).

<img src="./assets/solar/solar-stack-light.svg" width="100%" alt="Table 4.1: Empirical Subsystem Verification & SLA Compliance Across Layers L1-L5" />

<br/>

<img src="./assets/solar/solar-log-light.svg" width="100%" alt="Figure 4.2: 3D Isometric Spatiotemporal Contribution Topology — The City Built This Year (52-Week Volumetric Commit Lattice)" />

---

<sub><b>Colophon & Archival Specification</b> · Typeset as a self-contained Daylight Archival Monograph (`Geist` & `Geist Mono`, calibrated Prussian Slate `#1E3A5F`, Deep Teal `#0F766E`, and Terracotta `#9A3412` on `#FAF9F5` archival paper plates with $\ge 6.18:1$ WCAG AA/AAA contrast across both light and dark host themes). Animated SVG schematics implement Keplerian orbital kinematics ($T \propto a^{3/2}$), 3D isometric volumetric extrusion, and cubic-bezier spline propagation with full `prefers-reduced-motion` accessibility compliance.</sub>
