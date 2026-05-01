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
