---
name: ticket-quick-add
description: End-to-end run for a Linear ticket — pull the impacted repos onto latest main, check for blockers and open questions, set up the ticket and its worktrees, implement, open PRs, /code-review xhigh and fixes, then CodeRabbit triage. With --program it implements a custom program instead (/add-custom-program, PRs in benefits-api and program-ops, /api-qa-execution with a Linear results comment). Use when the user says they're ready to pick up or implement a ticket. Takes the ticket ID and an optional --program flag (e.g. MFB-1234 --program).
---

# Ticket quick add

Run this for the ticket given as the argument. With `--program`, the ticket is a custom program implementation; without it, it's a regular ticket. Steps marked **[program]** run only with `--program`; steps marked **[regular]** run only without it.

Paths are relative to `<mfb-workspace>`, the folder holding the MyFriendBen repos.

Stop and ask at any point if something needs the user's decision or goes wrong.

**Linear:** write only in step 3 (assignment, status, cycle) and step 8 (the QA comment). Propose follow-up tickets in step 10; create one only when the user asks, in Triage, assigned to the team's triage owner (`get_triage_responsibility`).

1. Bring the impacted repos up to date on `main`.
   - Pick the impacted repos from a surface read of the ticket (title, description, linked PRs). **[program]** Always benefits-api and program-ops. Use the main checkouts (e.g. `benefits-api/`), never worktrees (`<repo>-wt-*`, `benefits-api/.claude/wt-*`).
   - For each, check the current branch and `git status --porcelain`.
   - **Hard gate:** if any repo is on a branch other than `main` or has uncommitted changes, list each one (repo, branch, dirty files) and ask the user whether it can be switched back to `main`. Wait for an explicit yes per repo. Never stash, commit, reset or discard anything yourself. If they say no, stop and ask how to proceed.
   - Then, in each repo: `git checkout main && git pull --ff-only`. If the pull fails (diverged local `main`), stop and report.
2. Analyze the ticket for blockers, open questions and concerns. Write nothing yet.
   - **[program]** Read the ticket, its comments, related and Discovery tickets, the program-ops spec, record and `decisions.md`, and the benefits-api code it builds on.
   - **[regular]** Read the ticket, its comments, related tickets, and the code it touches.
   - Raise only items with evidence: a rule the code or spec actually breaks, a missing input, an unsettled decision. Judge by what the current code hits, not hypotheticals. Follow-ups from a finalized Discovery are FYI (likely resolved), never gates. Label your own suggestions as yours.
   - If any part of the ticket is blocked, the whole ticket waits. No partial implementation.
   - If there are none, say so.
   - If there are any, list them, then stop. Go through them with the user one at a time, giving for each:
     - **Plain version:** what goes wrong, in a sentence or two with no code terms.
     - **Example** (screener-facing items): an invented household (members, ages, income, answers) and what it sees now versus what it should see.
     - **History:** the decision, ticket or PR it traces to.
     - **Technical:** the cause, with `file:line`.
     - **Scope:** what in the ticket depends on it.

     Wait for their decision before moving to the next.
   - **Hard gate:** once every item is settled (or there were none), stop and ask the user to type `implement`. Don't touch the ticket or write any code until they reply with `implement`; any other reply, including "yes" or "go ahead", isn't approval. Answer it and ask again.
3. Set up the ticket and its worktrees.
   - Make sure the ticket is assigned to the user, In Progress, and in the current cycle.
   - Contain all of the ticket's work in one git worktree per impacted repo, branched off the freshly pulled `main` and named with the ticket's Linear branch name (`gitBranchName`). Never edit in the main checkout.
     - benefits-api: `benefits-api/.claude/wt-<ticket>` (gitignored; `decouple` finds `.env` by walking up). Never copy or link `.env`. Symlink `venv` (`ln -s ../../venv venv`) for the black hook.
     - Other repos: sibling `<repo>-wt-<ticket>` (e.g. `program-ops-wt-1332`).
   - An untracked repo CLAUDE.md isn't in the worktree: read the main checkout's by path before the first edit.
   - Steps 4–9 run in the worktrees, including `/add-custom-program` and the local server for `/api-qa-execution`.
4. Implement.
   - **[program]** Run `/add-custom-program {ticket}`.
   - **[regular]** Implement the ticket directly.
5. Once implemented, commit and open a PR.
   - **[program]** One in both benefits-api and program-ops. `/add-custom-program` covers the migration check, PR template and ready state.
   - **[regular]** One in each repo the change touches. First merge the latest `origin/main`; in benefits-api, `makemigrations --check --dry-run` must be clean. Open it ready, not draft, with the body structure from team-claude-config `docs/PR_TEMPLATE.md`.
   - Before every commit, review the diff for sensitive data (no real PII, PHI or secrets; staging and prod screen data count) and for ticket numbers in code. They belong only in commit messages, PR titles and bodies. Never `--no-verify`.
   - Write each PR body to its own `mktemp` file, never a shared name like `/tmp/pr_body.md`.
   - After every push, check the PR description against the diff. Edit it only if stale, and keep the CodeRabbit block.
6. Run `/code-review xhigh` on the results. Check each finding against the runtime path: does the current code hit it, and is it spec-backed? Fix the real ones; for the rest, say why they're skipped. A finding never justifies a redesign.
7. Summarize what was completed.
8. **[program]** Run `/api-qa-execution {ticket} local`. If every scenario passes, post a comment summarizing the results on the ticket.
9. Check every PR for CodeRabbit comments and triage them as in step 6. Don't watch CI or wait on checks; the user reports back.
10. Finish with a summary of everything completed, then what's still needed:
    - **Before merge:** merge the latest `origin/main` and re-run `makemigrations --check` before calling a PR mergeable. Never merge yourself; the user merges on their explicit go-ahead.
    - **After merge:** benefits-calculator publishes only after the benefits-api prod deploy is green. A program imports only after its calculator deploys. A gated program's PR says under Deployment "don't activate until <upstream> is active". Remove the worktrees.
    - **Follow-ups:** proposed tickets, not yet created.
