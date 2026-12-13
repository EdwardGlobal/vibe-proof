**English** | [简体中文](README.zh-CN.md)

# Vibe-Proof

> **Catch hidden branches, stale docs, and false-green tests before they ship.**

An Agent Skill that turns vague anxieties (*"will this break?"*, *"are these tests actually testing anything?"*, *"can we make this 50x faster without breaking data?"*) into concrete, empirical engineering checks.

---

## Why Vibe-Proof?

AI coding agents love reporting *"All tests passed"* or *"HTTP 200 OK"*—even when edge cases were skipped, UI state never persisted, or tests mocked out the very bug you fixed.

**Vibe-Proof** keeps you out of the false-green trap:
- **Zero module memorization**: Just name `vibe-proof` and say what you're worried about. The agent automatically selects **1–2 modules** based on your stage and explains why in one plain sentence.
- **Plain-language first**: Statecharts use zero code variable names (max 20 arrows); Feature Maps fit on 30–40 line cards; reports separate **Verified** from **Still Unknown**.
- **Empirical over optimistic**: Checks real persisted side effects, runs mutation checkups to catch weak tests, and enforces strict before/after guardrails on 10x–100x optimizations.

---

## Auto-Routed Modules

| Your Stage & Worry | Auto-Selected Module | What You Get |
|---|---|---|
| Before coding: multi-step flow might miss cancel, retry, or timeouts | **A · Plain-Language Statechart** | Mermaid diagram (<= 20 arrows, plain words) + 3–5 invariants |
| Growing project: humans & AI keep forgetting old capabilities | **B · Feature Map** | Maintainable 30–40 line cards (`User POV`, `Proof bar`, `Gotchas`) |
| After coding: afraid of false-green tests or regressions | **C · Anti-False-Green Verification** | Real side-effect checks, property regressions, mutation checkups, randomized UI tests |
| Need 10x–100x speedup or major code slimming safely | **D · Delusional + Empirical Optimization** | Bottleneck evidence + approval gate + same-env before/after benchmarks |

---

## Use Cases & Example Prompts

### 1. Mapping Complex Flows Before Coding *(Auto-routes to Module A)*
- **Prompt**:
  > *"I'm building a checkout flow with coupons, timeout cancellation, and offline retries. Use `vibe-proof` to sanity-check it before we write code."*
- **What you get**: A plain-language Mermaid flowchart (nodes like *"Checking payment"*, *"Outcome unknown"*) with <= 20 arrows and 3–5 invariants (e.g., *"An order can never be charged twice"*), so you can spot dead ends before coding.

### 2. Keeping Long-Running Projects Maintainable *(Auto-routes to Module B)*
- **Prompt**:
  > *"This project has grown fast and new edits keep breaking old entry points. Use `vibe-proof` to map out our features."*
- **What you get**: Compact 30–40 line Feature Cards in `docs/features/` capturing sub-features, user perspective, replayable proof steps, and known gotchas.

### 3. Catching "False-Green" Tests & Real Side Effects *(Auto-routes to Module C)*
- **Prompt**:
  > *"Use `vibe-proof` to empirically verify our save and export flow—I want to be sure the tests aren't just passing on paper."*
- **What you get**: Re-opening saved records and re-parsing exported files independently, plus optional **Mutation Checkups** (injecting 5–8 single-point fake bugs in an isolated copy to prove the test suite actually catches them).

### 4. High-Leverage Speedups Without Breaking Correctness *(Auto-routes to Module D + C)*
- **Prompt**:
  > *"This data scan script takes 3 minutes. Use `vibe-proof` to aim for a 50x speedup while guaranteeing zero data loss."*
- **What you get**: Baseline measurements first, a bottleneck-backed proposal for your approval, and same-environment before/after comparisons (p95 latency, throughput, peak memory, error rate).

---

## Installation

### Option 1: Copy & Paste to Your AI Agent (Recommended)

Copy one of the prompts below and send it directly to your AI Agent (Antigravity, Codex, Claude Code, Cursor, etc.):

**Install English Version (Default):**

```text
Please install the vibe-proof skill from https://github.com/EdwardGlobal/vibe-proof (using the root SKILL.md and references/ folder) into my agent skills directory and enable it.
```

**Install Simplified Chinese Version (`zh-CN/`):**

```text
Please install the Chinese version of the vibe-proof skill from https://github.com/EdwardGlobal/vibe-proof (using the zh-CN/SKILL.md and zh-CN/references/ folder) into my agent skills directory and enable it.
```

### Option 2: CLI Installation

**English Version (Default Root):**

```bash
npx skills add EdwardGlobal/vibe-proof
```

Or install into your personal skills directory:

```bash
python install-personal-skill.py --repo EdwardGlobal/vibe-proof
```

**Simplified Chinese Version (`zh-CN/`):**

```bash
npx skills add EdwardGlobal/vibe-proof --path zh-CN
```

Or with `install-personal-skill.py`:

```bash
python install-personal-skill.py --repo EdwardGlobal/vibe-proof --path zh-CN
```

---

## Repository Structure

```text
vibe-proof/
├── SKILL.md                      # English Skill (default)
├── references/                   # English templates
│   ├── statechart-and-feature-map.md
│   └── empirical-verification.md
├── zh-CN/                        # Simplified Chinese Skill
│   ├── SKILL.md
│   └── references/
│       └── ...
├── README.md                     # English documentation
├── README.zh-CN.md               # Chinese documentation
└── LICENSE                       # MIT License
```

---

## Companion Skill

Pair **`vibe-proof`** (verification, statecharts & empirical optimization) with **[`pro-speak`](https://github.com/EdwardGlobal/pro-speak)** (translating plain-language feelings into professional specs before you build).

---

## License

[MIT](LICENSE)
