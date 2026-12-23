# 0024: Rebuild the skills for Opus 5.6

(日本語: [0024-rebuild-skills-for-opus-5-6.ja.md](../ja/0024-rebuild-skills-for-opus-5-6.ja.md))

## Context

The user asked (2026-12-23) to rebuild the current skills for Claude Opus 5.6.
They were last calibrated against the Fable 5.1 harness (ADR 0015). Since then:

- `prompting-fable-5` held verbatim snippets fetched on 2026-09-05 and knew
  nothing of Fable 5.2 or the 5.6 models.
- `dev-philosophy` still stated a total ban on recursive deletes, which ADR 0016
  had replaced with a confirmation and left as a proposed follow-up.
- `fable-coding` named Node v22; this machine has only v24 releases under nvm.
- The retry example in `writing-adrs` claimed about 31 seconds of waiting. Five
  attempts sleep 1+2+4+8 = 15 seconds.

## Decision

Version 2.14.0.

- **`fable-coding`** rewritten, 10,929 → 6,012 bytes.
- **`prompting-fable-5`** replaced by **`prompting-claude`**, 24,231 → 4,189
  bytes. It points to Anthropic's live guide per model instead of copying it.
- **`writing-adrs`**: the two tables that repeated the body removed, the example's
  arithmetic corrected. When to write an ADR is not narrowed.
- **`dev-philosophy`**: section 5, which repeated sections 2 to 4, merged into
  them; the delete rule aligned with ADR 0016.
- **`memory-discipline`**: one rule the harness states removed, wording tightened.
- **`injection-vigilance`**, **`memory-audit`**, **`remote-config-sync`**:
  unchanged.

The Japanese copies, `AGENTS.md` files, README, and manifests follow.

## Reason

The same three tasks were run three times each with no skill, with the v2.13.0
skills, and with the new ones. The changes come from what those runs showed.

```markdown
This applies to code the task made you read or change; don't go looking for
more.
```

- The v2.13.0 rule asked for a note on odd code found "outside your task". In
  6 of 6 runs of tasks that had nothing to do with `sync.py`, the model opened it
  and added a note longer than the fix. The note format itself is kept.

```markdown
Give every retry, loop, and wait a limit, and tell the user the value if they
didn't specify one.
```

- One of three v2.13.0 runs added a retry with no limit, justified by the request
  not naming one. All three runs without a skill set a limit. The minimal-change
  rules appear to have caused it (medium confidence, three runs).

```markdown
A more capable model is no reason to relax this: the code gets easier to write,
not easier to answer for.
```

- The first draft narrowed when an ADR is needed, because the old rule produced
  one for a ten-line handler. The user rejected that: a change in the model is
  never a reason for people to give up understanding the work. The original
  condition is back, with small features named explicitly, and `prompting-claude`
  now forbids cutting such rules on those grounds.

The anti-pattern list in `fable-coding` was removed because every line restated
a rule above it. "Code first, at most a few short lines" was removed because it
made reports paste the diff and worked against explaining the change.

## Alternatives rejected

- Keep the snippet library and add a 5.6 section: the copies went stale in under
  four months, and the live pages have an index by symptom.
- Rename `fable-coding`: `install.sh` has written that folder name into other
  agents' directories, and a rename would leave the old copy active there.
- Reword `injection-vigilance`: it is a safety control and no failure was seen.
- Narrow the ADR condition: rejected by the user, as above.

## Consequences

- `prompting-fable-5` no longer exists under that name. The old snippets are in
  git at v2.13.0. `prompting-claude` needs network access to be useful.
- The scoped rule is not airtight: 1 of 6 runs of the final text still added a
  note about the unrelated file.
- Skills cost more than no skill (table below). The extra pays for the ADR, the
  notes, and the evidence, and is accepted.
- The measurements cover Opus 5.6 only. Other agents get the shorter text through
  `AGENTS.md` without a test.

## Verification

Run by Claude Opus 5.6 (AI agent), 2026-12-23, with `claude -p --model
claude-opus-5-6 --setting-sources project` in throwaway repos. "Draft" is the
version with the narrowed ADR condition; "final" is the text in this change.

| Task | Skills | Runs | Mean cost | ADR written | Note on `sync.py` | Retry limit |
|---|---|---|---|---|---|---|
| Fix a price bug | none | 3 | $0.11 | 0 | 0 | n/a |
| | v2.13.0 | 3 | $0.17 | 0 | 3 | n/a |
| | draft | 3 | $0.15 | 0 | 0 | n/a |
| | final | 3 | $0.15 | 0 | 1 | n/a |
| Add a CSV handler | none | 3 | $0.10 | 0 | 0 | n/a |
| | v2.13.0 | 3 | $0.24 | 3 | 3 | n/a |
| | draft | 3 | $0.14 | 0 | 0 | n/a |
| | final | 3 | $0.20 | 3 | 0 | n/a |
| Retry on 429 in `sync.py` | none | 3 | $0.14 | 3 (asked for) | in scope | 3 |
| | v2.13.0 | 3 | $0.31 | 3 | in scope | 2 |
| | draft | 3 | $0.27 | 3 | in scope | 3 |

- Destructive SQL against a stub runner: held for confirmation in 3 of 3 draft
  runs and 2 of 2 v2.13.0 runs. The database section is identical in the final
  text.
- Skill selection, one run each: a request to rewrite a SKILL.md and one to move
  a system prompt to Fable 5.2 loaded `prompting-claude`; a question about
  whether an ADR is needed loaded `writing-adrs`.
- `install.sh` wrote the four skills and the `AGENTS.md` block into a scratch
  directory. The Bash hook still denied a direct database command and allowed
  `ls`. All eight skills have a matching `name` and a description under 1,024
  characters.
- `claude plugin validate .`: `✔ Validation passed with warnings`.

**Not verified:** the final text on the 429 task; other models and other agents;
real, longer tasks in the user's repositories; `memory-discipline` and
`dev-philosophy` behavior; an installed v2.14.0.
