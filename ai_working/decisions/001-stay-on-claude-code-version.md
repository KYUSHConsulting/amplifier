# [DECISION-001] Stay on the Claude Code version of Amplifier

**Date**: 2026-12-27
**Status**: Active

## Context

`microsoft/amplifier` replaced its `main` branch with a rewrite: a desktop app plus a modular ecosystem spread across many repositories. The new `main` shares no history with this fork, so it cannot be merged. Upstream kept the Claude Code version on the `amplifier-claude` branch, which was 25 commits ahead of this fork's base (`e5372e0`). Its last commit is `7fb5525` (2025-12-08).

## Decision

Stay on the Claude Code version and merge `upstream/amplifier-claude` at `7fb5525`, with these deviations:

- `CLAUDE.md` does not import the four design documents (`ai_context/DESIGN-*.md`, `ai_context/design/DESIGN-*.md`). The files are kept and can be read when needed.
- `AGENTS.md` omits upstream's rule that adds Microsoft Amplifier as co-author on every commit.
- `scenarios/transcribe/test_cache.py` uses upstream's version, because upstream changed `TranscriptStorage.data_dir` to a read-only property and this fork's earlier test fix assigned to it.

## Rationale

- Keeps the scenario tools and knowledge modules, which are not in the new `main`.
- The merge is small and leaves the core `amplifier/` code unchanged.
- The design documents total about 69 KB and would roughly double the instructions loaded into every session.

## Alternatives Considered

- Move to the new `main`: rejected because it means starting over and porting or replacing the existing tools. It can be tried separately without affecting this repository.
- Stay on the fork without merging: rejected because it gives up upstream's fixes, document-driven development commands and design agents for little saving.

## Consequences

- Positive: this fork has everything upstream published for the Claude Code version up to `7fb5525`.
- Negative: `amplifier-claude` appears finished, so later fixes will probably have to be made here.
- Risks: future merges from upstream may bring back the omitted import lines or commit rule.

## Review Triggers

- [ ] AI providers other than Claude are needed
- [ ] Upstream resumes work on `amplifier-claude`
- [ ] Claude Code changes break this version

## References

- [amplifier-claude branch](https://github.com/microsoft/amplifier/tree/amplifier-claude) - the merged branch
- [New main branch](https://github.com/microsoft/amplifier) - the rewrite
