# Plan — short aliases for `dev` top-level commands

Status: PR open — [#70](https://github.com/duy0611/dev-cli/pull/70) (`agent/command-aliases` @ `a082c6f`, rebased onto `9427be3`); auto-merge armed; not merged yet

CI incident: the first ubuntu run failed in `cmd/dev-team`
`TestStartAcceptsArchitectAndTester/tester` (`t.TempDir` cleanup raced the
spawned supervisor child). Assistant added `a082c6f`
`test(dev-team): wait for the started task before temp-dir cleanup`, verified
with `go test -count=20 ./cmd/dev-team`. The alias commit's patch-id is
unchanged by the rebase (`90323cc`).
Requested by: dnguyen, 2026-11-28, #proj-dev-cli
Owner: Chief of Staff
Implementer: Assistant

Decision: approved alias set is the recommended one — provider `p`, container
`c`, diff `d`, worktree `wt`, audit `a`; workspace keeps `ws`. Owner directed
the worktree be created from `main` (not from the open ssh-agent PR #68).

## Goal

Only `dev workspace` has a command alias today (`ws`,
`internal/cli/workspace.go:18`). Add short aliases to the remaining top-level
commands so `dev ws …` is no longer the odd one out.

## Recommended alias table (top level)

| Command | Primary | Alias |
|---|---|---|
| provider | `dev provider` | `p` |
| workspace | `dev workspace` | `ws` (unchanged) |
| container | `dev container` | `c` |
| diff | `dev diff` | `d` |
| worktree | `dev worktree` | `wt` |
| audit | `dev audit` | `a` |

Rationale: shortest usable form; `wt` is used instead of `w` because `w` reads
as workspace. Nothing is removed or renamed — every canonical spelling keeps
working.

Alternatives considered:
- Two-letter scheme (`pr`, `ct`, `df`, `wt`, `au`) — internally consistent with
  `ws`, but less ergonomic and `pr` reads as pull request.
- Prefix scheme (`prov`, `cont`, `wt`, `aud`) — no ambiguity, but long enough
  that it saves little.

## Scope decision

This plan covers **top-level commands only**, matching the request ("only
workspace command has alias"). Subcommand aliases (`list`→`ls`, `remove`→`rm`,
`create`→`new`, `logs`→`log`, `shell`→`sh`, …) are a larger surface and are
deliberately **not** in this change. They can be a follow-up once the top-level
pattern is approved.

## Implementation steps

1. **Add aliases** — Assistant.
   Files: `internal/cli/root.go` (constructors are registered there) plus each
   command constructor: `provider.go`, `container.go`, `diff.go`,
   `worktree.go`, `audit.go`. Add `Aliases: []string{"…"}` on the existing
   `*cobra.Command`. No handler changes.
   Outcome: `dev p`, `dev c`, `dev d`, `dev wt`, `dev a` resolve to the same
   commands as their canonical names.

2. **Tests** — Assistant.
   New `internal/cli/aliases_test.go`:
   - table-driven: for each alias, `root.Find([]string{alias})` returns the
     canonical command name (and for groups, `<alias> <sub>` resolves the same
     subcommand);
   - assert no duplicate alias among siblings and no alias equals a sibling's
     canonical name;
   - assert `dev c list` etc. run through the same `RunE` (use the existing
     `execute` helper in `args_test.go` with `DEV_STATE` isolated);
   - keep the existing `TestStartAgentIsTheCommandName` intent: no alias may
     resurrect a removed spelling.
   Outcome: aliases are proven, not assumed.

3. **Docs** — Assistant.
   `docs/USAGE.md` is the operator reference and the repo rule is that a
   command-surface change is not done until it matches. Add the alias beside
   each command reference heading / usage block (`### container (alias: c)`,
   etc.) and one sentence in the command-reference intro that aliases are
   exact short spellings. README only if it grows an alias list (it currently
   does not).
   Outcome: documented surface equals shipped surface.

4. **Verify** — Assistant.
   `make lint && make test` (no engine needed; smoke not required for an
   alias-only change). `git status` clean on the branch; summarize diff.
   Outcome: lint + full test suite pass at the branch head.

5. **Git / PR** — Assistant.
   Separate worktree `agent/command-aliases` from `main`; commit
   `feat(cli): add short aliases for top-level commands`; push and open a PR
   with `--channel 73a54cc0-0a01-48b8-aa79-3879f1499ebd`.
   Outcome: reviewable PR, CI green.

6. **Review** — Chief.
   Check aliases against the approved table, tests actually assert resolution,
   docs updated, no unrelated changes. Verdict first, then findings.
   Outcome: approve or send a specific revision to Assistant.

## Risks and sequencing

- **Conflict with in-flight work.** Assistant is currently editing
  `internal/cli/workspace.go`, `internal/cli/workspace_test.go`,
  `internal/store/workspace.go`, `internal/store/store_test.go` and
  `docs/USAGE.md` on branch `agent/workspace-ssh-agent` for
  `dev workspace ssh-agent on|off`. The alias change touches
  `workspace.go` (one field) and the same USAGE sections. Sequence the alias
  branch **after** the ssh-agent PR merges, or branch from that branch and
  rebase — otherwise there will be avoidable conflicts. Recommendation: wait
  for ssh-agent to land first.
- **Cobra alias collisions** are silent (first match wins), hence the
  uniqueness test.
- **Future commands.** A later top-level command starting with `c`, `p`, `d`,
  `a` would still be unambiguous (aliases are exact), but `wt`/`ws` reserve the
  `w*` space; note it in the docs sentence.
- **Experimental commands.** `diff` is experimental; aliasing it does not
  change its experimental status.
- No database, provider, or behavioral change. Exit codes unchanged.

## Definition of done

- [x] `dev p|c|d|wt|a` and `<alias> <subcommand>` behave exactly like the
      canonical names.
- [x] `dev --help` lists the aliases (root `Long`; cobra does not list child
      aliases itself).
- [x] Alias resolution + uniqueness tests added and passing.
- [x] `docs/USAGE.md` matches the shipped surface; internal anchors updated.
- [x] `make lint` clean; full `make test` only the pre-existing `internal/seed`
      failure (reproduced on `main`).
- [x] PR #70 open, linked to #proj-dev-cli; auto-merge armed (`MERGE`), checks in progress at last check.
- [x] No canonical command removed or renamed.

Review note: commit `bad47f6` is signed (`G`) and authored with the repo's
configured `Buzz Agent <duy.nguyen.public@gmail.com>` identity, same as PR #68.
Non-blocking nits: the root help line wraps between `ws` and `(workspace)`, and
the help-text alias sentence has no test pinning it (behavior is covered by the
resolution tests).
