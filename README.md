# ids-drift-audit

Monitoring a network intrusion detector under drift, using only a few hundred labelled flows.

A network intrusion detector is trained once and then runs for months. Over that time the traffic changes: attackers
use new tools, normal behaviour shifts, or the detector is moved to a different network. The detector can quietly get
much worse without any visible sign, and nobody knows by how much, because live traffic has no labels.

This repository contains the code and the saved results of a monitor that handles this in three steps:
**detect** that something may have changed, **audit** the detector with a small labelled sample to measure how bad it
is, and **decide** whether to wait, recalibrate or retrain.

---

## Contents

1. [The idea in plain words](#the-idea-in-plain-words)
2. [Quick start: check the results in 5 minutes](#quick-start-check-the-results-in-5-minutes)
3. [Full reproduction from the raw data](#full-reproduction-from-the-raw-data)
4. [What the experiments are](#what-the-experiments-are)
5. [What is in this folder](#what-is-in-this-folder)
6. [Settings](#settings)
7. [Tests](#tests)
8. [Troubleshooting](#troubleshooting)
9. [License](#license)

---

## The idea in plain words

The monitor reads the detector's traffic one **window** at a time. A window is a block of 50,000 consecutive flows
(a flow is one network connection, summarised as a row of NetFlow features).

1. **Detect.** Several cheap signals that need no labels are checked on every window: how often the detector is
   unsure (conformal abstention), whether a small classifier can tell this window apart from the training data
   (domain classifier AUC), whether two detectors disagree, and how confident the predictions are. Each signal has a
   threshold set on windows that are known not to have shifted. If a signal fires, the window goes to an audit.
2. **Audit.** An analyst labels a small sample of flows from the window (50 to 1,000, usually about 200). The sample
   is not uniform: flows on which the detector is least certain are more likely to be chosen ("active testing"), and
   each chosen flow is weighted so that the estimate of the detector's macro-F1 stays unbiased. The estimate comes
   with a confidence interval, which includes an allowance for attack classes that the sample never contained.
3. **Decide.** The same audit names the kind of drift: a **new attack class**, a change in **class proportions**
   (prior shift), a change in the **input features** (covariate shift), or a change in **how features map to labels**
   (concept shift). A simple rule then picks one of: wait, recalibrate, retrain. The code counts the labels it spends.

Why labels are needed at all: when the meaning of the traffic changes, no statistic computed from unlabelled traffic
can see it. In the saved results, label-free estimates of the detector's macro-F1 are off by 0.12 to 0.41, while the
audit with about 200 labels is off by 0.01 to 0.08 on average (you can rebuild these tables below).

Several simpler policies are simulated on the same data for comparison: never retrain, retrain on a schedule, retrain
on an alarm, a drift-detection method (DDM), uncertainty sampling, and a conformal method.

---

## Quick start: check the results in 5 minutes

This needs no dataset download and no long computation. The saved outputs of the complete run are in
`results/final/`, and the scripts below rebuild the result tables and figures from them.

    git clone <this repository>
    cd <repository folder>
    python -m venv .venv
    # activate it: .venv\Scripts\activate (Windows)   or   source .venv/bin/activate (Linux / macOS)
    pip install -r requirements.txt

    python -m unittest discover -s tests      # 30 unit tests, about 15 seconds
    python tools/make_tables.py > tables.md   # result tables in markdown (11 tables)
    python tools/make_figures.py              # result figures into figures/ (PDF and PNG)
    python tools/make_fig1.py                 # diagram of the monitor

What you should see:

- The tests end with `OK`.
- `tables.md` has 11 tables. In the table "Mean absolute error of macro-F1 per scenario", the audit column is between
  0.008 and 0.078 and the two label-free columns are between 0.12 and 0.41. The two "Attribution confusion" tables
  report a drift-naming accuracy of 0.975 on `cic_s1a` and 0.789 on `ton_s1c`.
- `figures/` contains four result figures (`F1` to `F4`).

Python 3.13 was used. Other recent 3.x versions may work but were not tested.

---

## Full reproduction from the raw data

### 1. Get the data

Three public NetFlow v3 benchmarks are used: **NF-UNSW-NB15-v3**, **NF-ToN-IoT-v3** and **NF-CSE-CIC-IDS2018-v3**.
They are not included because of their size. Download them from
https://staff.itee.uq.edu.au/marius/NIDS_datasets/ (a browser session is needed) and unpack the three bundles into
`data/raw/` inside this folder, keeping the bundle folder names, so that these three files exist:

    data/raw/unsw_v3/f7546561558c07c5_NFV3DATA-A11964_A11964/data/NF-UNSW-NB15-v3.csv
    data/raw/cic_v3/f78acbaa2afe1595_NFV3DATA-A11964_A11964/data/NF-CICIDS2018-v3.csv
    data/raw/ton_v3/02934b58528a226b_NFV3DATA-A11964_A11964/data/NF-ToN-IoT-v3.csv

To check that a download is intact, compare it against its checksum manifest:

    python tools/check_bag.py <path to the bundle folder>

The data paths inside `configs/*.json` are relative to the `configs/` folder. Change them if you keep the data
somewhere else.

### 2. Check your machine

| | Needed |
|---|---|
| CPU | Many cores help. The full run took about 18 hours on a 16-core / 24-thread CPU. |
| RAM | 32 GB recommended. The CSE-CIC-IDS2018 and ToN-IoT steps need about 10 to 15 GB. |
| Disk | Room for the three raw datasets (several GB each; they have 20 million flows for CSE-CIC-IDS2018 alone) and about 100 MB for results. |
| GPU | Not used. |

### 3. Run everything

    bash scripts/run_all.sh                  # Linux / macOS
    powershell -File scripts\run_all.ps1     # Windows

The script runs the unit tests first and then, in this order:

1. the time split with leakage and shortcut checks (`phase0.py`);
2. controlled shifts, estimation and drift diagnosis (`phase1.py`, `phase2a_attribution.py`);
3. the real streams over time and from one network to another (`phase2b_streams.py`);
4. the policy simulations, 10 seeds and then 10 more seeds for the main policy and periodic retraining
   (`phase2b_policies.py`, `tools/merge_seeds.py`);
5. the statistical checks of the main claims (`analysis_hypotheses.py`).

Results are written to `results/final/` (set the environment variable `DRIFTIDS_RESULTS` to write elsewhere).
In `run_all.sh`, the environment variable `JOBS` sets the number of parallel workers (default 22; lower it on a
smaller machine). All random seeds are fixed, so a rerun on the same software versions should reproduce the saved
numbers closely. Small differences can appear with other library versions or thread counts.

Then rebuild the tables and figures as in the quick start. To use your own results folder, pass it as an argument:
`python tools/make_tables.py <results folder>`.

### 4. Run one piece only

Each step can be run alone. For example, the time split and checks for one dataset:

    python phase0.py screen --config configs/phase0_unsw.json

Every script prints its options with `--help`. `scripts/run_all.sh` shows the exact command line used for each step.

---

## What the experiments are

The detector is LightGBM, trained on an early period (or on another network) and then deployed on later windows. The
scenario names used in `configs/`, `results/` and the tables are:

| Name | What it is |
|---|---|
| `cic_s1a` | Main temporal stream on CSE-CIC-IDS2018. Trained on 14-15 Feb 2018 (benign, brute force, two DoS tools), deployed on 16 Feb to 2 Mar. New attack tools appear over time. |
| `cic_s1b_ddos` | CSE-CIC-IDS2018, trained on 14-20 Feb, deployed on 21 Feb only (DDoS tools not seen in training). |
| `cic_s1b_infil` | CSE-CIC-IDS2018, trained on 14-28 Feb, deployed on 1 Mar (the Infiltration attack). Infiltration windows are excluded from most tables. |
| `ton_s1c` | ToN-IoT. Trained on the first capture session (benign and scanning), deployed on the rest (349 windows, eight new attack types). |
| `unsw` | UNSW-NB15. Used as the development dataset and as the source network in cross-network pairs. |
| `unsw_to_cic_s1a`, `unsw_to_ton_s1c`, `cic_s1a_to_ton_s1c`, `ton_s1c_to_cic_s1a` | Cross-network pairs: train on the first network, deploy on the second. |

Controlled shifts (`phase1.py`, `phase2a_attribution.py`) take real windows and alter them in a known way (new class,
prior, covariate or concept shift) so that the true answer is known. In the tables, `S1` means real streams over time,
`S2` cross-network pairs and `S3` controlled shifts. `T2`, `T4a` and so on are table labels used by
`tools/make_tables.py`.

---

## What is in this folder

| Path | What it is |
|---|---|
| `driftids/` | The library: data loading, metrics, audit designs and estimators (`audit.py`), label-free estimators, controlled shifts, alarms, drift diagnosis (`attribution.py`), detectors, policies. |
| `phase0.py` | Describes the data, makes the time split, runs leakage and shortcut-feature checks, and checks that drift exists. |
| `phase1.py` | Controlled shifts: compares audit designs and label-free estimators. |
| `phase2a_attribution.py` | Controlled shifts: tests the drift diagnosis. |
| `phase2b_streams.py` | Real streams (over time, and from one network to another): audits, label-free estimates, alarms. |
| `phase2a_policies.py`, `phase2b_policies.py` | Simulate the monitoring policies over a stream and count the labels used. |
| `analysis_hypotheses.py` | Statistical checks of the main claims from the saved outputs. |
| `configs/` | One configuration per dataset or scenario (source period, windows, splits). |
| `tools/` | Result tables and figures, seed merging, dataset checksum check. |
| `scripts/` | `run_all.sh` and `run_all.ps1` run the complete experiment in order. |
| `results/final/` | Saved outputs of the complete run: per-window results, audits, policy traces, analysis. |
| `figures/` | Result figures (PDF and PNG). |
| `tests/` | Unit tests. |

---

## Settings

The defaults are: posterior confidence intervals with the unseen-class allowance (`DRIFTIDS_INTERVAL=posterior3`),
the drift-diagnosis rule `diagnose_drift`, and error-driven retraining with tolerance 0.01 (`DRIFTIDS_ERR_TOL`).
Other interval methods for comparison are `posterior2` (without the unseen-class allowance) and `bootstrap`.
`DRIFTIDS_THREADS` sets the threads per detector and `--jobs` sets the number of parallel workers.

## Tests

    python -m unittest discover -s tests

## Troubleshooting

- **`UnicodeEncodeError` when printing tables on Windows.** Use the current `tools/make_tables.py`, which switches
  the output to UTF-8. If you still see it, set `PYTHONIOENCODING=utf-8`.
- **Out of memory.** Lower `JOBS` (and `--jobs`) and run the CSE-CIC-IDS2018 and ToN-IoT steps one at a time.
- **A config cannot find the CSV.** Check the folder names under `data/raw/` and the relative paths in `configs/`.
- **Numbers differ slightly from the saved results.** Different library versions or thread counts can change
  results slightly. The conclusions and the size of the effects should be unchanged.

## License

MIT. See `LICENSE`.
