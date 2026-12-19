---
name: artifact-submodules
description: Clone, inspect and update the artifact's submodules (sable, sable/rulesets, ggplots), and move their pointers after a change is pushed to one of those repositories. Use when a submodule is empty or on the wrong commit, when sable, ggplots or rulesets got a new commit, or before tagging the artifact.
---

# The artifact's submodules

| Path | Repository |
|---|---|
| `sable/` | Sable-Incremental-Cache-Eviction/sable |
| `sable/rulesets/` | Sable-Incremental-Cache-Eviction/rulesets (a submodule of sable, not of this repository) |
| `ggplots/` | Sable-Incremental-Cache-Eviction/ggplots |

This repository records one commit of `sable` and one of `ggplots`; sable in turn records
one commit of `rulesets`. The two submodules sit side by side so that
`ggplots/results -> ../sable/results` resolves.

## Clone and inspect

```sh
git clone --recurse-submodules https://github.com/Sable-Incremental-Cache-Eviction/Sable-Artifact-NSDI27.git
git submodule update --init --recursive      # in an existing clone, or after pulling
git submodule status --recursive             # the recorded commit of each submodule
```

A leading `+` in `git submodule status` means the checked-out commit differs from the
recorded one; `-` means the submodule is not initialized.

## Move a pointer after a push

Changes are made in sable, ggplots or rulesets themselves and pushed there first. Then
point this repository at the new commit:

```sh
git -C sable fetch origin main
git -C sable checkout origin/main
git -C sable submodule update --init --recursive   # follow sable's own rulesets pointer
git add sable
git commit -m "Update the sable submodule to <short sha>"
git push
```

Do the same with `ggplots`. A change to rulesets reaches this repository in two steps: move
sable's `rulesets` pointer in the sable repository and push, then move this repository's
`sable` pointer.

Confirm the pointer on GitHub afterwards:

```sh
gh api repos/Sable-Incremental-Cache-Eviction/Sable-Artifact-NSDI27/contents/sable --jq .sha
```

## Pitfalls

- `git submodule update --remote` does not reliably move the pointer here; fetch and check
  out `origin/main` explicitly as above.
- `git submodule update --init` (without `--remote`) resets a submodule to the recorded
  commit, undoing a checkout that has not been committed yet. Commit the pointer first.
- Do not commit inside `sable/` or `ggplots/` from this repository's checkout and leave it
  unpushed; this repository would then record a commit nobody else can fetch.
- Generated files (datasets, code, results, CSVs, figures) are gitignored inside each
  submodule, so running the evaluation never shows the submodules as modified.
