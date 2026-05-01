# four-brain

A [Claude Code](https://claude.ai/code) skill that turns Claude into an auto-routing orchestrator. Instead of one model doing everything, four AI models each own their strongest lane — and Claude coordinates them invisibly.

```
User message → Claude decides route → Codex / Gemini / DeepSeek does its job → Claude integrates → User sees result
```

---

## The Stack

| Brain | Model | What it owns |
|---|---|---|
| **Claude** | Sonnet / Opus | Driver, builder, IDE harness — always in front |
| **Codex** | GPT-5.5 | Code review, adversarial audit, rescue when Claude is stuck |
| **Gemini** | 2.5 Pro | Whole-repo scans, video, audio, large PDFs, YouTube |
| **DeepSeek** | chat / reasoner | Unit tests, one-off scripts, algorithmic problems |

---

## Key Rules

### No Self-Review Law
Claude **cannot** review its own output. Any time you ask Claude to "check," "verify," "look over," or "sanity-check" something it just wrote, the request is automatically routed to Codex. Same architecture = same blind spots — Codex catches what Claude misses.

### Risk-Path Detection
Any edit touching sensitive paths (`auth/`, `billing/`, `migrations/`, `.env`, `secrets/`, `infra/`, or files with Stripe / JWT / Plaid / bcrypt references) triggers a forced Codex adversarial review **before** Claude says "done." You see the announcement first and can cancel.

### Failure Rescue
If Claude fails the same operation twice in a row (same failing test, same shell error, same stalled edit), it automatically hands off to Codex rescue instead of spinning in a loop.

### Graceful Degradation
All three external brains are optional. If a CLI tool isn't installed, four-brain announces which routes are disabled at session start (once, not on every task) and Claude handles those tasks directly.

---

## Prerequisites

### 1. Claude Code

Install from [claude.ai/code](https://claude.ai/code) or via npm:

```bash
npm install -g @anthropic-ai/claude-code
```

### 2. Node.js 18+

```bash
node --version   # must be v18.18.0 or higher
```

### 3. External brain CLIs (all optional)

Each brain requires a CLI tool and its Claude Code plugin. Install only the brains you want — the skill degrades gracefully for anything missing.

---

**Codex (GPT-5.5) — review, rescue, adversarial audit**

```bash
npm install -g @openai/codex
```

Then in Claude Code:
```
/plugin marketplace add openai-codex
/plugin install codex@openai-codex
/reload-plugins
```

Requires: `export OPENAI_API_KEY=sk-...`

---

**Gemini (2.5 Pro) — long-context, multimedia, whole-repo**

```bash
npm install -g @google/gemini-cli
```

Then in Claude Code:
```
/plugin marketplace add cc-gemini-plugin
/plugin install cc-gemini-plugin@cc-gemini-plugin
/reload-plugins
```

Requires: `export GEMINI_API_KEY=...`

---

**DeepSeek — tests, scripts, algorithms**

```bash
npm install -g github:aivsomkar/deepseek-plugin-cc
```

Then in Claude Code:
```
/plugin marketplace add aivsomkar/deepseek-plugin-cc
/plugin install deepseek-plugin-cc@deepseek-plugin-cc
/reload-plugins
```

Requires one of:
```bash
export DEEPSEEK_API_KEY=sk-...          # DeepSeek direct (recommended)
# OR
export OPENROUTER_API_KEY=sk-or-...
export DEEPSEEK_PROVIDER=openrouter     # via OpenRouter
```

---

## Installation

### Step 1: Clone into your Claude skills directory

```bash
git clone https://github.com/aivsomkar/four-brain-skill.git ~/.claude/skills/four-brain
```

### Step 2: Register the skills path

Open `~/.claude/settings.json` and add:

```json
{
  "skillPaths": ["~/.claude/skills"]
}
```

If `skillPaths` already exists, append `"~/.claude/skills"` to the array.

### Step 3: Reload Claude Code

Restart the Claude Code app or CLI. The skill is picked up automatically.

### Step 4: Verify

Start a session and invoke the skill:

```
/four-brain
```

You should see a readiness report:

```
four-brain ready: Codex ✓  Gemini ✓  DeepSeek ✓
```

Or, if a brain is missing:

```
four-brain ready: Codex ✓  Gemini ✓  DeepSeek ✗
→ DeepSeek routes disabled (tests, scripts, algorithms). Claude will handle these directly.
→ Install: npm install -g github:aivsomkar/deepseek-plugin-cc
```

---

## How Routing Works

Routing rules are embedded directly in `SKILL.md` — Claude evaluates them with zero overhead on the stay-asleep path. When a route matches, Claude reads the relevant `references/brain-X.md` for exact invocation details, then calls the CLI.

### Routing table

| Trigger | Brain |
|---|---|
| "check / review / verify / look over / sanity-check" Claude's own output | **Codex** |
| Edit touches `auth/`, `billing/`, `migrations/`, `.env`, `secrets/`, `infra/`, `payment/`, or Stripe/JWT/Plaid/bcrypt | **Codex** (forced before "done") |
| Same test / command / edit failed twice in a row | **Codex** rescue |
| "scan the whole repo / find every place X / map the architecture" | **Gemini** |
| Message contains a video, audio file, large PDF, or YouTube URL | **Gemini** |
| "write tests / generate tests / unit test / add test coverage" | **DeepSeek** |
| "write a script / automate this / one-off script" | **DeepSeek** |
| Algorithmic problem (O(n) analysis, DP, graphs, math-heavy) | **DeepSeek** |
| "ask all three / consensus / get all opinions" | **All three** in parallel |
| Everything else | **Claude** (no routing, no overhead) |

### What always stays with Claude

- Explaining concepts, Q&A, documentation
- Brainstorming, outlining, designing on non-risky paths
- Normal file ops, git, grep, bash
- Reviewing **your own** content (notes, drafts you wrote — not Claude's output)

### Output log

Every routed response is appended to `brain-out/YYYY-MM-DD-session.log`:

```
─────────────────────────────────────────
[2026-05-01 14:32:07] CODEX → adversarial-review
Task: Review auth middleware changes
─────────────────────────────────────────
<raw brain output>
─────────────────────────────────────────
```

Add `brain-out/` to your project `.gitignore` — logs are local artifacts:

```
brain-out/
```

---

## Repo Structure

```
four-brain/
  SKILL.md                    ← main orchestrator (loaded by Claude Code)
  references/
    brain-codex.md            ← Codex invocation patterns
    brain-gemini.md           ← Gemini invocation patterns
    brain-deepseek.md         ← DeepSeek CLI commands and model selection
    output-log.md             ← brain-out/ entry format
    routing-table.md          ← full human-readable decision matrix
  tests/
    *.txt                     ← test prompts for manual validation
    expected-behaviors.md     ← expected Claude behavior for each test
```

---

## Updating

```bash
cd ~/.claude/skills/four-brain
git pull
```

Restart Claude Code to pick up changes.

---

## License

MIT
