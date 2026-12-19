---
name: artifact-e2e-evaluation
description: Run the artifact evaluation from a fresh clone to the end-to-end figures - setup, the 20 Sable experiments, and the three ggplots notebooks. Use when asked to reproduce, run or check the artifact, to evaluate it as a reviewer, or when an artifact step fails.
---

# Running the artifact evaluation

The artifact evaluation is the paper's end-to-end evaluation only: 20 Sable experiments
and three ggplots notebooks. The microbenchmarks are out of scope; do not run them unless
asked.

| What | Where | Count |
|---|---|---|
| pipelines | `cord-ofdpa`, `pisces-l2l3-acl`, `ovn-logical-switch`, `antrea-ovs` | 4 |
| update scenarios | `security`, `pruning`, `recovery`, `elasticity`, `telemetry` | 5 |
| Sable experiments | each pipeline × scenario: a run log and a timing log | 20 |
| notebooks | `results-e2e`, `e2e-speedup-and-stale-cache-packets-and-latency`, `e2e-cache-evictions` | 3 |
| figures | `ggplots/generated/sable_*.pdf` | 6 |

`openflow-ttp-l2l3-acl` exists in Sable but is not plotted; skip it.

## Order

The README at the root of this repository has the exact commands. The steps depend on
each other:

```
system packages, Rust 1.83 + nightly, conda
  └─ clone --recurse-submodules (sable, sable/rulesets, ggplots)
       └─ conda envs "sable" and "ggplots"
            └─ in sable/: datasets ─> circuit code ─> cargo build --release
                 └─ 20 × (make run, make sable-timing-profile) ─> sable/results/
                      └─ in ggplots/: results-e2e ─> the two plot notebooks ─> generated/
```

- Every Sable command runs from `sable/` with the `sable` environment active; every
  notebook runs from `ggplots/` with the `ggplots` environment active.
- `ggplots/results` is a symbolic link to `../sable/results`; it only resolves inside this
  repository (or with the two repositories cloned side by side).
- Datasets and code generation run per pipeline and cover all its patterns, including
  benchmarks; that is fine and takes about a minute for the four pipelines.

## Checks between steps

```sh
ls sable/rulesets/configs                                              # five configs: the submodule is there
ls sable/src/bin/*.rs | wc -l                                          # 49 binaries after code generation
grep -l "Final circuit graph profile after delete" sable/results/sable-*.log | wc -l   # 20 complete runs
grep -l "Time-to-Update" sable/results/timing-*.log | wc -l                            # 20 timing logs
ls ggplots/csv/                                                        # four e2e-sable-* directories
ls ggplots/generated/*.pdf | wc -l                                     # 6 figures
```

`make run` pipes through `tee`, so its exit code hides failures; check the log for the
`Final circuit graph profile after delete` line. Rerun only the experiments that are
missing.

## Times (32-core machine)

| Step | Time |
|---|---|
| conda environments | a few minutes |
| datasets + code for four pipelines | about 1 minute |
| `cargo build --release` | about 3 minutes (first build downloads about 210 MB) |
| 20 runs + timing profiles | about 15 minutes; a run takes seconds, a timing profile 20–55 s |
| three notebooks | under a minute |

## What the numbers represent

- Counts in the logs (rules, updates, evictions, megaflows) are determined by the
  datasets, which are generated from a fixed seed.
- Sable's times are measured on the machine that runs the experiments.
- Iterative revalidation's times come from the committed OVS logs in
  `ggplots/data/ovs/`; nothing in the artifact reruns OVS. The Figure 5b speedups relate
  those fixed OVS times to Sable's times on the current machine.
- `results-e2e` adds random jitter to the forwarding-latency samples, so Figure 5c
  changes slightly between runs.

Describe results in these terms; do not compare them with numbers from other runs or
from the paper in user-facing text.

## Failures

| Symptom | Fix |
|---|---|
| `sable/rulesets/` or `ggplots/` empty | `git submodule update --init --recursive` |
| `ggplots/results` broken | ggplots was cloned outside this repository; run it from here |
| `no bin target named ...` | the circuit for that pair was not generated; run code generation for its pipeline, then build |
| `... sable-<config>-<pattern>.log does not exist` in `results-e2e` | that experiment has not run; run it and its timing profile |
| `Unable to determine R_HOME` | `conda activate ggplots` before running the notebooks |
| other build, dataset or notebook errors | see the skills in `sable/.claude/skills/` and `ggplots/.claude/skills/` |

## Rules

- Never delete `sable/results/*.log`; regenerating the 20 experiments takes about 15
  minutes and the notebooks read them.
- Do not edit files inside `sable/` or `ggplots/` from here; change them in their own
  repositories and move the submodule pointers (see `artifact-submodules`).
- Clear notebook outputs before committing anything in ggplots
  (`jupyter nbconvert --clear-output --inplace <notebook>.ipynb`).
