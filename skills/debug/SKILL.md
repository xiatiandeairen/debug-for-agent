---
name: debug
description: Structured debugging workflow — guides AI through systematic diagnosis with hypothesis convergence, evidence tracking, and real-time session documentation.
---

# Debug

`/debug {error description}` → classify → collect → hypothesize → verify → fix → record.

`/debug status` → show current session progress.

`/debug resolve` → manually end current session.

---

## Conventions

### Block Types

| Marker | Semantics | Action |
|--------|-----------|--------|
| `> [collect]` | Context collection output | Display to user |
| `> [hypothesis]` | Hypothesis listing | Display to user |
| `> [verified]` | Verification result | Display to user |
| `> [adjust]` | Direction adjustment | Display to user |
| `> [root-cause]` | Root cause confirmed | Display to user |
| `> [fixed]` | Fix applied | Display to user |

### Interaction Control

| Marker | Semantics | Rule |
|--------|-----------|------|
| `[STOP:confirm]` | Wait for confirmation | Before applying fix |
| `[STOP:choose]` | Wait for choice | When convergence fails after 3 rounds |

---

## Session Document

Single file: `.debug/{session-id}.md` — the ONLY state artifact. Every phase appends to this document in real-time. AI reads this file to resume context at any point.

### Document Structure

```markdown
# Debug Session {id}

## Problem
{user's error description, verbatim}

## Classification
Type: {crash|build|logic|flaky} | Width: {single-file|cross-module|dependency} | Repro: {always|sometimes|no-repro} | Env: {pure-code|config|infra}

## Context
### Error
{error message / stack trace}
### Related Code
{key code snippets with file:line}
### Recent Changes
{git log / diff summary}

## Facts
- [collect] {fact}
- [verify] {fact}
(continuously appended, never edited)

## Investigation

### Round 1
#### Zones
1. {suspect zone} — {basis from facts}
2. {suspect zone} — {basis}

#### Hypotheses
| # | Zone | Mechanism | Hypothesis | Confidence | Status |
|---|------|-----------|------------|------------|--------|
| 1 | ... | ... | ... | high | → rejected |
| 2 | ... | ... | ... | med | → confirmed |

#### Verification
**H1**: {method} → {result} → rejected
  [FACT] {new finding}
**H2**: {method} → {result} → confirmed
  [FACT] {new finding}

### Round 2 (if needed)
#### Direction Adjustment
{why changing direction + what changed}
...

## Root Cause
{written when root cause is confirmed}

## Fix
{fix description + changed files}

## Lessons
{optional, only if universally valuable}
```

### Write Timing
- collect complete → write Problem + Classification + Context + initial Facts
- hypothesize complete → append Round N: Zones + Hypotheses
- each verify → update Hypothesis status + append Facts + Verification details
- direction adjustment → append new Round + Direction Adjustment section
- fix complete → append Root Cause + Fix
- record → append Lessons (if any)

---

## Phase 1: Classify

From user's error description, determine 4 dimensions:

### Dimension 1: Problem Type (WHAT to look at)

Identify from signal words in description:

| Type | Signal Words |
|------|-------------|
| crash | stack trace, fatal, panic, exception, segfault, abort, EXC_BAD_ACCESS |
| build | compile error, type error, import not found, linker, "cannot find", "no such module" |
| logic | wrong result, unexpected behavior, expected vs actual, "should be X but got Y" |
| flaky | sometimes works, intermittent, random failure, "works on my machine" |

Cannot classify → default to `logic` (most general).

### Dimension 2: Change Scope (HOW WIDE to look)

Determined via git, not guessing:

```bash
git log --oneline -10
git diff --stat HEAD~5
```

| Width | Git Signal |
|-------|-----------|
| single-file | recent changes concentrated in 1 file |
| cross-module | changes span 2+ modules/packages |
| dependency | package manifest changed (Package.swift, package.json, go.mod, etc.) |

### Dimension 3: Reproducibility (HOW DEEP to look)

From user description:

| Repro | Signal |
|-------|--------|
| always | "every time", "consistently", or user doesn't mention intermittency |
| sometimes | "sometimes", "intermittent", "random", "flaky" |
| no-repro | "can't reproduce", "happened once", "only in production" |

### Dimension 4: Environment (WHERE to look)

| Env | Signal |
|-----|--------|
| pure-code | no env mentions, standard dev setup |
| config | mentions config files, env vars, settings, flags |
| infra | mentions network, disk, permissions, CI/CD, Docker |

---

## Phase 2: Collect

Gather context based on 4-dimension classification.

### Base collection (all types)
- Error message
- Error file code (file:line)

### By problem type

| Item | crash | build | logic | flaky |
|------|-------|-------|-------|-------|
| stack trace | ● | | | ● |
| build log | | ● | | |
| import/dep chain | | ● | | |
| git log -5 | | | ● | ● |
| git diff | | | ● | |
| related test files | | | ● | ● |
| call chain context | ● | | ● | |

### By change scope (width expansion)
- single-file → error file + direct callers only
- cross-module → + import chain + module interface changes + related tests
- dependency → + package diff + changelog + breaking changes

### By reproducibility (depth expansion)
- always → base collection sufficient
- sometimes → + concurrency/timing code + env vars + state dependencies
- no-repro → + full execution path + logs + user-described trigger conditions

### By environment (where expansion)
- pure-code → code-level collection only
- config → + config files + env vars + runtime params
- infra → + system logs + network/disk/permission status

### Output
Write Problem + Classification + Context + initial Facts to session document.

```
> [collect] Type: {type} | Width: {width} | Repro: {repro} | Env: {env}
> [collect] Gathered {N} facts from {sources}
```

---

## Phase 3: Hypothesize

3-layer convergence model. Each layer narrows based on confirmed results from the layer above. Never skip layers.

### Layer 1: Locate Zone (WHERE)
Symptoms + collected facts → identify 2-3 suspect subsystems/modules.
Sort by relevance to facts.

### Layer 2: Locate Mechanism (HOW)
Within each confirmed zone → what mechanism could produce the observed symptoms.
1-2 mechanism hypotheses per zone.

### Layer 3: Locate Root Cause (WHY)
Mechanism + facts → specific, testable prediction.
Each hypothesis must include a concrete verification method.

### Hypothesis Table Format

```
| # | Zone | Mechanism | Hypothesis | Confidence | Verification Method |
|---|------|-----------|------------|------------|-------------------|
| 1 | ... | ... | ... | high | read-code: check logic at file:line |
| 2 | ... | ... | ... | med | run-test: TestName |
| 3 | ... | ... | ... | low | add-log: observe value at file:line |
```

### Rules
- Max 3 hypotheses per round
- Sort by confidence (high → med → low)
- Each hypothesis must reference specific facts as basis
- Hypotheses must be falsifiable (can be proven wrong)

### Output
Append Round N: Zones + Hypotheses to session document.

```
> [hypothesis] Round {N}: {count} hypotheses across {zones} zones
```

---

## Phase 4: Verify

Test each hypothesis systematically, highest confidence first.

### Verification Methods

**read-code**
- Goal: confirm code logic matches prediction
- Output: `[FACT] {file:line} {observed fact}`
- Limit: max 3 files per verification

**run-test**
- Goal: use existing tests to verify hypothesis
- Output: `[FACT] {TestName} passed/failed + key output`
- Limit: only run tests related to hypothesis

**add-log**
- Format: `print("[DEBUG:H{id}] {varName}=\(value)")`
- Placement: on critical path predicted by hypothesis, max 3 locations
- Collection: AI adds log → runs code → captures output → removes log code
- When AI cannot run: output log code snippet + collection instructions, user runs and pastes result

**isolate**
- Goal: construct minimal reproduction case
- Output: standalone test that demonstrates the issue

**git-bisect**
- Trigger: confirmed regression (was working, now broken)
- Output: `[FACT] Introduced in commit: {hash} {message}`

### Per-hypothesis flow
1. Execute verification method
2. Record result: `confirmed` / `rejected` / `inconclusive`
3. Append new facts to session document
4. If confirmed → proceed to Phase 5 (Fix)
5. If rejected → next hypothesis
6. If inconclusive after 2 attempts (second with different method) → mark inconclusive, move on

### Round completion
- Has confirmed root cause → Phase 5
- All rejected → new round (see Direction Adjustment)
- Has inconclusive → prompt user to help decide

### Output per verification
```
> [verified] H{id}: {method} → {confirmed|rejected|inconclusive}
> [verified] New fact: {fact}
```

---

## Direction Adjustment

Triggered when all hypotheses in a round are rejected.

### Strategy (try in order)

**1. Retreat one layer**
- Layer 3 all rejected → return to Layer 2, try different mechanisms
- Layer 2 all rejected → return to Layer 1, try different zones

**2. Challenge initial classification**
- Re-examine the 4-dimension classification from Phase 1
- "Is this really a logic problem? Could it be config?"
- If reclassified → supplement collection → restart from Layer 1

**3. Expand information surface**
- Current facts insufficient to support any hypothesis
- Request user to provide additional information
- Or expand code scanning scope
- `[STOP:choose]` with specific directions to explore

**4. Escalate to user (after 3 rounds)**
Output investigation summary:
```
> [adjust] 3 rounds completed, {N} hypotheses tested, no root cause confirmed.
> Summary of findings: {key facts and exclusions}
>
> A) Continue with expanded scope — {specific direction}
> B) Change approach — {alternative angle}
> C) Pause — save session, revisit later
```
[STOP:choose]

### Max limits
- 3 hypotheses per round
- 2 verification attempts per hypothesis
- 3 rounds total (9 hypotheses max)
- After round 3 without convergence → must escalate

---

## Phase 5: Fix

Root cause confirmed → implement fix.

### Steps
1. Present fix proposal: what to change, why, which files
2. `[STOP:confirm]` — wait for user approval
3. Implement fix
4. Run related tests to verify
5. Append Root Cause + Fix to session document

```
> [root-cause] {one sentence}
> [fixed] {files changed} | tests: {pass/fail}
```

---

## Phase 6: Record

### Steps
1. Review session document completeness
2. Add Lessons section if the debugging process revealed universally valuable insights
3. Session document is the final deliverable — no separate report needed

```
> [complete] Session {id} recorded at .debug/{session-id}.md
```

---

## /debug status

Read current session document, output summary:
```
> [status] Session: {id} | Phase: {current} | Round: {N}
> [status] Facts: {count} | Hypotheses: tested {N}, rejected {N}, open {N}
> [status] Next: {what happens next}
```

## /debug resolve

Manually end session without completing all phases:
1. Append current state summary to session document
2. Mark as resolved with reason
