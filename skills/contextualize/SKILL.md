---
name: contextualize
description: "Run only when the user explicitly calls it, before implementing a feature. Puts the work on its own branch and gathers only the context needed. Does not implement anything."
disable-model-invocation: true
---

# Contextualize

Prepare to implement one feature. Do not edit files, run tests, commit, push or implement anything.

## 1. Check the request

You need the feature and a branch name. If the feature is unclear, ask and stop. If no branch name is given, make a short one such as `feature/<feature-name>` from the request. Do not read files to name it.

## 2. Put the feature on its own branch

Use only Git commands in this section. Check the name with `git check-ref-format --branch <name>`, then check `git branch --show-current` and `git status --porcelain`.

- **Already on this feature's branch:** stay on it, even with uncommitted changes. Report that they exist.
- **Not on it, with uncommitted changes:** stop and tell me.
- **Not on it, with a clean tree:** run `git fetch origin`, then check for the branch with `git branch --list <name>` and `git ls-remote --heads origin <name>`.
  - If it exists, run `git switch <name>`. If it is also on origin, run `git pull --ff-only origin <name>`.
  - If it does not exist, run `git switch main`, `git pull --ff-only origin main`, then `git switch -c <name>`.

Changes to `HANDOFF*.md` files do not count as uncommitted changes in the checks above. Leave them in the working tree.

Never implement on `main` or reuse another feature's branch. If unsure whether a branch belongs to this feature, ask and stop. If a command fails, stop and show the error. Never stash, reset, clean, discard, delete or force anything.

## 3. Read only what is needed

1. Read the handoff named in the request. If none is named, read `HANDOFF.md`. If it is missing, ask which handoff file to use and stop.
2. Start with files named in the request or the relevant part of the handoff.
3. If more is needed, search for specific names or terms. Read the relevant sections instead of whole files where possible.
4. Open no more than 5 files besides the handoff. If that is not enough, say what is missing and why, then ask before reading more.

Do not scan the whole repository, list its full tree, read unrelated files, or print large files or logs. Do not use subagents to get around these limits. Do not guess about code you have not read.

## 4. Report and stop

Keep the report brief:

- current branch
- feature goal and what is out of scope
- files read, and files likely to change
- short implementation steps and how to test them
- conflicts, unknowns and decisions needed from me

Then stop and wait for my approval.