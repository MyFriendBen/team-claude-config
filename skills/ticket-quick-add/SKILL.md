---
name: ticket-quick-add
description: End-to-end run for a Linear ticket — create worktrees off latest main for the impacted repos, check for blockers and open questions, set up the ticket, implement, open PRs, /code-review xhigh and fixes, then CodeRabbit triage. With --program it implements a custom program instead (/add-custom-program, PRs in benefits-api and program-ops, /api-qa-execution with a Linear results comment). Use when the user says they're ready to pick up or implement a ticket. Takes the ticket ID and an optional --program flag (e.g. MFB-1234 --program).
---

# Ticket quick add

Run this for the ticket given as the argument. With `--program`, the ticket is a custom program implementation; without it, it's a regular ticket. Steps marked **[program]** run only with `--program`; steps marked **[regular]** run only without it.

**Locate the repos; don't assume a layout.** Look for each repo's main checkout under `<mfb-workspace>` (the folder passed to team-claude-config `setup.sh`), and confirm it with `git -C <dir> remote get-url origin` (`MyFriendBen/<repo>`). If a repo isn't there, ask the user for its path.

Stop and ask at any point if something needs the user's decision or goes wrong.

**Linear:** write only in step 3 (assignment, status, cycle) and step 8 (the QA comment). Propose follow-up tickets in step 10; create one only when the user asks, in Triage, assigned to the team's triage owner (`get_triage_responsibility`).

1. Create one worktree per impacted repo, off the latest `main`.
   - Pick the impacted repos from a surface read of the ticket (title, description, linked PRs). **[program]** Always benefits-api and program-ops.
   - Branch name: the ticket's Linear `gitBranchName`.
   - In each repo's main checkout: `git fetch origin`, then `git worktree add -b <branch> <path> origin/main`. This leaves the main checkout's branch, local `main` and uncommitted changes untouched; don't switch, pull or clean it.
     - benefits-api: `.claude/wt-<ticket>` inside its checkout (gitignored; `decouple` finds `.env` by walking up). Never copy or link `.env`. Symlink `venv` (`ln -s ../../venv venv`) for the black hook.
     - Other repos: `<mfb-workspace>/.worktrees/<repo>-wt-<ticket>` (e.g. `.worktrees/program-ops-wt-1332`), so ticket worktrees stay out of the workspace's top level.
   - A resumed ticket: check `git worktree list --porcelain` first. Reuse a worktree only if both checks pass: it's listed at the expected path (not the main checkout), and the ticket branch is checked out there. Report how far it is behind `origin/main`, and don't rebase or reset it on your own. If the branch exists with no worktree and the path is free, add one for it (`git worktree add <path> <branch>`). If either check fails (the path is unlisted, detached or on another branch, or the ticket branch is checked out anywhere else, the main checkout included), stop and ask the user how to proceed.
   - An untracked repo CLAUDE.md isn't in the worktree: read the main checkout's by path before the first edit.
   - Every later step reads and runs in the worktrees, the analysis included, as do `/add-custom-program` and the local server for `/api-qa-execution`.
2. Analyze the ticket for blockers, open questions and concerns. Write nothing yet.
   - **[program]** Read the ticket, its comments, related and Discovery tickets, the program-ops spec, record and `decisions.md`, and the benefits-api code it builds on.
   - **[regular]** Read the ticket, its comments, related tickets, and the code it touches.
   - Raise only items with evidence: a rule the code or spec actually breaks, a missing input, an unsettled decision. Judge by what the current code hits, not hypotheticals. An open question in the program's `decisions.md` that affects the ticket is a blocker, unless the log marks it nonblocking. Settled entries, and follow-ups a finalized Discovery marks nonblocking, are FYI (likely resolved), never gates. Label your own suggestions as yours.
   - If any part of the ticket is blocked, the whole ticket waits. No partial implementation. Offer to remove the step 1 worktrees and their empty branches.
   - If there are none, say so.
   - If there are any, list them, then stop. Go through them with the user one at a time, giving for each:
     - **Plain version:** what goes wrong, in a sentence or two with no code terms.
     - **Example** (screener-facing items): an invented household (members, ages, income, answers) and what it sees now versus what it should see.
     - **History:** the decision, ticket or PR it traces to.
     - **Technical:** the cause, with `file:line`.
     - **Scope:** what in the ticket depends on it.

     Wait for their decision before moving to the next.
   - **Hard gate:** once every item is settled (or there were none), stop and ask the user to type `implement`. Don't touch the ticket or write any code until they reply with `implement`; any other reply, including "yes" or "go ahead", isn't approval. Answer it and ask again.
3. Make sure the ticket is assigned to the user, In Progress, and in the current cycle.
4. Implement.
   - **[program]** Run `/add-custom-program {ticket}`, giving it the step 1 worktree paths. Its branch step is already done (each worktree is on the ticket branch), and every edit, commit and command runs in the worktrees, never the main checkouts.
     - Import: `import_programs.py --env local` looks for benefits-api beside the program-ops repo it runs from, so from a `.worktrees/` worktree it finds none, and it never uses the ticket's benefits-api worktree. Run the importer from the benefits-api worktree instead: `venv/bin/python manage.py import_program_records --program-ops-dir <program-ops worktree> --file {key}_program_record.json --dry-run`, then again without `--dry-run`. The same applies to the import in step 8.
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
