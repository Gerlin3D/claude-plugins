# pipeline (Claude Code plugin)

Adds `/pipeline:implement` — a deterministic plan → implement → review → fix
pipeline. One task is split across delegated agents, each on the model that fits
its job, and the control flow (review rounds, finding verification, fix loop)
lives in a Workflow script instead of in the session model's head.

## Install

```
/plugin marketplace add D:\Development\claude-plugins
/plugin install pipeline@gerlin-plugins
```

Workflows need a paid plan (or API access) and must not be disabled via
`disableWorkflows` / `CLAUDE_CODE_DISABLE_WORKFLOWS`.

## Usage

```
/pipeline:implement добавь rate limit на экспорт архива
```

The command starts the step pipeline script (`scripts/run.js`) with `{ task }`.
The two user-facing entry points are `/pipeline:implement` and `/pipeline:batch`;
the scripts themselves are kept out of `workflows/` on purpose, so they do not
appear in the slash-command menu.

### A series of steps in one go

```
/pipeline:batch --commit §6.1–6.3 из docs/REFACTORING_CANDIDATES.md
/pipeline:batch
  1. extract usePollingWhile hook (plan §6.2)
  2. replace hand-rolled pairKey helpers with one util (plan §6.2)
```

`/pipeline:batch` expands the argument into a list of `{ title, task, decisions? }`
steps (reading the referenced plan document if needed), shows the list, and starts
the batch script (`scripts/batch.js`), which runs the step script for every step in order.

Policy inside the batch (no questions mid-run):

| Situation | Default | Flag |
| --- | --- | --- |
| Step returns `blocked` | step is skipped, its decisions are collected in the report, series continues | `--stop-on-blocked` stops instead |
| Step ends `unresolved_findings` or `approved_with_failing_checks` | series stops; later steps would build on broken code | `stopOnFailure: false` in args to continue |
| Step `approved` | changes stay in the working tree | `--commit` commits each approved step (`git add -A && git commit -m "<title>"`, hooks respected); a failed commit stops the series |

Without `--commit` every later step's reviewer sees the cumulative diff of the
earlier steps; prefer `--commit` for series longer than two steps.

After the last step the batch runs a **final review of the whole series** with no
briefs at all: the reviewer sees the combined diff (from `baseRef`, the commit the
command recorded before starting) and the project rules, and additionally hunts
for cross-step problems — duplicated helpers, a step undoing another, dead code.
Its findings are reported, not fixed. Disable with `finalReview: false` in args.

### Two review lenses and accepted risks

Every finding carries a `lens`: `brief` (the change deviates from the brief) or
`production` (it breaks in production whether or not the brief asked for it).
The reviewer answers the production question first, as if the brief did not exist.

The architect must list everything it tolerates, defers, or leaves out of scope
under `## Accepted risks`; the pipeline returns that list as `acceptedRisks`
(per step in a batch) so the user decides about them instead of discovering
them in the brief's prose.

## Stages

| # | Stage | Agent | Model | Effort | What it does |
| --- | --- | --- | --- | --- | --- |
| 1 | Discovery | `pipeline:code-mapper` | `haiku` | low | Read-only map of files, patterns, boundaries, risks. Mechanical. |
| 2 | Design | `pipeline:feature-architect` | `fable` | high | Implementation brief, verification commands, **blocking decisions**, accepted risks. |
| 3 | Implement | `pipeline:feature-implementer` | `sonnet` | medium | Changes strictly by the brief, tests, narrow checks. |
| 4 | Review | `pipeline:feature-reviewer` | `opus` | high | Independent read of the diff: production safety first, brief compliance second. Sees the brief and the touched-file list only, never the implementer's report. |
| 5 | Verify findings | `pipeline:finding-verifier` | `sonnet` | low | Two refuters per non-minor finding, one through the code, one through the rules and the brief. A finding is dropped only when **both** refute it. |
| 6 | Fix | `pipeline:feature-implementer` | `sonnet` | medium | Fixes confirmed findings only, then back to stage 4. |
| 7 | Checks | `pipeline:check-runner` | `haiku` | low | Runs the brief's verification commands verbatim, reports raw pass / fail. |
| — | Final review (batch only) | `pipeline:feature-reviewer` | `opus` | high | Whole-series diff without briefs, plus cross-step issues. Reported, not fixed. |

Stages 4 → 5 → 6 loop at most `maxReviewRounds` times (default 2). Findings left
after the last round are returned as `unresolved`, not silently dropped.

## Agents

Six agents in `agents/`. Each one is addressed as `pipeline:<name>` and can also be
delegated to directly with the Agent tool, outside the workflow.

### `code-mapper` — discovery

- **Model / effort / turns:** `haiku` / low / 24
- **Tools:** Read, Glob, Grep (read-only)
- **Gets:** the task text
- **Returns:** a map: relevant files with their role, patterns to preserve, affected boundaries, regression risks, gaps
- **Must not:** propose a design, run commands, change files

Purely mechanical: finds where the task lives so the architect does not spend its
turns on grep. Optional — if it fails, the architect investigates on its own.

### `feature-architect` — design

- **Model / effort / turns:** `fable` / high / 40
- **Tools:** Read, Glob, Grep (read-only)
- **Gets:** the task, the discovery map, the user's answers to earlier blocking decisions
- **Returns:** the implementation brief as markdown with fixed sections: goal, non-goals, files to change, changes, contracts and invariants, steps, acceptance criteria, verification commands, blocking decisions, open non-blocking points, accepted risks
- **Must not:** edit files, invent requirements, widen scope, bury a tolerated risk in prose

The only place where expensive reasoning is spent. Reads the project's sources
of truth (`AGENTS.md`, `CLAUDE.md`, the docs they name, `.claude/skills/`) and
decides **what** to change. Marks a decision as blocking when it touches the data
model, layers, integrations, background jobs or API contracts — the pipeline then
stops and asks the user. For a task worth several commits it designs the first
self-contained slice and lists the rest.

### `feature-implementer` — implement and fix

- **Model / effort / turns:** `sonnet` / medium / 60
- **Tools:** Read, Glob, Grep, Edit, Write, Bash, Skill
- **Gets:** the approved brief (stage 3) or the confirmed review findings (stage 6)
- **Returns:** changed files, tests added or updated, checks run with results, deviations from the brief with reasons, risks
- **Must not:** widen scope, refactor unrelated code, commit, push, change configuration, "fix" a finding it believes is wrong (it leaves the code and explains in `deviations`)

Executes a brief that already says what to change. Applies the project skills
for the touched area, writes tests when behavior changes, runs only the
narrowest checks itself — the full verification runs later.

### `feature-reviewer` — independent review

- **Model / effort / turns:** `opus` / high / 60
- **Tools:** Read, Glob, Grep, Bash (read-only git only)
- **Gets:** the brief and the list of touched files — **never** the implementer's report, to avoid anchoring; in the final batch review no brief at all, only the git range
- **Returns:** verdict, findings with `lens`, file, line, severity, evidence, suggested fix; unmet brief steps; cross-step issues in the final review
- **Must not:** change files, report style preferences as findings

Answers two questions and tags every finding with one: `production` — what breaks
in production regardless of the brief, judged as if the brief did not exist — and
`brief` — where the change deviates from the brief. Production first.

### `finding-verifier` — refute one finding

- **Model / effort / turns:** `sonnet` / low / 10
- **Tools:** Read, Glob, Grep, Bash (read-only git only)
- **Gets:** one finding and the brief
- **Returns:** `refuted` true/false with reasoning that cites the code
- **Must not:** change files, refute a finding just because it is minor or unlikely

Two run per non-minor finding with **different lenses**, not two copies of one
prompt: the `code` refuter proves the failure cannot happen given the
surrounding code, the `rules` refuter proves the invoked rule does not exist,
the brief requires the behavior, or the reviewer misread the diff. A finding is
dropped only when both refute it; otherwise it goes to the implementer, marked
`disputed` when the two disagree. Keeps the implementer from "fixing" false
positives, and the two roads catch different reviewer mistakes.

### `check-runner` — run commands, report raw results

- **Model / effort / turns:** `haiku` / low / 14
- **Tools:** Bash, Read, Glob
- **Gets:** exact commands (the brief's verification commands; in a batch also `git add` / `git commit`)
- **Returns:** one entry per command: pass / fail / not_run by exit code, output tail
- **Must not:** change code, retry with other flags, substitute a command, treat a failure as acceptable

Deliberately dumb: whatever it reports goes into the result as is, and the
commands never upgrade a `fail` or `not_run` to "passed".

### Who sees what

| Agent | Sees the brief | Sees the implementer's report | Sees the code |
| --- | --- | --- | --- |
| code-mapper | no (task only) | no | yes |
| feature-architect | writes it | no | yes |
| feature-implementer | yes | own | yes, edits |
| feature-reviewer | yes (per step) / no (final) | **no** | yes, via git |
| finding-verifier | yes | no | yes |
| check-runner | no | no | runs commands only |

Model and effort live in the agent frontmatter (`agents/*.md`); the scripts
(`scripts/run.js`, `scripts/batch.js`) only reference agents by type. Change the
policy in one place.

Scope of this policy: it applies to the **delegated** agents only. Text and code
produced directly in the session run on whatever `/model` is set to — a plugin
cannot change the session model.

## Blocking decisions

If the architect marks a decision as blocking (data model, layers, integrations,
background-job behavior, API contracts) the workflow returns `status: "blocked"`
before any code is written. The command shows the decisions to the user and
re-runs with `args.decisions` + `resumeFromRunId`; the discovery map is reused
from cache, the architect runs again with the answers folded in.

## Result shape

```
status: approved | approved_with_failing_checks | unresolved_findings | blocked | error
brief, filesTouched, implementation, fixes[]
reviewRounds[]: { round, verdict, briefCompliance[], confirmed[], refuted[] }
unresolved[], minorFindings[]
checks[]: { command, result: pass|fail|not_run, outputTail }, checksNotRun
```

Anything with `fail` / `not_run` is reported as such — the command never
upgrades it to "passed".

## Project-agnostic by design

The agents carry no project-specific rules. They read the conventions of the repo
they run in — `AGENTS.md`, `CLAUDE.md`, and whatever architecture/state/backlog
documents those name, plus `.claude/skills/` for the touched area. Keep project
rules in the project; keep the pipeline here.

## Collisions

Installed plugin agents are addressed with the plugin namespace
(`pipeline:code-mapper`, `pipeline:feature-architect`, …). A repo that also
defines `.claude/agents/code-mapper.md` keeps its own un-namespaced copy — remove
the project copies once this plugin is installed, so one pipeline is in play.

## How the scripts are started

Claude Code registers every `.js` in a plugin's `workflows/` folder as a slash
command. That would put `/pipeline:run` and a second `/pipeline:batch` next to the
real commands, so the scripts live in `scripts/` instead and the commands start
them by path: `${CLAUDE_PLUGIN_ROOT}/scripts/run.js` and `.../scripts/batch.js`
(the variable is substituted in command text when the plugin loads). The batch
script receives the step script's path as `args.runScriptPath`.

The session must be allowed to read the plugin folder for `scriptPath` to work;
a first run may ask for that permission once.

After changing the plugin: `/plugin update pipeline`, then a new session. A
session started before that silently keeps the previous agent definitions and
scripts (first observed run: mapper on fable, architect on opus, from v0.1.0).

## Robustness

- The architect writes the brief as free text; a haiku formatter extracts the
  structured fields. An architect that runs out of turns yields an incomplete
  brief with `status: error, stage: design` and the text so far, not a lost run.
- Every stage is wrapped: a failing agent returns `status: error` with the
  `stage` name instead of throwing out of the workflow (and out of a batch).
- One step must be one commit's worth of work. The architect is told to design
  only the first self-contained slice of an oversized task and list the rest;
  `/pipeline:batch` splits plan items into sub-steps before running.

## Known limits

- The reviewer diffs against `HEAD`, so pre-existing uncommitted changes in the
  working tree show up in its view. Start from a clean tree.
- `resumeFromRunId` is same-session only: a blocked run answered in a new
  session re-runs discovery.
