# AI transcript artifacts

This directory contains the complete publication bundle for the golem AI
collaboration record.

## Files

- `golem-claude-conversation.html`: self-contained transcript viewer with the
  visual asset embedded directly in the file.
- `golem-claude-conversation.jsonl`: Claude Code-compatible machine-readable
  transcript. It contains 1,305 conversation records, one production-prompt
  artifact record, and one `last-prompt` record.
- `prompt.xml`: production execution prompt targeting `claude-opus-4.8`.
- `SHA256SUMS`: integrity hashes for the three files above.

## Integrity

The HTML and JSONL conversation projections were compared event by event:
roles, ordering, timestamps, text, tool names, raw tool inputs, results,
source indexes, and metadata match. All 472 tool calls have one matching result.

The JSONL production-prompt artifact contains the exact `prompt.xml` bytes,
length, target model, request linkage, and SHA-256 digest.

## Evidence boundary

`prompt.xml` defines the production Robit orchestration and plugin-enforcement
requirements. The transcript provides observed evidence for repository work,
tests, GitHub Actions, PyPI publication, and isolated installation. It does not
substitute governance requirements for recorded tool evidence.
