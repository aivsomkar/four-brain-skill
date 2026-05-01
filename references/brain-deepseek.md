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
