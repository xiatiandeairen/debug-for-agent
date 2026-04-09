<p align="center">
  <h1 align="center">debug-for-agent</h1>
  <p align="center">
    Structured debugging workflow for Claude Code — 4-dimension classification, 3-layer hypothesis convergence, single session document.
  </p>
</p>

<p align="center">
  <a href="#installation">Installation</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#contributing">Contributing</a>
</p>

<p align="center">
  <a href="https://github.com/xiatiandeairen/debug-for-agent/actions/workflows/ci.yml"><img src="https://github.com/xiatiandeairen/debug-for-agent/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/xiatiandeairen/debug-for-agent/releases"><img src="https://img.shields.io/github/v/release/xiatiandeairen/debug-for-agent?include_prereleases" alt="Release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License"></a>
</p>

---

## What is this?

**debug-for-agent** is a [Claude Code plugin](https://docs.anthropic.com/en/docs/claude-code) that gives AI agents a structured debugging workflow. Instead of letting the agent thrash between random hypotheses, Debug enforces systematic diagnosis with upfront classification, layered hypothesis convergence, and a persistent session document.

**The problem:** AI agents debugging issues often jump to conclusions, pursue wrong hypotheses without validation, lose track of what has been tried, and fail to distinguish symptoms from root causes.

**The solution:** Debug classifies the problem across 4 dimensions first, then converges hypotheses through 3 layers (zone → mechanism → root cause), running each hypothesis through explicit verification before accepting or retreating. All state lives in a single session document.

### Key Features

- **4-dimension classification** — Problem Type, Change Scope (via git), Reproducibility, Environment assessed before any hypothesis
- **3-layer hypothesis convergence** — Zone (WHERE it fails) → Mechanism (HOW it fails) → Root Cause (WHY it fails)
- **5 phases** — classify → collect → hypothesize → verify → fix → record
- **Single session document** — `.debug/{session-id}.md` holds all state: classification, hypotheses, verification results, fix summary
- **Direction adjustment** — When hypotheses fail: retreat layer, challenge classification, expand info, or escalate
- **Structured verification methods** — read-code, run-test, add-log, isolate, git-bisect

## Installation

### As a Claude Code plugin (recommended)

Clone into your project's plugins directory:

```bash
# Navigate to your project
cd your-project

# Add as a git submodule (recommended)
git submodule add https://github.com/xiatiandeairen/debug-for-agent.git src/plugins/debug

# Or clone directly
git clone https://github.com/xiatiandeairen/debug-for-agent.git src/plugins/debug
```

Register in your `.claude/settings.json`:

```json
{
  "plugins": ["src/plugins/debug"]
}
```

### Verify installation

Once installed, the following slash command becomes available in Claude Code:

```
/debug    — Launch a structured debugging session
```

## Quick Start

```
> /debug The app crashes on startup after the latest dependency update

# Debug classifies the problem:
#   problem_type: crash
#   change_scope: dependency update (git diff shows package changes)
#   reproducibility: consistent
#   environment: local dev
#
# Hypotheses → Zone: startup initialization path
# Hypotheses → Mechanism: incompatible API in updated dependency
# Hypotheses → Root Cause: breaking change in dep v2.x init signature
#
# Verification: read-code → confirm → fix → record
```

The classify phase produces a focused starting zone. Debug then drills through mechanism and root cause layers, verifying each hypothesis before proceeding. Results are recorded in `.debug/{session-id}.md`.

## Architecture

```
debug-for-agent/
├── .claude-plugin/
│   └── plugin.json        # Name, version, description
└── skills/
    └── debug/
        └── SKILL.md       # Full debugging workflow definition
```

### 4-Dimension Classification

| Dimension | Values |
|-----------|--------|
| Problem Type | crash / build / logic / flaky |
| Change Scope | git diff scope (point / module / system / none) |
| Reproducibility | consistent / intermittent / environment-specific |
| Environment | local / CI / staging / production |

Classification happens before any hypothesis. Misclassification is the most common source of wasted debugging cycles — the classify phase is mandatory and cannot be skipped.

### 3-Layer Hypothesis Convergence

```
Zone (WHERE)
    │  "The failure originates in the auth module startup path"
    ▼
Mechanism (HOW)
    │  "The token refresh logic calls an API that changed signature"
    ▼
Root Cause (WHY)
       "dep v2.x removed the legacy `refresh(token:)` method"
```

Each layer must be verified before descending. If verification fails, the agent retreats to the previous layer rather than pushing forward on a wrong track.

### 5 Phases

| Phase | What happens |
|-------|-------------|
| **classify** | Assess 4 dimensions, write classification to session doc |
| **collect** | Gather error messages, logs, relevant code, git history |
| **hypothesize** | Generate zone → mechanism → root cause hypothesis chain |
| **verify** | Test each hypothesis using structured verification methods |
| **fix** | Implement minimal targeted fix, confirm it resolves the symptom |
| **record** | Write summary to session doc: root cause, fix, what-was-tried |

### Verification Methods

| Method | When to use |
|--------|------------|
| `read-code` | Trace execution path, inspect signatures |
| `run-test` | Confirm hypothesis with existing or targeted tests |
| `add-log` | Surface runtime state when static analysis is insufficient |
| `isolate` | Narrow the failing surface with a minimal reproduction |
| `git-bisect` | Find the exact commit that introduced the regression |

### Direction Adjustment

When a hypothesis fails verification, Debug does not guess randomly. It picks the appropriate adjustment:

| Trigger | Response |
|---------|---------|
| Mechanism hypothesis fails | Retreat to zone layer, re-evaluate WHERE |
| Multiple zone hypotheses fail | Challenge classification, re-assess problem type |
| Root cause unclear after mechanism confirmed | Expand info collection (logs, traces) |
| Beyond agent capability | Escalate with structured summary for human review |

### Session Document (runtime)

Each debug session creates a document:

```
.debug/{session-id}.md
├── Classification     # 4 dimensions assessed
├── Info Collected     # Errors, logs, relevant code
├── Hypothesis Chain   # Zone → Mechanism → Root Cause (with status)
├── Verification Log   # What was tried, what it showed
└── Fix Summary        # Root cause confirmed, fix applied, resolution
```

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feat/my-feature`)
3. Make your changes
4. Submit a pull request

## License

[MIT](LICENSE)
