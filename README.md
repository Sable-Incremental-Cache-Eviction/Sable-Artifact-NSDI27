# Sable Artifact for NSDI '27

This repository is the artifact for the NSDI '27 paper on Sable. It brings together, as git submodules, the code and data needed to reproduce the paper's end-to-end evaluation:

- Sable: https://github.com/Sable-Incremental-Cache-Eviction/sable (at `sable/`)
- Rulesets and pipeline configurations: https://github.com/Sable-Incremental-Cache-Eviction/rulesets (a submodule of Sable, at `sable/rulesets/`)
- Plotting notebooks: https://github.com/Sable-Incremental-Cache-Eviction/ggplots (at `ggplots/`)

The artifact evaluation covers the end-to-end experiments: Sable runs 20 experiments (four OpenFlow pipelines, five update scenarios each), and the ggplots notebooks turn their logs into the end-to-end figures. Everything runs on a single Linux machine.

# Tested environment

We ran and verified the artifact evaluation on this machine; the times given below come from it.

| | |
|---|---|
| Machine | KVM virtual machine |
| CPU | Intel Xeon Gold 6530, 32 vCPUs (2 sockets × 16 cores) |
| Memory | 128 GB |
| Disk | 491 GB |
| OS | Ubuntu 22.04.5 LTS, Linux 5.15 |
| Toolchain | Rust 1.83.0, GCC 11.4.0, conda with Python 3.10 |

# Setup

The experiments need one Linux machine (x86_64); the [tested environment](#tested-environment) above is one example. You need about 5 GB of disk space, network access for the first build (cargo downloads about 210 MB) and for creating the conda environments, and `sudo` for the system packages.

## 1. System packages

```sh
sudo apt-get update
sudo apt-get install -y build-essential pkg-config git curl
```

## 2. Rust

Sable builds with Rust 1.83.0, which `sable/rust-toolchain.toml` selects automatically, and needs a nightly toolchain with `rustfmt` to format the code it generates:

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
source "$HOME/.cargo/env"
rustup toolchain install 1.83.0 --profile minimal
rustup toolchain install nightly --profile minimal --component rustfmt
```

## 3. Conda

If you do not have conda, install [Miniforge](https://github.com/conda-forge/miniforge), which uses the conda-forge channel only:

```sh
curl -fsSL -o /tmp/miniforge.sh \
  "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
bash /tmp/miniforge.sh -b -p "$HOME/miniforge3"
source "$HOME/miniforge3/etc/profile.d/conda.sh"
```

With Miniconda or Anaconda instead, conda may refuse to create environments until you accept Anaconda's Terms of Service (`CondaToSNonInteractiveError`). All packages here come from conda-forge, so either accept those terms (`conda tos accept`) or use Miniforge.

## 4. Clone the artifact and create the environments

Clone with `--recurse-submodules`: it fetches Sable, ggplots and Sable's own `rulesets` submodule.

```sh
git clone --recurse-submodules https://github.com/Sable-Incremental-Cache-Eviction/Sable-Artifact-NSDI27.git
cd Sable-Artifact-NSDI27
```

If you cloned without it, run `git submodule update --init --recursive`.

Sable and ggplots each have their own conda environment:

```sh
conda env create -f sable/environment.yml      # "sable": the dataset and code generators
conda env create -f ggplots/environment.yml    # "ggplots": Python, R and rpy2 for the notebooks
```

Check that everything is in place:

```sh
ls sable/rulesets/configs        # five pipeline configurations
ls -l ggplots/results            # results -> ../sable/results
(cd sable && cargo --version)    # cargo 1.83.0
```

# Usage

## Run the end-to-end evaluation

This takes about 20 minutes. In every new terminal, first run `source "$HOME/miniforge3/etc/profile.d/conda.sh"` (or your conda installation) and `source "$HOME/.cargo/env"`.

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

The datasets go to `sable/rulesets/updates/` and `sable/rulesets/generated/`, the generated code to `sable/src/circuits/` and `sable/src/bin/`. The first build downloads Feldera's DBSP and about 440 crates.

### 2. Run the 20 experiments

Each experiment is a run, which writes `results/sable-<config>-<pattern>.log`, and a timing profile, which reads the run's profiles and writes `results/timing-<config>-<pattern>.log`:

```sh
for config in cord-ofdpa pisces-l2l3-acl ovn-logical-switch antrea-ovs; do
  for pattern in security pruning recovery elasticity telemetry; do
    make run config=$config update_pattern=$pattern
    make sable-timing-profile config=$config update_pattern=$pattern
  done
done
```

A run takes a few seconds and a timing profile 20 to 55 seconds. Check that all 20 runs finished:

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

`results-e2e` parses the logs into `ggplots/csv/`; the other two notebooks draw the figures into `ggplots/generated/`:

| PDF | What it shows |
|---|---|
| `sable_speedup.pdf` | TTE speedup of brute-force recomputation and Sable over iterative revalidation, per pipeline and update scenario |
| `sable_stale_cache.pdf` | packets processed with stale cache entries during an update, for iterative revalidation, brute force and Sable |
| `sable_forwarding_latency.pdf` | end-to-end forwarding latency |
| `sable_stale_cache_and_speedup.pdf`, `sable_stale_cache_and_speedup_and_latency.pdf` | the figures above combined |
| `sable_cache_evictions.pdf` | cache entries each update scenario evicts |

The iterative-revalidation baseline comes from OVS logs that were measured once on separate hardware and are committed in `ggplots/data/ovs/`; the artifact does not rerun OVS.

### What to expect

The counts in the logs (rules, updates, evictions, megaflows) depend only on the datasets, which are generated deterministically, so they are the same on every machine. Times depend on the hardware: Sable's absolute times, and therefore the speedups, differ from the paper's, while the relative order of Sable, brute force and iterative revalidation should hold. The forwarding-latency figure adds random jitter to its samples, so it changes slightly between runs.

## Run one experiment for one pipeline

Pick a pipeline (`cord-ofdpa`, `pisces-l2l3-acl`, `ovn-logical-switch`, `antrea-ovs`) and an update scenario (`security`, `pruning`, `recovery`, `elasticity`, `telemetry`), then, from `sable/` with the `sable` environment active:

```sh
make generate-pipebench-updates-for-sable config=pisces-l2l3-acl
make generate-pipebench-pipeline-for-sable config=pisces-l2l3-acl
make sable-generate-code config=pisces-l2l3-acl update_pattern=security
make run config=pisces-l2l3-acl update_pattern=security
make sable-timing-profile config=pisces-l2l3-acl update_pattern=security
```

`results/timing-pisces-l2l3-acl-security.log` ends with the time to update (TTU) for insertions and deletions, for the full circuit and with early evictions.

## Run all experiments (optional)

The paper's microbenchmarks are outside the artifact evaluation. To run them, follow the [Sable README](https://github.com/Sable-Incremental-Cache-Eviction/sable#readme) (steps 6 and 7 run every experiment) and then the [ggplots README](https://github.com/Sable-Incremental-Cache-Eviction/ggplots#readme) for the remaining notebooks.

# Repository layout

```
sable/                Sable (submodule)
  rulesets/           rulesets, traffic traces and pipeline configurations (submodule of Sable)
  results/            the experiment logs
ggplots/              plotting notebooks (submodule)
  results -> ../sable/results
  data/               committed inputs: OVS baseline logs, CAIDA packet sizes
  generated/          the figures
```

# Contact Us

- [Annus Zulfiqar](https://annuszulfiqar2021.github.io/)
- [Ben Pfaff](https://www.linkedin.com/in/ben-pfaff-414a262bb/)
- [Gianni Antichi](https://www.linkedin.com/in/gianniantichi/)
- [Muhammad Shahbaz](https://mshahbaz.gitlab.io/)

# License

Licensed under the [Apache License, Version 2.0](LICENSE).
