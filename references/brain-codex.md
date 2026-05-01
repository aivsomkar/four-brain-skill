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
