# Four-Brain Skill — Design Spec

**Date:** 2026-05-01  
**Status:** Approved

---

## Overview

A Claude Code skill that auto-routes tasks to the right AI model. Claude stays in the driver's seat at all times; the other three brains are tools it calls.

| Brain | Model | Role |
|---|---|---|
| Claude | claude-sonnet / opus | Builder, driver, IDE harness — always in front |
| Codex | GPT-5.5 | Reviewer, second brain, rescue |
| Gemini | Gemini 2.5 Pro | Eyes, ears, long-context (video / audio / PDF / whole-repo) |
| DeepSeek | deepseek-chat / reasoner | Unit tests, algorithmic problems, scripts, automations |

---

## File Layout

```
four-brain/
  SKILL.md                    ← main orchestrator (routing rules, hard laws, startup check)
  references/
    routing-table.md          ← full decision matrix: trigger phrases → brain
    brain-codex.md            ← Codex: how to invoke, when, prompt patterns
    brain-gemini.md           ← Gemini: how to invoke, preprocessing pipelines
    brain-deepseek.md         ← DeepSeek: CLI commands, model selection
    output-log.md             ← brain-out/ filing format and compounding log spec
```

**Installation:** Users clone the repo and add the directory to their Claude Code skills path. No plugin packaging required — a single `SKILL.md` directory structure.

---

## Data Flow

Routing rules are embedded directly in `SKILL.md` — no file read on every message. Reference files are only loaded when a route is matched.

```
User message
  → Claude matches trigger against routing rules (embedded in SKILL.md)
  → [Stay-asleep] No match → Claude handles directly. Zero file reads, zero CLI calls.
  → [Route matched] Read references/brain-X.md for invocation details
  → Invoke brain via CLI (codex / gemini / deepseek)
  → Integrate response, append to brain-out/YYYY-MM-DD-session.log
  → Return to user with "(Routed via four-brain → [Brain].)" footer
```

**`references/routing-table.md`** is human-facing documentation (the full decision matrix for people reading the repo), not something Claude reads at runtime. The compact routing rules live in `SKILL.md` itself.

---

## Routing Table

| Trigger | Brain | Command |
|---|---|---|
| "check/review/verify/look over/proof/sanity-check/second-opinion" on Claude's own output | Codex | `git diff \| codex exec --skip-git-repo-check "Review this..."` |
| Edit touches risk paths (see Hard Laws) | Codex | Adversarial review before saying "done" |
| Same operation failed 2x in a row | Codex | Rescue handoff |
| "scan the whole repo / find every place X / map the architecture" | Gemini | `node scripts/gemini-bridge.js` |
| Video / audio / PDF >50 pages / YouTube URL in message | Gemini | With preprocessing pipeline |
| "write tests / generate tests / unit test / add test coverage" | DeepSeek | `deepseek tests <file>` |
| "write a script / automate this / one-off script / quick automation" | DeepSeek | `deepseek script "<desc>"` |
| Algorithmic problem (O(n) analysis, DP, graphs, math-heavy) | DeepSeek | `deepseek chat --model deepseek-reasoner "<prompt>"` |
| "ask all three / consensus / get all opinions" | All three | Parallel, results diffed by Claude |
| Everything else | Claude | Direct — no routing |

**Priority when triggers overlap:** Codex risk-path rule wins. Example: writing tests for `auth/` → DeepSeek writes the tests, then Codex reviews them.

**DeepSeek model selection:**
- `deepseek-chat` — tests, scripts, straightforward tasks
- `deepseek-reasoner` — algorithmic problems, hard edge case generation, complex logic

---

## Hard Laws

### 1. No Self-Review Law
When the user asks Claude to check/verify/review anything Claude just produced, it MUST route to Codex. No inline review. Claude integrates findings and states `(Routed via four-brain → Codex review.)` at the end.

### 2. Failure-Detection Counter
A deterministic counter — not a vibe. After Claude attempts the same operation and fails:
- Same test failure on same code path (2×) → Codex rescue
- Same error on same shell command (2×) → Codex rescue
- Same edit re-tried with no progress (2×) → Codex rescue

Counter resets only when: (a) the test/build passes, (b) the user changes the goal, or (c) the user explicitly says "keep trying."

### 3. Risk-Path Detection
Active edits touching any of these paths trigger a forced Codex adversarial review BEFORE Claude says "done":
- `src/auth/**`, `src/billing/**`, `**/migrations/**`, `**/deploy/**`
- `**/.env*`, `**/secrets/**`, `**/policy/**`, `**/infra/**`, `**/payment/**`
- Any file containing Stripe / Plaid / JWT / Auth references

Announced visibly before running: `→ four-brain: risk path detected (auth/), routing to Codex review before completing.`

### 4. Announcement Protocol
Whenever the skill fires a route the user did NOT explicitly request, Claude announces it in one line BEFORE running:
```
→ four-brain routing to Codex — risk path: src/auth/
→ four-brain handing off to Codex rescue — same test failed 2× in a row
```
User can interrupt with one word. No announcement needed when the user explicitly asked for routing ("yo check this", "ask all three").

### 5. Stay-Asleep Rules
These never trigger routing — Claude handles directly:
- Normal conversation, status questions, file ops, git/bash/grep, Q&A
- "explain / what is / how does / walk me through"
- Brainstorm / outline / design on non-risky paths
- User's own content ("review my notes / look at my draft") — that's user work, not Claude's output

---

## Startup Self-Check

Runs once per session, before the first route fires.

**Check commands:**
```bash
codex --version 2>&1 | head -1
gemini --version 2>&1 | head -1
deepseek --version 2>&1 | head -1
```

**All present:**
```
four-brain ready: Codex ✓  Gemini ✓  DeepSeek ✓
```

**Partial install:**
```
four-brain ready: Codex ✓  Gemini ✓  DeepSeek ✗
→ DeepSeek routes disabled (tests, scripts, algorithms). Claude will handle these directly.
→ Install: npm install -g github:aivsomkar/deepseek-plugin-cc
```

**Degradation per missing brain:**

| Missing | Disabled routes | Fallback |
|---|---|---|
| Codex | Self-review, risk-path review, rescue | Claude handles — announces it cannot do independent review |
| Gemini | Whole-repo scans, video/audio/PDF, YouTube | Claude handles — warns about context limits |
| DeepSeek | Tests, scripts, algorithms | Claude handles directly, no per-task announcement |

Degradation is announced **once at session start**, not on every routed task.

---

## Output Filing (`brain-out/`)

**File structure:**
```
brain-out/
  2026-05-01-session.log    ← one file per day, appended across sessions
```

**Log entry format:**
```
─────────────────────────────────────────
[2026-05-01 14:32:07] CODEX → adversarial-review
Task: Review auth middleware changes
─────────────────────────────────────────
<raw brain output>
─────────────────────────────────────────
```

**Rules:**
- Only routed responses are logged — Claude-direct responses are never written
- Appended, never overwritten — full session history compounds
- Claude writes the entry after integrating the response, not before
- `brain-out/` is created automatically on first route if it doesn't exist
- Parallel consensus runs: each brain gets its own entry, then Claude appends a `DIFF-SUMMARY` entry

**`.gitignore` recommendation:** The skill README suggests adding `brain-out/` to `.gitignore`.

---

## Prerequisites (for users installing the skill)

| Tool | Install |
|---|---|
| Codex CLI | `npm install -g @openai/codex` → `/plugin install codex@openai-codex` |
| Gemini CLI | `npm install -g @google/gemini-cli` → `/plugin install cc-gemini-plugin@cc-gemini-plugin` |
| DeepSeek CLI | `npm install -g github:aivsomkar/deepseek-plugin-cc` → `/plugin install deepseek-plugin-cc@deepseek-plugin-cc` |

All three are optional — the skill degrades gracefully if any are missing.
