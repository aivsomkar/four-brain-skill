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
