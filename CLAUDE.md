# CLAUDE.md

Instructions for AI assistants working in this repository.

## BJR script folder

Personal helper scripts live in `/Users/bjroche/bin` (on PATH). Check there before writing a one-off script for a job that may already be covered.

- `gh-clean-runs` — deletes completed GitHub Actions runs by conclusion across all repos BJR owns. `gh-clean-runs -n all` previews counts per repo; args `success`, `failed`, `cancelled`, `all`. Running and queued actions are never touched. Use this for Actions history cleanup; never hand-roll `gh run delete` loops.

## Push / release tooling

Push with `codepush "<msg>"` (never plain `git push`). Changes to a shared git-tag package (m72_common_utils, m72_settings_ui, ...) are released from that package's own repo with `packagepush`, which bumps this repo's `ref:` pin automatically. Full detail in the global `~/.claude/CLAUDE.md` "Push / release tooling" section.
