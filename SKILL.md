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
