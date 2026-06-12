# golem AI collaboration transcript

This is the human-readable index for the complete golem build conversation and
its production execution prompt.

## Artifacts

| Artifact | Purpose |
|----------|---------|
| [Conversation viewer](./ai-transcript/golem-claude-conversation.html) | Self-contained, searchable HTML rendering of the conversation |
| [Claude Code JSONL](./ai-transcript/golem-claude-conversation.jsonl) | Machine-readable mirror of the HTML transcript |
| [Production prompt](./ai-transcript/prompt.xml) | Opus 4.8 execution contract for Robit and the enchanter-ai capability suite |
| [Artifact notes](./ai-transcript/README.md) | Counts, integrity details, and evidence boundary |
| [SHA-256 checksums](./ai-transcript/SHA256SUMS) | Integrity hashes for the three primary artifacts |

## Conversation flow

The exported conversation begins on June 11, 2026 at 15:22 IDT. The first
release handoff was reached on June 12 at 19:02, macOS wheel stabilization
continued through 19:28, and the formal PyPI publish resumed on June 13 at
01:01 and completed at 01:20.

The human initially requested a Fable 5 subagent prompt. The recorded model
metadata identifies the working model as Claude Opus 4.8, so the production
handoff was translated into Opus 4.8 XML and is published as `prompt.xml`.

The transcript records the repository changes, tests, GitHub Actions results,
CI/CD repairs, PyPI publication, and isolated installation proof. The production
prompt separately defines the Robit enforcement contract: Vis conduct, Wixie
research and prompt shaping, Hydra security gates, Lich review and isolated
runtime checks, Gorgon structure analysis, Naga fidelity, Pech cost controls,
Djinn drift detection, Crow trust scoring, Emu context health, Sylph git
workflow, Beholder observation, Schematic scaffold rules, and Mimir checkpoint
verification.

That enforcement map is an execution requirement. The observed evidence in the
conversation remains the recorded commands, repository state, CI conclusions,
PyPI responses, and clean-runner installation results.

## Verified alignment

- 1,305 conversation events in both HTML and JSONL
- 31 normalized human turns with compatible assistant continuations
- 472 tool calls paired with 472 tool results
- monotonic chronology, valid parent chain, and no duplicate event splice
- `prompt.xml` embedded in JSONL byte-for-byte with matching SHA-256
- final independent audit reported no remaining findings
