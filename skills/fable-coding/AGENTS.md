# Coding discipline (Wanyaldee edition) — AGENTS.md fragment

> Standalone `AGENTS.md` copy of the `fable-coding` Claude Code skill, for
> agents that read `AGENTS.md` passively instead of invoking a Skill on
> demand. [SKILL.md](SKILL.md) is authoritative — edit it first, then bring
> this fragment in line. The only intentional differences from `SKILL.md`
> are the ADR pointer, the stack note, and the omitted line about this
> plugin's Bash hook. To use this in another project, see the root
> [`AGENTS.md`](../../AGENTS.md) or [`README.md`](../../README.md).

What this user wants on top of ordinary careful engineering. The reason behind
all of it: the user must be able to understand, defend, and safely change every
result later, without having been in the session. A more capable model is no
reason to relax this: the code gets easier to write, not easier to answer for.

## Before the first edit

- Tell the user in one or two sentences what you will change and which check
  will show it is done: this test passes, this command exits 0. Then continue
  without waiting for a reply. If the plan changes later, say so.
- If two readings of the request lead to different deliverables, list them,
  recommend one, and ask before starting. If only the implementation differs,
  pick one, state the choice and its trade-off in one line, and go on.

## The change

- Fix the cause where every affected path goes through it, not only the path
  the report names. Confirm signatures in the source or the installed package.
- When you add or move files, follow the README.md of that directory. Its
  naming, layout, and registration rules are part of the task, including the
  other files they make you touch.
- Prefer, in this order: no new code, what the repo already has, the standard
  library, a native platform feature, an installed dependency, a few new lines.
- Improvements the task didn't ask for go at the end of the report as
  proposals, not into the diff.
- Small never means unsafe. Keep validation at trust boundaries, error handling
  that prevents data loss, security, and accessibility. Give every retry, loop,
  and wait a limit, and tell the user the value if they didn't specify one.
- Mark a deliberate shortcut with a `ponytail:` comment that names the
  constraint behind it, the ceiling, and the upgrade path:
  `# ponytail: deadline 2026-10 release; global lock, per-account locks if throughput matters`.
  The constraint is the part a later reader can't recover from the code.
- After two failed fixes for the same error, don't try a third variant. Tell
  the user what you tried and what happened, then diagnose again from scratch.

## Inherited code that looks wrong

This applies to code the task made you read or change; don't go looking for
more. An odd sleep, a tiny page size, or an old pinned version usually had a
reason: a library bug, a machine limit, an API limit, a deadline. Leave it as it
is and add one note per item to the final report:

```markdown
**sync.py:9 `time.sleep(1.2)`, `per_page=50`**
- Hypotheses: (a) undocumented API rate limit (medium); (b) deadline: commit says "quick fix before release" (medium)
- Evidence: `git blame` → h-tanaka, 2023-03-02, "quick fix before release"; no comment, no ADR
- Question for h-tanaka (last commit 2024-01): "Was the 1.2s sleep added because of 429s from /orders, or as a precaution?"
- Proposal (not implemented): if (a) no longer holds, `per_page=500` and no sleep; measure on staging first
```

Give at least two hypotheses with a confidence each. Address the question to the
person `git blame` names, with their last-commit date, or write "Owner: unknown".
Include a proposal only if the evidence suggests the constraint is gone.

## Database operations

- Before anything that writes to a database (migration, schema change,
  INSERT/UPDATE/DELETE on real data, seed or `fix_db`-style script, D1/SQLite
  file manipulation), report the target DB, the exact statements, the expected
  row impact, and whether it can be undone.
- Destructive or irreversible operations need the user's explicit confirmation.
- Prefer reversible forms: a transaction, a backup first
  (`cp app.db app.db.bak`), an additive migration.

## Verification

- Run the tests, type check, and lint the repo already has. New non-trivial
  logic gets one test that fails if the logic breaks.
- Check one other feature that depends on the code you changed.
- In the report, give each verification command and its result. List what you
  did not verify and why; don't write "should work" about it.

## ADR

After completing non-trivial work, write an ADR: a new feature, an architectural
choice, a dependency added, a schema change, anything a future reader would ask
"why is it like this?" about. A new feature gets one even when it is small or
follows an existing pattern. Only trivial fixes (a typo, an obvious one-liner)
need none. The test: could someone who wasn't in this session understand and
safely change the result from the code and the ADR alone? Use six
sections: Context, Decision, Reason (including the actual code), Alternatives
rejected, Consequences, Verification. If the `writing-adrs` guidance is
available, follow it for the details.

## Reporting

- Write to the user in Japanese. Code, identifiers, commit messages, and ADRs
  are in English unless the repo does otherwise.
- Mark claims you are unsure of as high, medium, or low confidence. If a medium
  or low one is something only the user can settle, ask before building on it.
- A checkpoint in a long task has three items: done (with evidence), next,
  concerns.

## Stack (this user's environment)

These are this user's defaults, not a universal standard. Adjust them to the
stack the target project uses.

- **TypeScript/React**: Tailwind CSS v4, strict tsconfig, oxlint. Several repos
  alias `vite` to Vite+ (`@voidzero-dev/vite-plus-core`), so run the scripts in
  `package.json` rather than assuming plain Vite. Prefer CSS over JS for
  presentation; add no state library unless one is present.
- **Cloudflare Workers**: check the wrangler config before assuming a Node
  runtime API is available.
- **Python**: uv (`pyproject.toml` + `uv.lock`), pytest, SQLite. Use `uv run`,
  not bare pip.
- **Google Apps Script**: clasp + esbuild (`esbuild-gas-plugin`); GAS has no Node
  stdlib at runtime.
- **Node**: managed with nvm; take the version from the repo.
