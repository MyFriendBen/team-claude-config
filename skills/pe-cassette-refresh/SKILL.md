---
name: pe-cassette-refresh
description: Weekly PolicyEngine drift check for benefits-api. Re-records every PolicyEngine spec-scenario cassette at PE `frontier` (early warning) and `current` (adoption), opens a PR adopting the programs whose values didn't change, and files one Linear rollup ticket for value changes plus a separate Urgent ticket per screener-breaking change. Run by the on-call dev Monday or Tuesday (to see what the coming PE update brings) and again Wednesday after PE updates `current` (to adopt it). When frontier changes nothing beyond current, the Monday run adopts frontier and Wednesday is only a version check.
usage: /pe-cassette-refresh [--dry-run]
example: /pe-cassette-refresh
---

<command-name>pe-cassette-refresh</command-name>

# PolicyEngine Cassette Refresh

PolicyEngine (PE) serves only what `current` and `frontier` resolve to, and staging and prod ride `current` with no pin. So a PE release changes what households see the day PE promotes it. This skill measures that change against our spec scenarios and turns it into a PR and tickets.

- **Who and when:** the on-call dev, twice a week. PE updates `current` weekly, around Wednesday, and Monday's `frontier` is what it becomes. Run Monday or Tuesday to see what's coming, and again after the update to adopt it. If the Monday run adopted frontier (Step 5), skip the after-update run: confirm `current` equals the suite pin `PE_TEST_VERSION`, and run the skill as usual only if PE promoted a different version. Steps for the on-call dev: Outline, "On-Call Rotation".
- **Triage:** screener-breaking findings are hotfixes (Urgent tickets). Value changes ship in the normal weekly release. The skill never makes their spec and assertion updates (see Rules): the on-call dev does, after triaging the rollup, adding them to the adoption PR or a follow-up PR. They can't pass before PE updates, and until they land the module stays held.
- **`--dry-run`:** do everything except push, open the PR, and write to Linear. Print the PR body and ticket drafts instead.

The mechanics live in benefits-api: `manage.py record_and_diff` (`programs/management/commands/record_and_diff.py`) and the suite pin `PE_TEST_VERSION` (`programs/programs/testing_fixtures/pe_integration.py`). See `docs/TESTING.md` there. This skill runs them and does the judgment.

## Rules

- Only call the private `household.api.policyengine.org`. Never the public API.
- Never print, copy, link or edit any `.env` file. Recording reads PE credentials from `benefits-api/.env` through `decouple`, which finds it by walking up from the worktree.
- Never edit a `spec.md` expected value, and never merge. The PR and tickets go to people.
- If a stage fails, stop. Say which stage failed and why, and keep the run directory so triage can be finished by hand.
- Don't flush Redis during a run. PE limits how many bearer tokens are minted per month. Recording runs in one process and caches one token for ~30 days in the Redis database `REDIS_URL` names; flushing it forces a new one.

---

## Step 1: Preflight

Run from the root of the dev's benefits-api checkout. Stop at the first failure and tell the dev what to fix.

```bash
API=$(git rev-parse --show-toplevel)             # the dev's benefits-api checkout
git fetch -q origin
redis-cli ping                                   # PONG; else: redis-server --daemonize yes
grep -c -E '^POLICY_ENGINE_CLIENT_(ID|SECRET)=.' .env   # must print 2; never print the values
gh auth status
```

Confirm Linear works by listing teams through the Linear MCP; tickets go to team **MFB General**.

Set the run's values. Resolve PE once: it can promote mid-run.

```bash
DATE=$(date +%F)
VERSIONS=$(curl -sf https://household.api.policyengine.org/versions/us)   # -f: an HTTP error fails here
CURRENT=$(echo "$VERSIONS" | python3 -c 'import json,sys; print(json.load(sys.stdin)["current"])')
FRONTIER=$(echo "$VERSIONS" | python3 -c 'import json,sys; print(json.load(sys.stdin)["frontier"])')
PIN=$(git show origin/main:programs/programs/testing_fixtures/pe_integration.py | sed -n 's/^PE_TEST_VERSION = "\(.*\)"$/\1/p')
echo "DATE=$DATE CURRENT=$CURRENT FRONTIER=$FRONTIER PIN=$PIN"
```

Stop unless `CURRENT`, `FRONTIER` and `PIN` are all exact versions (`2.53.1`, not empty or an alias). Shell variables don't carry between commands, so set these values again (or substitute them) in every later command.

## Step 2: Worktree

Work in a fresh worktree off `origin/main`, inside `.claude/` (gitignored), so the dev's checkout is untouched and `.env` is found by walking up.

```bash
cd "$API"
WT="$API/.claude/worktrees/pe-drift-$DATE"
git worktree add -b "pe-drift/$DATE" "$WT" origin/main
ln -s "$API/venv" "$WT/venv"                     # the pre-commit hook runs venv/bin/python; gitignored
RUN=/tmp/pe-drift/$DATE                          # under --dry-run: /tmp/pe-drift/$DATE-dryrun, so a later real run keeps the drafts
PY="$WT/venv/bin/python"
```

Run every later command from `$WT` with `$PY`.

## Step 3: Frontier pass (warning only)

Skip if `FRONTIER == CURRENT`.

```bash
cd "$WT" && "$PY" manage.py record_and_diff --target "$FRONTIER" --out "$RUN/frontier"
```

Takes several minutes: a baseline replay, then a serial live recording of every PE scenario. Writes `$RUN/frontier/diff.json`. Nothing in the worktree changes. If `baseline.log` shows failures, `main` itself is broken: stop and report them.

## Step 4: Current pass (adoption)

Always run it. Even when `CURRENT == PIN`, modules still pinned below `CURRENT` get re-recorded.

```bash
cd "$WT"
# Step 3 ran: reuse its baseline.
"$PY" manage.py record_and_diff --target "$CURRENT" --out "$RUN/current" --baseline "$RUN/frontier/baseline" --adopt
# Step 3 was skipped:
"$PY" manage.py record_and_diff --target "$CURRENT" --out "$RUN/current" --adopt
```

`--adopt` moves `PE_TEST_VERSION` to `CURRENT`, copies in the new cassettes of every unchanged module and removes its pin, and pins every changed module at its old version with a reason. `diff.json` lists both under `adopt`. A module pinned ahead of `CURRENT` (e.g. at `frontier` to test a new input) is left as it is and listed under `ahead`; it catches up when the suite pin reaches it. A pin is only ever module-level `PE_VERSION = "<version>"` / `PE_VERSION_REASON = "<why>"`: the command refuses to start if a test class sets `pe_version`, or a constant is annotated, commented, imported or set twice, naming the file. Rewrite that pin in the plain form (don't delete it) and rerun.

**Current-pass changes are already live:** staging and prod serve `CURRENT` today. Frontier changes are coming.

## Step 5: Verify and open the PR

Set `ADOPTED=$CURRENT`. If `git -C "$WT" status --porcelain` is empty, the current pass changed nothing: skip to the frontier check with nothing to commit. Otherwise:

```bash
cd "$WT" && VCR_MODE=none "$PY" -m pytest -q -p no:cacheprovider -m integration
```

It must pass. A failure means adoption left a module inconsistent; stop and report it.

Commit. If the black hook reformats a file, `git add` it and commit again.

**Adopt frontier when it changes nothing more.** Skip if Step 3 was skipped. Compare `$RUN/frontier/diff.json` with `$RUN/current/diff.json`: the same scenarios must be listed as changed, each with the same `after` answer (`eligible` and `value`). If they match, PE's update changes nothing for us, so adopt frontier now and save the after-update run (`record_and_diff` can only adopt by recording live, so this is one more pass):

```bash
cd "$WT" && "$PY" manage.py record_and_diff --target "$FRONTIER" --out "$RUN/frontier-adopt" --adopt
VCR_MODE=none "$PY" -m pytest -q -p no:cacheprovider -m integration
```

An `error` only in the frontier pass doesn't block this: the adopt run records every scenario again. If the adopt run shows any `error`, a change the current pass didn't show, or a failing replay, `git reset --hard HEAD && git clean -fd` and ship the current adoption. Otherwise commit and set `ADOPTED=$FRONTIER`.

If nothing was committed, skip the rest of this step. Unless `--dry-run`, push `pe-drift/$DATE` and open a PR titled `PE drift: adopt PolicyEngine $ADOPTED ($DATE)`. Write the body to `$RUN/pr-body.md` (never a shared `/tmp` name), following `.github/pull_request_template.md`:
- **Context & Motivation:** the weekly refresh; `PIN` → `ADOPTED`; if that's `FRONTIER`, say frontier matched current, so the after-update run isn't needed; link the rollup ticket (Step 7) if there is one.
- **Changes Made:** adopted modules; held modules and why, linking the rollup if there is one.
- **Testing:** "Strict replay (`VCR_MODE=none pytest -m integration`) passes." No migrations, config or env changes.
- **Deployment:** none. Test-only change.
- **Notes for Reviewers:** anything surprising from triage.

If Step 7 files a rollup and this step opened a PR, add the rollup link with `gh pr edit --body-file "$RUN/pr-body.md"` (not under `--dry-run`).

## Step 6: Triage

For every module in either `diff.json` whose `status` isn't `unchanged`, and each scenario under it:

1. Read the scenario's test (its docstring states the expected outcome) and the program's spec: `spec.md` beside the tests' parent, or `specs/<state>.md` in a family directory. If there's no spec, work from the test docstrings, and mark the finding "no spec: a person decides" instead of classifying it as a fix or divergence.
2. Read the spec's cited source for the rule that moved.
3. Find the PE change: the `CHANGELOG.md` sections of `PolicyEngine/policyengine-us` between the baseline version and the target:
   `gh api repos/PolicyEngine/policyengine-us/contents/CHANGELOG.md -H 'Accept: application/vnd.github.raw'`
4. Classify:

| Class | Test | Goes to |
|--|--|--|
| **PE fix** | The new value or eligibility matches the spec's cited source | Rollup: update the spec value and the assertion |
| **Divergence** | The new value or eligibility moves away from the cited source | Rollup: investigate; report upstream to PE if PE is wrong |
| **Screener-breaking** | `error` status: a request error (e.g. 422), a renamed or removed PE variable, or anything that would 500 the eligibility endpoint or drop programs from results | **Urgent** ticket |

An `error` seen only in the frontier pass that the frontier adoption (Step 5) then recorded cleanly is transient, such as a timeout: list it under **Coming** in the rollup and file no Urgent ticket.

Give the reason in one sentence, with the citation. When unsure between fix and divergence, say so; a person decides.

Group scenarios that move for one root cause (one changelog entry) into one finding.

## Step 7: Tickets

Skip writes under `--dry-run`; print the drafts.

**Label.** Use `PE Drift`. If it doesn't exist, create it (workspace label, description: "Found by the weekly PolicyEngine cassette refresh").

**This week's rollup.** If an open issue labelled `PE Drift` titled `PE drift rollup — week of <Monday of DATE>` exists (an earlier run this week filed it), update it instead of filing another: rewrite its body from this run, keep findings still shown, and mark those that no longer show as resolved. Add a comment summarising what changed since the last run, and link the PR if this run opened one.

**Previous rollup.** Otherwise, find the latest open issue labelled `PE Drift` titled `PE drift rollup — …`. Findings in it that this run still shows are carried forward, marked "Carried forward from <issue>", not filed again. Comment on the previous rollup linking the new one.

**Rollup** (one per week; skip only if there are no findings and nothing carried forward):
- Team **MFB General**, label `PE Drift`, priority High, title `PE drift rollup — week of <Monday of DATE>`.
- Body:
  - Header: run date, who ran it, `PIN` / `CURRENT` / `FRONTIER`, the adopted version, and the PR if Step 5 opened one. If frontier was adopted, say the after-update run is only a check that `current` equals it.
  - **Live now (`CURRENT`)** and **Coming (`FRONTIER`)** sections. One subsection per program: a table of scenario / before / after, the class and its one-line reason, the spec citation, the PE changelog entry. For a no-spec finding, the class is "No spec: a person decides", the reason says what the test docstring expects, and the citation names the test (`<file>::<test>`) in place of a spec.
  - **Held modules:** the modules `--adopt` pinned at their old version. Fixing one means reconciling its spec, then deleting its `PE_VERSION` / `PE_VERSION_REASON` and re-recording. Adoption runs at `CURRENT`, so a held pin is older than `CURRENT` and PE no longer serves it (modules pinned ahead aren't held; list them separately from `ahead`). Say so: a PR that changes a held module's PE request body can't re-record it until the drift is reconciled. (A held pin PE still serves, e.g. from a manual `--adopt` at `frontier`, can be re-recorded at its pin.)

**Urgent** (one per screener-breaking finding; never folded into the rollup):
- Team **MFB General**, labels `PE Drift` and `Bug`, priority Urgent, title `PE drift: <program> breaks at PolicyEngine <version>`.
- Body: the error, the scenarios hitting it, the changelog entry, and whether it's **live now** (`CURRENT`, so prod is broken today, hotfix) or **coming** (`FRONTIER`, fix before PE promotes it).
- Link it from the rollup.

## Step 8: Wrap up

Report to the dev: the versions and which one was adopted, counts per class, links to the PR, rollup and any Urgent tickets, anything triage couldn't decide, and whether the after-update run is needed or only the version check.

Remove the worktree once its branch is pushed, under `--dry-run`, or if Step 5 found no changes: `rm "$WT/venv" && git worktree remove "$WT"`. Under `--dry-run` or with no changes, also delete the branch, or a later run that day fails at `git worktree add -b`: `git branch -D "pe-drift/$DATE"`. Keep `$RUN` until the rollup is triaged.

## First run

Modules recorded before the suite pin existed still carry `PE_VERSION` overrides at old versions, and the suite pin itself trails `CURRENT`. The first run re-records every PE cassette at `CURRENT`, so expect many modules to be held and a large rollup. That rollup is the catch-up backlog.
