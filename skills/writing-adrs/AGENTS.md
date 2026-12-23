# Writing ADRs — AGENTS.md fragment

> Standalone `AGENTS.md` copy of the `writing-adrs` Claude Code skill, for
> agents that read `AGENTS.md` passively instead of invoking a Skill on
> demand. [SKILL.md](SKILL.md) is authoritative — edit it first, then bring
> this fragment in line. No content differs from `SKILL.md`; nothing in it
> was Claude-Code-specific. To use this in another project, see the root
> [`AGENTS.md`](../../AGENTS.md) or [`README.md`](../../README.md).

An ADR records why code exists, not just what it does. Six sections, in this
order: **Context, Decision, Reason, Alternatives rejected, Consequences,
Verification.** Reason and Verification are the two that most often lack
evidence, so most of this skill is about them.

## When to write one

- After completing non-trivial work: a new feature (small ones and ones that
  follow an existing pattern included), an architectural choice, a dependency
  added, a schema change, anything a future reader would ask "why is it like
  this?" about.
- Only trivial fixes (a typo, an obvious one-liner) need none. If you are unsure,
  write one.
- File as `docs/adr/NNNN-title.md`, numbered sequentially from the highest
  existing number (create the directory if none exists). If the repo already
  splits ADRs into `docs/adr/en/` + `docs/adr/ja/` with cross-links, follow
  that split; otherwise a single file is fine.

## The six sections

### Context

What situation or problem led to this work. What was true before, what
question was open.

### Decision

What was actually done, in enough shape that a reader knows the mechanism
without reading the diff.

### Reason — why this code, specifically

Not a restatement of Decision. Decision says *what* was done; Reason says
*why it looks like this and not some other way that would also have
"worked."*

**Paste the actual code** (or the load-bearing excerpt) in a fenced block,
then explain the choices in it — specific values, algorithm,
ordering, library — against what a reader would naturally question about
each one. Prose that only names identifiers (`the retry loop`, `the timeout
value`) without showing the code makes the reader reconstruct the thing
being justified before they can judge the justification.

**Name the specific reason.** Phrases like these would justify almost any
implementation, so they explain nothing about this one:

- "for reliability" / "for better performance" / "for robustness"
- "to handle edge cases" / "for better UX"
- "this is the standard/best-practice way to do it"

Test: could the sentence be pasted into a different PR with different code and
still sound right? If so, replace it. If the approach really is standard, say
that in one line, then explain the one choice that isn't obvious.

**Why this bar exists:** AI assistance has made writing code nearly free. It
has not made *understanding* code free. A change nobody involved can explain
is a change nobody can safely modify, debug, or take responsibility for
later — including the author, months on. The Reason section is where that
understanding gets forced into words, with the code sitting next to the
explanation so the two can be checked against each other.

Example, with one line per choice a reader would question:

```python
def fetch_with_retry(url, max_attempts=5):
    for attempt in range(max_attempts):
        try:
            return requests.get(url, timeout=5)
        except requests.RequestException:
            if attempt == max_attempts - 1:
                raise
            time.sleep(2 ** attempt)
```

- `except requests.RequestException`, not bare `except`: scoped to
  network/HTTP failures only, so a bug in caller code doesn't get silently
  retried too.
- `2 ** attempt` backoff, not a fixed delay: a fixed 1s delay across five
  attempts hammers a struggling server at a constant rate; exponential
  waits 1+2+4+8 = 15s in total and backs off harder each time.
- `max_attempts=5`, not unbounded: a dead endpoint fails after at most 40s
  (15s of waits, five 5s timeouts) instead of retrying forever.
- last-attempt `raise`, not swallow-and-return-`None`: a caller checking the
  return value for `None` would mistake a real outage for an empty result.

### Alternatives rejected

One line each, with the specific reason it was rejected. "Considered X" with
no reason is not an entry.

### Consequences

What this makes easier or harder going forward. Known ceilings, including
anything shipped as a deliberate shortcut and left for later.

### Verification

What was actually run to confirm this works — and what was *not* verified.
"Not run end-to-end because X" is a valid, useful line, not a confession.

Each entry has one of two shapes:

**Tool-run checks (compiler, build, tests, linter, type checker): the
command and its full output.** Paste the log in a fenced block exactly as
printed — every warning, not just the last `Finished`/`ok` line. A summary
like "`cargo build`: passed, 1 warning" is a claim; the log is the evidence,
and the trimmed-away warning is often what a later reader is looking for. A
long log goes inside a `<details>` block, still complete.

````markdown
`cargo build --release`:

```
   Compiling app v0.3.1 (/work/app/src-tauri)
warning: unused variable: `theme_prev`
  --> src/settings.rs:42:9
...
    Finished `release` profile [optimized] target(s) in 41.87s
```
````

(`...` here only shortens this example; in an ADR, paste every line.)

**Checks a person makes (UI, UX, behavior on a real device): what was
checked, and a signature.**

```markdown
- Dark-mode toggle on the settings screen; sidebar contrast readable.
  Verified-by: wanyaldee (human), 2026-10-13
```

The signature names who answers for this check if it turns out wrong. Git
records who *committed*; only the ADR records who *verified*. When the
committer and the verifier are the same person on record, the pair gives a
baseline of trust — both can be forged, but forging them takes deliberate
effort. An agent signs only checks it ran itself: when a human did the
check and the agent only heard about it, the human's name goes on the
`Verified-by:` line, not the agent's. A check nobody did is listed under
**Not verified**, never left unsigned.

**Operations that change state (database writes and migrations, anything
run with `sudo`, deploys, service restarts): a record per operation.** These
are not checks — they are actions someone will need to trace or undo later.
Each one gets its intent, its target, the full log, and who verified the
result:

````markdown
- **Operation:** backfill `last_login_at` for existing users
  **Intent:** every existing row gets a non-NULL approximate value, so the
  admin page isn't blank for them
  **Target:** staging, `appdb`
  **Run by:** Claude Sonnet 5.5 (AI agent), 2026-10-13

  ```
  $ mysql -u admin -p appdb -e "UPDATE users SET last_login_at = updated_at WHERE last_login_at IS NULL;"
  Query OK, 18231 rows affected (2.17 sec)
  Rows matched: 18231  Changed: 18231  Warnings: 0
  ```

  Verified-by: wanyaldee (human), 2026-10-13 — `SELECT COUNT(*) FROM users
  WHERE last_login_at IS NULL` returned 0
````

Write the intent as the result the operation should produce, so the
verifier has something to compare against. The verifier checks that
result — "`Query OK`" or exit 0 only shows the command ran. A command with
no output is recorded as `(no output, exit 0)`. An operation whose result
nobody checked is listed under **Not verified**.

**Review by another model is supporting evidence, not verification.** Have
a second model (or agent) review the change if you like, and record it as
`Reviewed-by: <model>`, but do not count it as a check of the behavior.
Models share blind spots, just as two reviewers from the same team share
assumptions — a second reviewer raises confidence without replacing someone
looking at what the code actually does. That holds for human reviewers too.
