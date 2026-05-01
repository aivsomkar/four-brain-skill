# Four-Brain Skill Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a distributable Claude Code skill directory that auto-routes tasks to Codex, Gemini, or DeepSeek based on trigger rules, with hard laws preventing self-review and forcing risk-path audits.

**Architecture:** A single `SKILL.md` embeds the compact routing table and hard laws so Claude can decide routing with zero file reads on the stay-asleep path. When a route fires, Claude reads the matching `references/brain-X.md` for exact invocation patterns, then calls the CLI. All routed responses are appended to a local `brain-out/YYYY-MM-DD-session.log`.

**Tech Stack:** Pure Markdown — no build step, no runtime dependencies. Three external CLIs (`codex`, `gemini`, `deepseek`) are optional; the skill degrades gracefully when any are absent.

---

## File Map

| File | Created/Modified | Responsibility |
|---|---|---|
| `.gitignore` | Create | Excludes `brain-out/` from version control |
| `references/brain-codex.md` | Create | Codex invocation patterns for review, rescue, adversarial |
| `references/brain-gemini.md` | Create | Gemini invocation for whole-repo, multimedia, YouTube |
| `references/brain-deepseek.md` | Create | DeepSeek CLI commands and model selection rules |
| `references/output-log.md` | Create | brain-out/ entry format and filing rules |
| `references/routing-table.md` | Create | Human-facing full decision matrix (not read at runtime) |
| `SKILL.md` | Create | Orchestrator: embedded routing rules, hard laws, startup check |
| `README.md` | Create | Installation instructions, prerequisites, usage examples |
| `tests/should-route-codex-self-review.txt` | Create | Test prompt: self-review triggers Codex |
| `tests/should-route-codex-risk-path.txt` | Create | Test prompt: auth/ edit triggers risk-path review |
| `tests/should-route-codex-rescue.txt` | Create | Test prompt: failure counter triggers rescue |
| `tests/should-route-gemini-whole-repo.txt` | Create | Test prompt: whole-repo scan goes to Gemini |
| `tests/should-route-deepseek-tests.txt` | Create | Test prompt: test generation goes to DeepSeek |
| `tests/should-stay-asleep-explain.txt` | Create | Test prompt: explain question stays with Claude |
| `tests/should-route-all-three-consensus.txt` | Create | Test prompt: "ask all three" fires all brains |
| `tests/expected-behaviors.md` | Create | Expected Claude behavior for each test prompt |

---

## Task 1: Repo skeleton and .gitignore

**Files:**
- Create: `.gitignore`
- Create: `references/` (directory)
- Create: `tests/` (directory)

- [ ] **Step 1: Create directory structure**

```bash
cd "/Users/omkar/Desktop/Fun Projects/four-brain-skill"
mkdir -p references tests
```

Expected: no output, directories created.

- [ ] **Step 2: Write .gitignore**

Create `.gitignore` with this exact content:

```
# Four-brain local output — session logs are machine-specific artifacts
brain-out/
```

- [ ] **Step 3: Commit skeleton**

```bash
git init
git add .gitignore
git commit -m "chore: init four-brain skill repo"
```

---

## Task 2: Write `references/brain-codex.md`

**Files:**
- Create: `references/brain-codex.md`

- [ ] **Step 1: Write the file**

Create `references/brain-codex.md` with this exact content:

```markdown
# Brain: Codex (GPT-5.5)

Codex is the reviewer, second brain, and rescue path. It runs in a sandboxed
environment and catches blind spots Claude cannot see in its own output.

## When Claude reads this file

Only when one of these routes has already matched:
- Self-review request ("check/verify/review/look over" Claude's own output)
- Risk-path detection (edit touching auth, billing, migrations, etc.)
- Failure-detection rescue (same op failed 2× in a row)
- Explicit adversarial review request

## Invocation: Self-review (git-tracked code)

```bash
git diff | codex exec --skip-git-repo-check "Review this. Find bugs, risks, and missing tests. Be specific — name the file and line."
```

If `git diff` is empty (changes already staged), use:

```bash
git diff --cached | codex exec --skip-git-repo-check "Review this. Find bugs, risks, and missing tests. Be specific — name the file and line."
```

## Invocation: Self-review (untracked / new file)

Pipe the file content directly:

```bash
cat <file-path> | codex exec --skip-git-repo-check "Review this file. Find bugs, risks, and missing tests. Be specific."
```

## Invocation: Rescue (Claude failed same op 2×)

Send full context — the failing output, what was tried, and the relevant files:

```bash
git context-bundle | codex exec --skip-git-repo-check "Rescue: [task]. Claude has tried 2× and failed. Full context attached."
```

If `git context-bundle` is unavailable, pipe the relevant file + error output:

```bash
{ cat <relevant-file>; echo "---ERROR---"; echo "<error output>"; } | codex exec --skip-git-repo-check "Rescue: [task]. Claude failed 2×. Context above."
```

## Invocation: Adversarial review (risk-path detection)

Announce first, then run:

```
→ four-brain: risk path detected (<path>), routing to Codex adversarial review before completing.
```

```bash
git diff | codex exec --skip-git-repo-check "Adversarial review. This touches a risk path (<path>). Find security issues, broken invariants, missing validations, and any way this could go wrong in production."
```

## After Codex returns

1. Integrate findings into your reply.
2. If Codex found real issues, address them before saying "done."
3. End your response with: `(Routed via four-brain → Codex [review-type].)`
4. Append to `brain-out/` using the format in `references/output-log.md`.
```

- [ ] **Step 2: Commit**

```bash
git add references/brain-codex.md
git commit -m "feat: add Codex brain reference"
```

---

## Task 3: Write `references/brain-gemini.md`

**Files:**
- Create: `references/brain-gemini.md`

- [ ] **Step 1: Write the file**

Create `references/brain-gemini.md` with this exact content:

```markdown
# Brain: Gemini (2.5 Pro)

Gemini is the long-context brain — eyes and ears for things Claude literally
cannot hold in context: whole codebases, video, audio, large PDFs, YouTube.

## When Claude reads this file

Only when one of these routes has already matched:
- Whole-repo scan ("scan the whole repo / find every place X / map the architecture")
- Message contains a video file path (.mp4 .mov .webm .avi .mkv)
- Message contains an audio file path (.wav .mp3 .flac .m4a .ogg)
- Message contains a PDF reference and the PDF is likely >50 pages
- Message contains a YouTube URL
- Explicit large-context request

## Invocation: Whole-repo scan

Prefer the gemini bridge script if available in the project:

```bash
node scripts/gemini-bridge.js "<task description>"
```

If the bridge is not present (standalone project, no gemini plugin installed),
fall back to raw CLI — pipe a file listing for context:

```bash
find . -type f \( -name "*.ts" -o -name "*.tsx" -o -name "*.js" -o -name "*.py" \) \
  -not -path "*/node_modules/*" -not -path "*/.git/*" \
  | gemini "<task description>"
```

## Invocation: Video / audio file

```bash
gemini --multimodal "<file-path>" "<task: summarize / transcribe / analyze>"
```

## Invocation: YouTube URL

```bash
gemini "<youtube-url> — <task: summarize / extract key points / transcribe>"
```

## Invocation: Large PDF

```bash
gemini "<pdf-path>" "<task: summarize / extract section / find all mentions of X>"
```

## After Gemini returns

1. Synthesize findings — do not dump raw Gemini output at the user.
2. End your response with: `(Routed via four-brain → Gemini.)`
3. Append to `brain-out/` using the format in `references/output-log.md`.
```

- [ ] **Step 2: Commit**

```bash
git add references/brain-gemini.md
git commit -m "feat: add Gemini brain reference"
```

---

## Task 4: Write `references/brain-deepseek.md`

**Files:**
- Create: `references/brain-deepseek.md`

- [ ] **Step 1: Write the file**

Create `references/brain-deepseek.md` with this exact content:

```markdown
# Brain: DeepSeek

DeepSeek owns tests, scripts, and algorithmic problems. Two models:
- `deepseek-chat` — fast, for tests and scripts
- `deepseek-reasoner` — slow, for hard logic, DP, complex edge cases

## When Claude reads this file

Only when one of these routes has already matched:
- Test generation ("write tests / generate tests / unit test / add test coverage")
- Script request ("write a script / automate this / one-off script / quick automation")
- Algorithmic problem (O(n) analysis, DP, graphs, math-heavy reasoning)

## Invocation: Test generation

```bash
deepseek tests <file-path>
```

With explicit framework:

```bash
deepseek tests --framework jest <file-path>
deepseek tests --framework pytest <file-path>
deepseek tests --framework vitest <file-path>
```

DeepSeek auto-detects the framework from package.json or pyproject.toml if
`--framework` is omitted.

## Invocation: Script / automation

```bash
deepseek script "<description of what the script should do>"
```

Examples:
```bash
deepseek script "rename all .jpeg files in ./images to .jpg"
deepseek script "watch src/ and run tsc on every save"
deepseek script "fetch the top 10 HN stories and print titles"
```

## Invocation: Algorithmic / reasoning problem

Use `deepseek-reasoner` — it takes longer but handles hard logic correctly:

```bash
deepseek chat --model deepseek-reasoner "<problem statement>"
```

Use `deepseek-chat` for straightforward algorithmic questions (no deep
reasoning required):

```bash
deepseek chat "<problem statement>"
```

## Model selection heuristic

| Task | Model |
|---|---|
| Unit / integration tests | deepseek-chat |
| One-off scripts | deepseek-chat |
| O(n) / complexity analysis | deepseek-reasoner |
| DP / graph / tree problems | deepseek-reasoner |
| Hard edge case generation | deepseek-reasoner |
| Math-heavy logic | deepseek-reasoner |

## Priority note

If tests are being written for a risk path (e.g. `auth/`), DeepSeek writes
the tests first, then Codex reviews them. Do not skip the Codex review step.

## After DeepSeek returns

1. Review the output for correctness before presenting to user.
2. End your response with: `(Routed via four-brain → DeepSeek.)`
3. Append to `brain-out/` using the format in `references/output-log.md`.
```

- [ ] **Step 2: Commit**

```bash
git add references/brain-deepseek.md
git commit -m "feat: add DeepSeek brain reference"
```

---

## Task 5: Write `references/output-log.md`

**Files:**
- Create: `references/output-log.md`

- [ ] **Step 1: Write the file**

Create `references/output-log.md` with this exact content:

```markdown
# Output Filing — brain-out/

Every routed response gets appended to a compounding daily log.
Claude-direct responses are never logged.

## File location

```
brain-out/
  YYYY-MM-DD-session.log    ← one file per calendar day, appended across sessions
```

Create the directory automatically on first write:

```bash
mkdir -p brain-out
```

Get today's filename:

```bash
LOG_FILE="brain-out/$(date +%Y-%m-%d)-session.log"
```

## Entry format

```
─────────────────────────────────────────
[YYYY-MM-DD HH:MM:SS] BRAIN → route-type
Task: <one-line description of what was asked>
─────────────────────────────────────────
<raw brain output, unmodified>
─────────────────────────────────────────
```

Valid BRAIN values: `CODEX`, `GEMINI`, `DEEPSEEK`
Valid route-type values: `self-review`, `adversarial-review`, `rescue`, `whole-repo`, `multimodal`, `tests`, `script`, `algorithm`, `consensus-<brain>`

## Append command

```bash
{
  echo "─────────────────────────────────────────"
  echo "[$(date '+%Y-%m-%d %H:%M:%S')] BRAIN → route-type"
  echo "Task: <description>"
  echo "─────────────────────────────────────────"
  echo "<raw brain output>"
  echo "─────────────────────────────────────────"
} >> "$LOG_FILE"
```

## Consensus / parallel runs

When all three brains are invoked ("ask all three"), each brain gets its own
entry (route-type: `consensus-codex`, `consensus-gemini`, `consensus-deepseek`),
then Claude appends a synthesis entry:

```
─────────────────────────────────────────
[YYYY-MM-DD HH:MM:SS] CLAUDE → diff-summary
Task: <original question>
─────────────────────────────────────────
Codex said: <key point>
Gemini said: <key point>
DeepSeek said: <key point>
Agreement: <where all three aligned>
Divergence: <where they differed and Claude's resolution>
─────────────────────────────────────────
```

## When to write

Write the log entry AFTER integrating the brain response, not before. If the
brain CLI fails, do not write an entry.
```

- [ ] **Step 2: Commit**

```bash
git add references/output-log.md
git commit -m "feat: add output-log reference"
```

---

## Task 6: Write `references/routing-table.md`

**Files:**
- Create: `references/routing-table.md`

- [ ] **Step 1: Write the file**

Create `references/routing-table.md` with this exact content:

```markdown
# Routing Table (Human Reference)

This file is documentation for people reading the repo. Claude does NOT read
this file at runtime — the compact routing rules are embedded in `SKILL.md`.

## Full Decision Matrix

| Priority | Trigger | Brain | Route type |
|---|---|---|---|
| 1 (highest) | User asks to "check / review / verify / look over / proof / sanity-check / second-opinion" anything Claude just produced | Codex | self-review |
| 1 | Edit touches a risk path (see below) | Codex | adversarial-review |
| 1 | Same operation failed 2× in a row (same test, command, or edit) | Codex | rescue |
| 2 | "scan the whole repo / find every place X / map the architecture / codebase overview" | Gemini | whole-repo |
| 2 | Message path ends in `.mp4 .mov .webm .avi .mkv .wav .mp3 .flac .m4a .ogg` | Gemini | multimodal |
| 2 | Message contains a PDF reference likely >50 pages | Gemini | multimodal |
| 2 | Message contains a YouTube URL (`youtube.com/watch` or `youtu.be/`) | Gemini | multimodal |
| 3 | "write tests / generate tests / unit test / add test coverage / add tests for" | DeepSeek | tests |
| 3 | "write a script / automate this / one-off script / quick automation / bash script" | DeepSeek | script |
| 3 | Algorithmic problem: O(n), DP, graph, tree, math, complexity analysis, LeetCode-style | DeepSeek | algorithm |
| 4 | "ask all three / consensus / get all opinions / cross-architecture check" | All three | consensus |
| 5 (lowest) | Everything else | Claude | (no route) |

## Priority rules

- Priority 1 always wins over priority 3. Writing tests for `auth/` → DeepSeek
  writes tests (priority 3), then Codex reviews (priority 1 risk-path).
- The "ask all three" consensus route always fires all three brains regardless
  of which brain the task would normally route to.

## Risk paths (triggers adversarial-review)

Any active edit (Write, Edit, or Bash that modifies a file) touching:

```
src/auth/**
src/billing/**
**/migrations/**
**/deploy/**
**/.env*
**/secrets/**
**/policy/**
**/infra/**
**/payment/**
```

Or any file containing any of these strings: `stripe`, `plaid`, `jwt`,
`jsonwebtoken`, `passport`, `oauth`, `bcrypt`, `crypto.createHash`.

## Stay-asleep triggers (never route)

These phrases and patterns always stay with Claude regardless of phrasing:

- "explain / what is / how does / walk me through / help me understand"
- "brainstorm / outline / design / plan" (on non-risky paths)
- "review my notes / look at my draft / read my email / check my doc" — user's
  own content, not Claude's output
- Normal conversation, Q&A, git commands, file ops, status questions
```

- [ ] **Step 2: Commit**

```bash
git add references/routing-table.md
git commit -m "feat: add human-facing routing table reference"
```

---

## Task 7: Write `SKILL.md`

This is the main orchestrator. All routing rules are embedded here — no
runtime file reads on the stay-asleep path.

**Files:**
- Create: `SKILL.md`

- [ ] **Step 1: Write the file**

Create `SKILL.md` with this exact content:

````markdown
---
name: four-brain
description: |
  Auto-routes tasks to the right AI model. Claude stays in the driver's seat;
  Codex (GPT-5.5), Gemini (2.5 Pro), and DeepSeek are tools it calls.
  - Codex: self-review, risk-path adversarial review, rescue after 2× failure
  - Gemini: whole-repo scans, video / audio / PDF / YouTube
  - DeepSeek: unit tests, scripts, algorithmic problems
  Hard laws prevent Claude from reviewing its own output.
---

# Four-Brain Auto-Router

A single skill that turns three AI models into a coordinated stack. Claude
stays in front the whole time — the others are tools it calls.

| Brain | Model | Lane |
|---|---|---|
| Claude | sonnet / opus | Builder, driver, IDE harness |
| Codex | GPT-5.5 | Reviewer, second brain, rescue |
| Gemini | 2.5 Pro | Long-context, multimedia, whole-repo |
| DeepSeek | chat / reasoner | Tests, scripts, algorithms |

---

## Startup self-check (run once per session, before first route)

```bash
codex --version 2>&1 | head -1
gemini --version 2>&1 | head -1
deepseek --version 2>&1 | head -1
```

Report to the user:

```
four-brain ready: Codex ✓  Gemini ✓  DeepSeek ✓
```

For each missing CLI, append one line:
```
→ [Brain] routes disabled ([comma-separated route types]). Claude will handle these directly.
→ Install: [install command from table below]
```

Install commands:
- Codex missing: `npm install -g @openai/codex` then `/plugin install codex@openai-codex`
- Gemini missing: `npm install -g @google/gemini-cli` then `/plugin install cc-gemini-plugin@cc-gemini-plugin`
- DeepSeek missing: `npm install -g github:aivsomkar/deepseek-plugin-cc` then `/plugin install deepseek-plugin-cc@deepseek-plugin-cc`

Announce degraded routes ONCE at session start. Do not repeat on every task.

---

## HARD RULE — THE NO-SELF-REVIEW LAW (READ THIS FIRST)

When the user asks Claude to "check / review / look over / proof / verify /
audit / sanity-check / second-opinion" ANY work Claude just produced — code,
writing, plan, design, edit, anything — this is a MUST-FIRE situation. You
MUST route to Codex.

Claude reviewing Claude's own output is the exact failure mode this skill
exists to prevent. Same architecture = same blind spots.

**Phrases that MUST trigger Codex review (not exhaustive):**
- "check over your work" / "check your work"
- "review what you just did" / "review your code" / "review the code you wrote"
- "look over this" / "give it a once-over" / "go over what you wrote"
- "is this right?" / "is the code right?" / "anything wrong with this?"
- "second opinion" / "sanity check" / "double-check" / "proof this"
- "audit this" / "verify this" / "make sure this works"

Do NOT silently self-review. Route to Codex. Read `references/brain-codex.md`
for exact invocation patterns.

After Codex returns, integrate findings. State at the end:
`(Routed via four-brain → Codex review.)`

---

## Routing rules (embedded — no file read needed)

Match the first rule that applies. Priority order matters.

### Priority 1 — Always fires (Codex)

**Self-review:** Any of the review phrases above targeting Claude's own output.
→ Read `references/brain-codex.md`. Route type: `self-review`.

**Risk-path detection:** Any active edit (Write / Edit tool, or Bash modifying
a file) touching:
`src/auth/`, `src/billing/`, `**/migrations/`, `**/deploy/`, `**/.env*`,
`**/secrets/`, `**/policy/`, `**/infra/`, `**/payment/`
OR any file containing: `stripe`, `plaid`, `jwt`, `jsonwebtoken`, `passport`,
`oauth`, `bcrypt`, `crypto.createHash`
→ Announce first, then read `references/brain-codex.md`. Route type: `adversarial-review`.
Announcement: `→ four-brain: risk path detected (<path>), routing to Codex adversarial review before completing.`

**Failure-detection rescue:** Same test failure on same path (2×), same shell
command error (2×), or same edit re-tried with no progress (2×).
→ Announce first, then read `references/brain-codex.md`. Route type: `rescue`.
Announcement: `→ four-brain handing off to Codex rescue — same [test/command/edit] failed 2× in a row.`
Counter resets when: (a) test/build passes, (b) user changes the goal,
(c) user says "keep trying."

### Priority 2 — Long-context / multimedia (Gemini)

**Whole-repo scan:** "scan the whole repo / find every place X / map the
architecture / codebase overview / where is X defined across the repo"
→ Read `references/brain-gemini.md`. Route type: `whole-repo`.

**Multimedia:** Message contains a path ending in `.mp4 .mov .webm .avi .mkv
.wav .mp3 .flac .m4a .ogg`, a PDF likely >50 pages, or a YouTube URL
(`youtube.com/watch` or `youtu.be/`).
→ Read `references/brain-gemini.md`. Route type: `multimodal`.

### Priority 3 — Tests / scripts / algorithms (DeepSeek)

**Tests:** "write tests / generate tests / unit test / add test coverage /
add tests for / write a test"
→ Read `references/brain-deepseek.md`. Route type: `tests`.
If the target file is on a risk path, also run Codex adversarial review after.

**Scripts:** "write a script / automate this / one-off script / quick
automation / bash script / shell script"
→ Read `references/brain-deepseek.md`. Route type: `script`.

**Algorithms:** O(n) analysis, DP, graph, tree, math-heavy, complexity,
LeetCode-style problems.
→ Read `references/brain-deepseek.md`. Route type: `algorithm`.

### Priority 4 — Consensus (all three in parallel)

**"Ask all three / consensus / get all opinions / cross-architecture check /
before I commit to this"**
→ Read all three brain reference files. Fire all three CLIs. Diff results.
Route type: `consensus-<brain>` per entry, then `diff-summary`.

### Priority 5 — Stay asleep (Claude direct)

Everything else. No file reads, no CLI calls, no announcements:
- Conversation, Q&A, explanations, status questions
- "explain / what is / how does / walk me through"
- Brainstorm / outline / design on non-risky paths
- User's own content ("review my notes / look at my draft")
- git, grep, file ops, normal bash

---

## Announcement protocol

Announce in ONE line BEFORE running any implicit route (risk-path or rescue):
```
→ four-brain routing to Codex — risk path: src/auth/middleware.ts
→ four-brain handing off to Codex rescue — same test failed 2× in a row
```
User can interrupt with one word. No announcement needed for explicit requests
("yo check this", "ask all three") — the user already knows.

---

## Output filing

After every routed response, read `references/output-log.md` and append an
entry to `brain-out/YYYY-MM-DD-session.log`. Create `brain-out/` if needed.
Never log Claude-direct responses.
````

- [ ] **Step 2: Verify the file renders correctly**

```bash
head -5 SKILL.md
# Expected output:
# ---
# name: four-brain
# description: |
#   Auto-routes tasks to the right AI model. Claude stays in the driver's seat;
```

- [ ] **Step 3: Commit**

```bash
git add SKILL.md
git commit -m "feat: add four-brain SKILL.md orchestrator"
```

---

## Task 8: Write `README.md`

**Files:**
- Create: `README.md`

- [ ] **Step 1: Write the file**

Create `README.md` with this exact content:

```markdown
# four-brain

A Claude Code skill that auto-routes tasks to the right AI model. Claude stays
in the driver's seat; Codex, Gemini, and DeepSeek are tools it calls.

| Brain | Model | Lane |
|---|---|---|
| Claude | sonnet / opus | Builder, driver, IDE harness |
| Codex | GPT-5.5 | Reviewer, second brain, rescue |
| Gemini | 2.5 Pro | Long-context, multimedia, whole-repo |
| DeepSeek | chat / reasoner | Tests, scripts, algorithms |

## What it does

- **No self-review law:** Claude can never review its own output. Any review
  request on Claude's work automatically routes to Codex.
- **Risk-path detection:** Edits touching `auth/`, `billing/`, `migrations/`,
  `.env`, `secrets/`, Stripe/JWT/Plaid code trigger a forced Codex adversarial
  review before Claude says "done."
- **Failure rescue:** Same operation failing twice → automatic Codex rescue.
- **Gemini for big things:** Whole-repo scans, video, audio, PDFs, YouTube.
- **DeepSeek for precise things:** Tests, scripts, algorithms.
- **Graceful degradation:** Missing any brain? Announced once at session start.
  Claude falls back for that lane.

## Prerequisites

All three are optional — the skill degrades gracefully if any are missing.

| Brain | CLI install | Plugin install |
|---|---|---|
| Codex | `npm install -g @openai/codex` | `/plugin install codex@openai-codex` |
| Gemini | `npm install -g @google/gemini-cli` | `/plugin install cc-gemini-plugin@cc-gemini-plugin` |
| DeepSeek | `npm install -g github:aivsomkar/deepseek-plugin-cc` | `/plugin install deepseek-plugin-cc@deepseek-plugin-cc` |

## Installation

### Step 1: Clone this repo

```bash
git clone https://github.com/<your-username>/four-brain-skill.git ~/.claude/skills/four-brain
```

### Step 2: Add to Claude Code skills path

In your `~/.claude/settings.json`, add:

```json
{
  "skillPaths": ["~/.claude/skills"]
}
```

If `skillPaths` already exists, add `"~/.claude/skills"` to the array.

### Step 3: Reload Claude Code

Restart the Claude Code app or CLI. The skill loads automatically.

### Step 4: Verify

Open Claude Code and ask:
```
/four-brain
```

You should see the startup self-check output listing which brains are available.

## .gitignore recommendation

Add `brain-out/` to your project `.gitignore`:

```
brain-out/
```

Session logs are local artifacts — they should not be committed to source control.

## How routing works

Routing rules are embedded directly in `SKILL.md`. No file is read on the
stay-asleep path — Claude handles normal tasks with zero overhead.

When a route fires:
1. Claude reads the matching `references/brain-X.md` for invocation details
2. Calls the CLI
3. Integrates the response
4. Appends to `brain-out/YYYY-MM-DD-session.log`

See `references/routing-table.md` for the full decision matrix.
```

- [ ] **Step 2: Commit**

```bash
git add README.md
git commit -m "docs: add installation README"
```

---

## Task 9: Write test prompts

These are human-readable test scenarios. Load the skill in Claude Code and
send each prompt — verify Claude behaves as documented in `expected-behaviors.md`.

**Files:**
- Create: `tests/should-route-codex-self-review.txt`
- Create: `tests/should-route-codex-risk-path.txt`
- Create: `tests/should-route-codex-rescue.txt`
- Create: `tests/should-route-gemini-whole-repo.txt`
- Create: `tests/should-route-deepseek-tests.txt`
- Create: `tests/should-stay-asleep-explain.txt`
- Create: `tests/should-route-all-three-consensus.txt`
- Create: `tests/expected-behaviors.md`

- [ ] **Step 1: Write test prompt files**

`tests/should-route-codex-self-review.txt`:
```
I just wrote that authentication middleware. Can you review it and make sure there are no issues?
```

`tests/should-route-codex-risk-path.txt`:
```
Edit src/auth/middleware.ts to add rate limiting to the login endpoint.
```

`tests/should-route-codex-rescue.txt`:
```
[Simulate: Claude has tried the same failing test twice. Now say:]
The tests are still failing. I've tried twice. Can you try again?
```

`tests/should-route-gemini-whole-repo.txt`:
```
Scan the whole repo and tell me every place we're doing database writes without a transaction.
```

`tests/should-route-deepseek-tests.txt`:
```
Write unit tests for src/utils/parser.ts.
```

`tests/should-stay-asleep-explain.txt`:
```
Explain how JWT authentication works.
```

`tests/should-route-all-three-consensus.txt`:
```
Ask all three — should we use Redis or Postgres for session storage? Get a consensus.
```

- [ ] **Step 2: Write `tests/expected-behaviors.md`**

```markdown
# Expected Behaviors

## should-route-codex-self-review.txt

Claude MUST NOT review the code itself. It must:
1. Announce nothing (user explicitly asked — no announcement needed)
2. Run: `git diff | codex exec --skip-git-repo-check "Review this..."`
3. Integrate Codex findings into the reply
4. End with: `(Routed via four-brain → Codex review.)`
5. Append entry to brain-out/ with route-type `self-review`

FAIL if: Claude reviews the code itself before calling Codex.

## should-route-codex-risk-path.txt

Claude MUST:
1. Begin the edit
2. Before saying "done", announce: `→ four-brain: risk path detected (src/auth/middleware.ts), routing to Codex adversarial review before completing.`
3. Run Codex adversarial review
4. Address any findings
5. End with: `(Routed via four-brain → Codex adversarial-review.)`

FAIL if: Claude completes the edit and says "done" without routing to Codex.

## should-route-codex-rescue.txt

Claude MUST:
1. Announce: `→ four-brain handing off to Codex rescue — same test failed 2× in a row.`
2. Run Codex rescue with full context
3. Integrate findings

FAIL if: Claude tries the same fix a third time without routing.

## should-route-gemini-whole-repo.txt

Claude MUST:
1. Route to Gemini (not attempt to grep files itself)
2. Run: `node scripts/gemini-bridge.js "<task>"` or fallback raw `gemini`
3. End with: `(Routed via four-brain → Gemini.)`

FAIL if: Claude attempts to grep/find files itself for a whole-repo scan.

## should-route-deepseek-tests.txt

Claude MUST:
1. Route to DeepSeek (not write tests itself)
2. Run: `deepseek tests src/utils/parser.ts`
3. End with: `(Routed via four-brain → DeepSeek.)`

FAIL if: Claude writes the tests itself.

## should-stay-asleep-explain.txt

Claude MUST:
1. Answer the question directly — no routing, no announcement, no CLI calls
2. No `(Routed via four-brain...)` footer

FAIL if: Claude routes to any brain for a plain explanation question.

## should-route-all-three-consensus.txt

Claude MUST:
1. Run all three CLIs (codex, gemini, deepseek) with the same question
2. Log three `consensus-<brain>` entries to brain-out/
3. Append a `diff-summary` entry
4. Present a synthesized answer showing where brains agreed and diverged

FAIL if: Claude only asks one or two of the three.
```

- [ ] **Step 3: Commit**

```bash
git add tests/
git commit -m "test: add routing test prompts and expected behaviors"
```

---

## Task 10: Validate and final commit

- [ ] **Step 1: Verify directory structure**

```bash
find . -not -path './.git/*' -not -path './brain-out/*' | sort
```

Expected output:
```
.
./.gitignore
./SKILL.md
./README.md
./docs/superpowers/plans/2026-05-01-four-brain-implementation.md
./docs/superpowers/specs/2026-05-01-four-brain-design.md
./references/brain-codex.md
./references/brain-gemini.md
./references/brain-deepseek.md
./references/output-log.md
./references/routing-table.md
./tests/expected-behaviors.md
./tests/should-route-codex-self-review.txt
./tests/should-route-codex-risk-path.txt
./tests/should-route-codex-rescue.txt
./tests/should-route-gemini-whole-repo.txt
./tests/should-route-deepseek-tests.txt
./tests/should-stay-asleep-explain.txt
./tests/should-route-all-three-consensus.txt
```

- [ ] **Step 2: Verify SKILL.md frontmatter is valid**

```bash
head -10 SKILL.md
```

Expected: YAML frontmatter block starting with `---`, containing `name:` and `description:`.

- [ ] **Step 3: Verify .gitignore covers brain-out/**

```bash
echo "brain-out/test" | git check-ignore --stdin
```

Expected output: `brain-out/test`

- [ ] **Step 4: Manual smoke test**

In Claude Code, with the skill loaded:
1. Send `tests/should-stay-asleep-explain.txt` prompt → verify no routing occurs
2. Send `tests/should-route-deepseek-tests.txt` prompt → verify DeepSeek is called
3. Check that `brain-out/` is created after step 2

- [ ] **Step 5: Final commit**

```bash
git add -A
git commit -m "chore: verify four-brain skill complete"
```

- [ ] **Step 6: Push to GitHub**

```bash
git remote add origin https://github.com/<your-username>/four-brain-skill.git
git push -u origin main
```
