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
