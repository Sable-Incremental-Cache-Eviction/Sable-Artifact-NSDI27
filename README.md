<p align="center">
  <img src="assets/sable-delta-logo.png" alt="Sable: Incremental Cache Eviction" width="360"/>
</p>

# Sable Artifact for NSDI '27

This repository contains the artifact for the NSDI '27 paper on Sable. It includes three repositories as git submodules:

- [sable](https://github.com/Sable-Incremental-Cache-Eviction/sable) (`sable/`): the Sable implementation.
- [rulesets](https://github.com/Sable-Incremental-Cache-Eviction/rulesets) (`sable/rulesets/`): the Openflow rulesets, traffic traces and pipeline configurations, included as a submodule of Sable.
- [ggplots](https://github.com/Sable-Incremental-Cache-Eviction/ggplots) (`ggplots/`): the notebooks that plot the paper's figures.

The artifact reproduces the paper's end-to-end evaluation: 20 Sable experiments, four Openflow pipelines with five update patterns each, and the notebooks that plot the end-to-end figures from their logs.

# Tested environment

We verified all experiments on the following machine and report the corresponding runtimes below.

| Component | Specification |
|---|---|
| CPU | Intel Xeon Gold 6530 @ 2.1 GHz, 32 CPU cores (2 sockets × 16 cores) |
| Memory | 128 GB |
| OS | Ubuntu 22.04.5 LTS, Linux 5.15 |
| Toolchain | Rust 1.83.0, GCC 11.4.0, conda with Python 3.10 |

# Setup

The experiments require a single x86-64 Linux machine with:

- At least 10 GB of free disk space.
- Internet access to download Cargo dependencies (~470 MB) and create conda environments.
- `sudo` access to install system packages.

## 1. System packages

```sh
sudo apt-get update
sudo apt-get install -y build-essential pkg-config git curl
```

## 2. Rust

Sable builds with Rust 1.83.0, which `sable/rust-toolchain.toml` selects automatically. The code generator also needs a nightly toolchain with `rustfmt`.

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
source "$HOME/.cargo/env"
rustup toolchain install 1.83.0 --profile minimal
rustup toolchain install nightly --profile minimal --component rustfmt
```

## 3. Conda

Install [Miniforge](https://github.com/conda-forge/miniforge) if conda is not already installed:

```sh
curl -fsSL -o /tmp/miniforge.sh \
  "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
bash /tmp/miniforge.sh -b -p "$HOME/miniforge3"
source "$HOME/miniforge3/etc/profile.d/conda.sh"
```

Miniconda and Anaconda also work, but recent versions may refuse to create environments until you accept Anaconda's Terms of Service (`CondaToSNonInteractiveError`). All packages come from conda-forge, so either run `conda tos accept` or use Miniforge.

## 4. Clone the artifact and create the environments

`--recurse-submodules` fetches Sable, ggplots and Sable's `rulesets` submodule:

```sh
git clone --recurse-submodules https://github.com/Sable-Incremental-Cache-Eviction/Sable-Artifact-NSDI27.git
cd Sable-Artifact-NSDI27
```

For an existing clone, run `git submodule update --init --recursive`.

Create the conda environments for Sable and ggplots:

```sh
conda env create -f sable/environment.yml      # "sable": the dataset and code generators
conda env create -f ggplots/environment.yml    # "ggplots": Python, R and rpy2 for the notebooks
```

Verify the setup:

```sh
ls sable/rulesets/configs        # five pipeline configurations
ls -l ggplots/results            # results -> ../sable/results
(cd sable && cargo --version)    # cargo 1.83.0
```

# Usage

## Run the end-to-end evaluation

The evaluation takes about 20 minutes and writes the final figures, as PDFs, to `Sable-Artifact-NSDI27/ggplots/generated/`. Start every new terminal with `source "$HOME/miniforge3/etc/profile.d/conda.sh"` (or the equivalent for your conda installation) and `source "$HOME/.cargo/env"`.

### 1. Generate the datasets and circuits, and build Sable

```sh
cd sable
conda activate sable

for config in cord-ofdpa pisces-l2l3-acl ovn-logical-switch antrea-ovs; do
  make generate-pipebench-updates-for-sable config=$config      # update and base rulesets
  make generate-pipebench-pipeline-for-sable config=$config     # per-table CSVs and traffic
  make sable-generate-code-full-configuration config=$config    # one Rust circuit per update pattern
done

cargo build --release
```

The datasets go to `sable/rulesets/updates/` and `sable/rulesets/generated/`, and the generated code to `sable/src/circuits/` and `sable/src/bin/`. The first build also downloads Feldera's DBSP and about 370 crates from crates.io.

### 2. Run the 20 experiments

Each experiment has two steps. `make run` executes the experiment and writes `results/sable-<config>-<pattern>.log`. `make sable-timing-profile` extracts the timings from the run's profiles into `results/timing-<config>-<pattern>.log`.

```sh
for config in cord-ofdpa pisces-l2l3-acl ovn-logical-switch antrea-ovs; do
  for pattern in security pruning recovery elasticity telemetry; do
    make run config=$config update_pattern=$pattern
    make sable-timing-profile config=$config update_pattern=$pattern
  done
done
```

Each run takes a few seconds and each timing profile 20–55 seconds. Verify that all 20 experiments completed:

```sh
grep -l "Final circuit graph profile after delete" results/sable-*.log | wc -l    # 20
grep -l "Time-to-Update" results/timing-*.log | wc -l                             # 20
```

### 3. Generate the figures

```sh
cd ../ggplots
conda activate ggplots

for nb in results-e2e e2e-speedup-and-stale-cache-packets-and-latency e2e-cache-evictions; do
  jupyter nbconvert --to notebook --execute --inplace \
    --ExecutePreprocessor.timeout=1800 --ExecutePreprocessor.kernel_name=python3 $nb.ipynb
done
```

`results-e2e` parses the logs into `ggplots/csv/`, and the other two notebooks plot the paper's end-to-end figures from those CSVs.

The final PDFs are in `Sable-Artifact-NSDI27/ggplots/generated/`:

| Paper figure | PDF | Contents |
|---|---|---|
| Figure 4 | `sable_cache_evictions.pdf` | cache entries evicted by each update pattern |
| Figure 5 a,b,c | `sable_stale_cache_and_speedup_and_latency.pdf` | (a) packets processed with stale cache entries at 100 Gbps; (b) TTE speedup of brute-force recomputation and Sable over iterative revalidation; (c) per-packet forwarding latency. Each panel compares iterative revalidation, brute force and Sable across the four pipelines and five update patterns. |

### Interpreting the results

- The counts in the logs (rules, updates, evictions and megaflows) are determined by the datasets, which are generated from a fixed seed.
- Sable's times are measured on the machine that runs the experiments. Iterative revalidation's times come from the OVS logs included in `ggplots/data/ovs/`; they do not need to be repeated, so the artifact uses them directly instead of rerunning OVS. The speedups in Figure 5b relate these OVS times to Sable's times.
- Figure 5c adds random jitter to its latency samples, so it varies slightly between runs.

## Run a single experiment

Pick a pipeline (`cord-ofdpa`, `pisces-l2l3-acl`, `ovn-logical-switch` or `antrea-ovs`) and an update pattern (`security`, `pruning`, `recovery`, `elasticity` or `telemetry`). From `sable/`, with the `sable` environment active:

```sh
make generate-pipebench-updates-for-sable config=pisces-l2l3-acl
make generate-pipebench-pipeline-for-sable config=pisces-l2l3-acl
make sable-generate-code config=pisces-l2l3-acl update_pattern=security
make run config=pisces-l2l3-acl update_pattern=security
make sable-timing-profile config=pisces-l2l3-acl update_pattern=security
```

`results/timing-pisces-l2l3-acl-security.log` ends with the time to update (TTU) of insertions and deletions, for the full circuit and with early evictions.

## Run all experiments (optional)

The paper's microbenchmarks are outside the scope of the artifact evaluation. To run them, follow steps 6 and 7 of the [Sable README](https://github.com/Sable-Incremental-Cache-Eviction/sable#readme), then the [ggplots README](https://github.com/Sable-Incremental-Cache-Eviction/ggplots#readme) for the remaining notebooks.

# Repository layout

```
Sable-Artifact-NSDI27/
├── sable/                          # Submodule: the Sable implementation
│   ├── rulesets/                   # Submodule: rulesets, traffic and pipeline configurations
│   └── results/                    # Run and timing logs, written by the experiments
├── ggplots/                        # Submodule: plotting notebooks
│   ├── results -> ../sable/results
│   ├── data/                       # Committed inputs: OVS baseline logs, CAIDA packet sizes
│   └── generated/                  # The final figures (PDFs)
├── assets/                         # Logo
├── .claude/                        # Agent skills (.agents/ links here)
└── README.md, CLAUDE.md, LICENSE
```

# Reference

Please cite this paper when using Sable:

```bibtex
@inproceedings{zulfiqar2027sable,
    title = {{Incremental Cache Eviction for Modern vSwitches}},
    author = {Zulfiqar, Annus and Pfaff, Ben and Antichi, Gianni and Shahbaz, Muhammad},
    booktitle = {USENIX NSDI},
    year = {2027},
}
```

# Contact Us

- [Annus Zulfiqar](https://annuszulfiqar2021.github.io/)
- [Ben Pfaff](https://www.linkedin.com/in/ben-pfaff-414a262bb/)
- [Gianni Antichi](https://www.linkedin.com/in/gianniantichi/)
- [Muhammad Shahbaz](https://mshahbaz.gitlab.io/)

# License

Licensed under the [Apache License, Version 2.0](LICENSE).
