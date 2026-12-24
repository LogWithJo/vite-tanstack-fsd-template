---
name: smart-commit
description: Audits git diff for naming, FSD architecture, and potential bugs before staging and creating clean, structured conventional commits. Trigger on "commit", "git commit", "push to github", or "smart commit".
---

# Smart Commit & Pre-Commit Audit Workflow

Whenever the user asks to commit, prepare commits, or push to GitHub, follow these steps strictly in order:

## Phase 1: Inspect Changes

1. Run `git status` and `git diff` (and `git diff --staged` if anything is already staged) to inspect every modified, added, or deleted file.
2. Do NOT run `git add`, `git commit`, or `git push` yet.

## Phase 2: Code, Naming & Architecture Audit

Review only the changed files (and their direct imports/references) for:

1. **Naming Standardization**: Check variables, functions, types, components, hooks, and file names. If any name is unclear, inconsistent, or unprofessional, rename it cleanly and update all references safely.
2. **Architecture & Boundaries (FSD / Project Structure)**: Verify imports respect project layer boundaries (no illegal cross-slice imports or circular dependencies) and files live in the right folder.
3. **Bug & Risk Check**: Flag anything missing or likely to break later (missing error/empty states, unhandled edge cases, broken types, hardcoded secrets/env issues, or dead code).
4. **Unneeded Exports & Barrel Cleanup**: Identify unused or unnecessary exports (including redundant re-exports in `index.ts` barrel files) and remove or flag them if nothing outside the file consumes them.

## Phase 3: Report & Fix

- If you made automatic renames or safe minor fixes, briefly list what you changed and why.
- If you found critical issues/bugs that could break the app later, list them clearly and **ask the user for confirmation** before committing.
- If everything is clean (or fixes are applied and verified), proceed to Phase 4.

## Phase 4: Verification

Run the project's checks (e.g., `pnpm typecheck` / `pnpm lint` all tests that project uses) on the changes to ensure nothing broke from renaming.

## Phase 5: Group, Stage & Commit

1. Group changes logically by feature/purpose (do NOT dump unrelated changes into one giant commit).
2. Use Conventional Commits format (`feat:`, `fix:`, `refactor:`, `chore:`, `style:`, `docs:`).
3. Execute `git add <files>` and `git commit -m "<message>"` for each logical group.
4. Only run `git push` if the user explicitly asked to push to GitHub.
