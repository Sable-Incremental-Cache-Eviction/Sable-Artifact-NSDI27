# CLAUDE.md

This file provides guidance to coding agents (claude, codex, opencode, etc.) when working with code in this repository.

## What this repository is

The NSDI '27 artifact for Sable. It holds no code of its own: `sable/` (with its `rulesets/` submodule) and `ggplots/` are git submodules, and [README.md](README.md) walks a reviewer from a fresh machine to the end-to-end figures. The artifact evaluation covers only the end-to-end evaluation: 20 Sable experiments and three ggplots notebooks.

## Skills

| Skill | Use it for |
|---|---|
| `artifact-e2e-evaluation` | running or checking the artifact evaluation, what is in scope, checks between steps, failures |
| `artifact-submodules` | cloning and inspecting the submodules, moving their pointers after a push |
| `no-ai-slop` | editing prose (README, docs, skills) to remove AI-writing patterns; from [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop), MIT |
| `technical-writing` | writing and revising READMEs, docs and skills: concise, direct technical prose; use together with `no-ai-slop` |

Each submodule has its own skills for its internals: `sable/.claude/skills/` (toolchain, Feldera's DBSP, datasets, circuit generation, running experiments) and `ggplots/.claude/skills/` (conda environment, rpy2, notebooks).

## Layout

```
Sable-Artifact-NSDI27/
├── sable/                          # Submodule: the Sable implementation
│   ├── rulesets/                   # Submodule: rulesets and pipeline configurations
│   └── results/                    # Run and timing logs, written by the experiments (gitignored)
├── ggplots/                        # Submodule: plotting notebooks
│   ├── results -> ../sable/results
│   ├── data/                       # Committed inputs: OVS baseline logs, CAIDA packet sizes
│   ├── csv/                        # Notebook outputs (gitignored)
│   └── generated/                  # The final figures (PDFs; gitignored)
├── assets/                         # Logo
├── .claude/                        # Agent skills (.agents/ links here)
└── README.md, CLAUDE.md, LICENSE
```

## Working rules

- Sable commands run from `sable/` with the `sable` conda environment; notebooks run from `ggplots/` with the `ggplots` environment.
- Never delete `sable/results/*.log`; the notebooks read them and regenerating takes time.
- Change code in the sable, ggplots or rulesets repositories, push there, then move the pointer here (`artifact-submodules`). Keep the pointers at the latest pushed commits.
- Keep this repository's README about the artifact; the sable and ggplots READMEs stay independent of it.
