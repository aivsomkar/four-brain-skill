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
