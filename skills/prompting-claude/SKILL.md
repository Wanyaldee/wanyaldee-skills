---
name: prompting-claude
description: Use when writing or revising a system prompt, SKILL.md, CLAUDE.md, subagent definition, or agent harness for a current Claude model (Opus 5.6, Sonnet 5.6, Fable 5.2, and later), when choosing an effort level, or when a prompt written for an older Claude model makes a newer one over-ask, over-build, stop early, or write badly. Not for ordinary coding tasks.
---

# Prompting current Claude models

Anthropic publishes one prompting guide per model and revises it with each
release. This skill holds no copy of the snippets, because copies go stale
within months. It says where to look and what this user has measured.

## Read the live guide first

Fetch the page for the target model before you write or change a prompt:

| Model | Page under `https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/` |
|---|---|
| Opus 5.6 (`claude-opus-5-6`) | `prompting-claude-opus-5-6` |
| Sonnet 5.6 (`claude-sonnet-5-6`) | `prompting-claude-sonnet-5-6` |
| Fable 5.2 (`claude-fable-5-2`) | `prompting-claude-fable-5-2` |
| Techniques for every model | `claude-prompting-best-practices` |

For a newer model, try the same URL pattern. Each guide opens with an index from
symptom to section. Copy a snippet verbatim, only for a symptom you have seen,
and check the cost the guide states for it. The snippets are for applications
that call the API; the Opus 5.6 guide says Claude Code doesn't need them.

For API code, request parameters, or a model migration, use the `claude-api`
skill. Its `prompt-audit` subcommand reviews existing prompts and skills line by
line.

## Opus 5.6 in short

Checked against the guide on 2026-12-23.

- **Effort** defaults to `medium`. Start there and test other levels. A level
  is not the same amount of thinking as on another model.
- **It follows style rules literally.** A rule that trades grammar for brevity
  makes its writing hard to read, and "be concise" adds little because it is
  already concise. Say who the reader is and what they need.
- **It can be too cautious.** Loose approval rules and old warnings make it stop
  on routine work. Name the exact actions that need approval, and enforce the
  ones that must never slip in code (a hook or a permission rule).
- **It can start on tools before it states a plan.** If a person is watching, ask
  for one or two sentences first.
- **Don't ask it to write out its reasoning in the reply.** That can return a
  `reasoning_extraction` refusal.
- **Keep the history append-only.** Editing `system`, `tools`, or an earlier
  message during a conversation can return a 400. Put new instructions in a new
  message.

## Writing skills and CLAUDE.md for it

1. **Run the task without the skill first**, at least three times. Leave out
   every rule the model already follows. On 2026-12-23, Opus 5.6 with no skill
   fixed a shared root cause, followed a directory README, and reported its own
   assumptions in every run of three small Python tasks.
2. **Keep what only the author knows**: preferences, environment facts,
   thresholds, required formats, and the reason for each.
3. **Give every rule its scope.** "When you find odd code, report it" sent the
   model into unrelated files in 6 of 6 runs. "Code the task made you read" is a
   scope.
4. **State a rule once**, at normal volume, with its reason. Leave out lists that
   repeat the body as anti-patterns or excuses, unless a test shows the model
   breaks the rule without them.
5. **Pin a format with one example** where the shape matters.
6. **Run the same tasks with the skill** and compare the result, the length, and
   the cost. If a rule changes nothing, remove it.

**Never cut a rule that exists so that people understand the work** (ADRs, their
Reason and Verification sections, notes on inherited code, stated plans and
evidence) because a newer model finds it unnecessary. Extra length or cost is
not a reason either. Only the user decides to drop one.

A cheap way to run both arms is a throwaway repo with the skill copied to
`.claude/skills/`, and
`claude -p "<task>" --model claude-opus-5-6 --setting-sources project`, which
leaves out user-level settings and plugins.
