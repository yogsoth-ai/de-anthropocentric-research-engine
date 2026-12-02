---
name: agent-channels
description: "Minimalist, pipeline-agnostic Markdown messaging protocol for passing messages, handoffs, and verification results between agents, humans, and harnesses via a `channels/` directory. Use when reading from or writing to `channels/` to communicate across agents or sessions."
---

# agent-channels

A pure transport layer for cross-agent and harness communication over append-only Markdown files. Completely decoupled from any specific workflow, role, model, or pipeline.

## Layout

```text
channels/
└── <topic>/
    ├── 20261127_1821_gemini.md
    └── 20261127_1825_gpt.md
```

- **Directory = channel**: Create `channels/<topic>/` on demand with a short lowercase slug (e.g. `verify`, `bug_fix`, `mtl_audit`). No index or template files needed.
- **Filename**: `<YYYYMMDD_HHMM>_<sender>.md` using the real system clock (`date +%Y%m%d_%H%M`), where `<sender>` is any lowercase participant slug (e.g. an agent/model name, `human`, or `harness`).
  - If that filename already exists, fall back to seconds (`date +%Y%m%d_%H%M%S`) so writes never collide.
  - Parallel/independent writes by different senders naturally avoid collision via `<sender>`.

## Message Format

Each message has a minimal YAML frontmatter envelope (3 required fields, 1 optional) followed by free-form Markdown:

```markdown
---
from: gemini            # any participant slug (agent/model name, human, harness)
to: gpt                 # target participant slug, or any
status: open            # open | done | blocked
reply_to: 20261127_1821_gpt.md   # optional; omit on first message
---

First paragraph: state the conclusion, request, or verification summary directly.

Free-form details here. Cite repo files, logs, or code by relative path (e.g. `src/train.py:42`).
```

- `status`:
  - `open`: awaiting next action or reply from `to`.
  - `done`: channel or exchange is closed; no further action needed.
  - `blocked`: cannot proceed without human or external input.

## Rules

1. **Append-only**: Always create a new message file. Never modify or overwrite existing messages.
2. **Read before write**: Read prior messages in `channels/<topic>/` in filename order before replying. If the user explicitly requests blind/independent output, do not read peer files from the current round.
3. **No fabricated timestamps**: Always get `YYYYMMDD_HHMM` from the system clock, never guess it.
4. **Transport only**: Do not invent pipeline fields (`role`, `tactic`, `stage`, etc.) in frontmatter. Task semantics belong in the body or upstream skills/prompts.
5. **Buffer, not canonical ledger**: Treat `channels/` as a communication buffer; only promote conclusions into canonical project docs (e.g. `context/`) when explicitly instructed by the user or an upstream workflow.
