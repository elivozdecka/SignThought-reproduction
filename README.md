# SignThought Reproduction and Low-Resource Experiments

This repository contains the experimental configurations, training manifests, and scripts used for reproducing the SignThought model and conducting low-resource experiments for the master's thesis *Evaluating Gloss-Free Sign Language Translation under Simulated Low-Resource Conditions*.

The experiments use the PHOENIX14T dataset.

## Original implementation

The original SignThought implementation is available at:

[https://github.com/fletcherjiang/SignThought](https://github.com/fletcherjiang/SignThought)

The reproduction is based on the following version of the original repository:

- **Commit:** `f9ce7d175308e8c736df53dd29493503239738ea`

## Repository contents

- `configs/`: configuration files for the full-resource baseline and 27 low-resource experiments.
- `scripts/`: scripts for generating training manifests and running the low-resource experiment queue.
- `experiment_results/low_resource_subsets/`: training manifests and metadata for three random seeds.
- `patches/`: source-code modifications required for the experiments.&#x20;

Model checkpoints, datasets, training logs, and other large experiment outputs are not included.

## Setup

The reproduction requires the original SignThought repository and the modifications provided in this repository.

### 1. Clone the original implementation

Clone the original SignThought repository:

```bash
git clone https://github.com/fletcherjiang/SignThought.git
cd SignThought
```

### 2. Check out the specific version

The reproduction is based on commit `f9ce7d175308e8c736df53dd29493503239738ea`. Check out this exact version:

```bash
git checkout f9ce7d175308e8c736df53dd29493503239738ea
```

### 3. Apply the reproduction patch

Download or copy `patches/signthought-reproduction.patch` from this repository into the root directory of the cloned SignThought repository.

Apply the patch:

```bash
git apply signthought-reproduction.patch
```

### 4. Copy the experiment configurations and scripts

Copy the `configs/`, `scripts/`, and `experiment_results/low_resource_subsets/` directories from this repository into the root directory of the cloned SignThought repository, preserving their directory structure.

The resulting project should contain the original implementation with the reproduction modifications, experiment configurations, training scripts, and training manifests.

### 5. Configure the dataset path

Make sure the PHOENIX14T dataset is available in the directory structure described in the Dataset section below.

Set the `SIGNTHOUGHT_DATA_DIR` environment variable to the directory containing `PHOENIX2014T`.



## Dataset

The experiments require the PHOENIX14T dataset, arranged as follows:

```
SignThought-data/
└── PHOENIX2014T/
    ├── train/
    ├── dev/
    └── test/
```

Set `SIGNTHOUGHT_DATA_DIR` to the directory containing `PHOENIX2014T`:

```
export SIGNTHOUGHT_DATA_DIR=/path/to/SignThought-data
```

## Running experiments

The full-resource baseline can be run with:

```
python -u -m main.training configs/sign_phoenix_reproduction_500.yaml --gpu_id 0
```

The 27 low-resource experiments can be run using:

```
bash scripts/run_low_resource_queue.sh
```

The queue uses GPU ID 0 by default. Training logs are written to `logs/`, and experiment outputs are written to `experiment_results/low_resource_runs/`.

The queue stops if an output directory already exists and does not automatically resume interrupted experiments.

