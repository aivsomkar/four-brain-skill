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
