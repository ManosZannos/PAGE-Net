# PAGE-Net

PAGE-Net (Past-Agreement Gated Experience Network) predicts the next 10 min of a vessel's trajectory from the previous 10 min of AIS reports. It retrieves trajectories of vessels that passed the same location at a similar course and speed, and a gate weights them by how well their past matches the observed track. Windows without such trajectories fall back to a context model (Φ3) that uses land and traffic-habit features. The network is trained once and moved to a new region by replacing its memory.

## Requirements

Tested with Python 3.10 on an NVIDIA RTX 4090.

```bash
pip install torch==2.7.1+cu118 --index-url https://download.pytorch.org/whl/cu118
pip install -r requirements.txt
```

`torch` is installed first and separately so that the CUDA build is not replaced by a CPU build from PyPI.

## Data

| Data | Source | Expected location |
|---|---|---|
| AIS, US coast, March and December 2025 | Marine Cadastre daily files (https://hub.marinecadastre.gov/pages/vesseltraffic) | `data/<YYYY_MM>/` |
| Land polygons and waterfront structures | OpenStreetMap land polygons (osmdata) and Geofabrik `.pbf` extracts | `data/osm/<YYYY-MM-DD>/` |
| EnvShip Track A | EnvShip benchmark (Ma et al., 2026): code at https://github.com/mark000071/Envship_Framework_vessel_traj_pred, data at https://huggingface.co/datasets/mark000071/envship_v2_datasets | `data/envship/` |

Data, processed builds, checkpoints and reports are not part of this repository.

## Pipeline

All stages are run per region. Each stage writes its outputs and a metadata file (configuration, versions, commit, funnel) into the build folder `dataset/<region>_<YYYY-MM>_<config-hash>/`.

### 1. Preprocessing

| Step | Script | What it does |
|---|---|---|
| A | `preprocess_noaa.py` | Cleaning and resampling to a 1 min grid |
| B | `stageB_manifests.py` | Window index, strata and vessel-disjoint splits (manifests) |
| C | `stageC_shore.py` | Coastline features (distance to shore and waterfront, land check) |
| D | `stageD_field.py` | Polar land and traffic-habit context around the vessel |
| F | `stageF_memory.py` | Memory index: neighbors of every window in the training split |
| F (rel) | `stageF_rel.py` | Relative neighbor positions, needed only by the Frenet variant |

All cleaning and resampling rules of step A are documented in [PREPROCESSING.md](PREPROCESSING.md).

Example for Southern California:

```bash
python preprocess_noaa.py --raw_dir data/2025_03 --month 2025-03 --region socal
python stageB_manifests.py dataset/socal_2025-03_<hash> --manifests vessel
python stageC_shore.py dataset/socal_2025-03_<hash> --osm_dir data/osm/<YYYY-MM-DD> --workers 8
python stageD_field.py dataset/socal_2025-03_<hash> --osm_dir data/osm/<YYYY-MM-DD>
python stageF_memory.py dataset/socal_2025-03_<hash>
```

Transfer regions are built the same way, with three differences. `stageB_manifests.py` takes `--manifests vessel alltest --ref_manifest dataset/socal_2025-03_<hash>/stageB/manifest_vessel.json`, so that the difficulty thresholds are those of Southern California and vessels seen in its training split are marked. `stageD_field.py` takes `--out_name stageD_hab`, so that the habit map is built from the region's own training split; evaluation reads it with `--eval_field_dir stageD_hab` in `phase3.py` and `--field_dir stageD_hab` in `phase5_final.py`. The memory (`stageF_memory.py`) is built from the region's own training split. Each script's docstring lists its options.

### 2. Models

| Model | Script |
|---|---|
| Constant velocity (CV), LSTM | `baselines.py` |
| M0 (TCN residual on CV) and Φ3 (M0 with land and habit context) | `phase3.py` |
| Memory model with the past-agreement gate | `phase5_agree.py` (built on `phase5.py`) |
| Frenet variant | `phase5_frenet.py` |
| Fine-tuning baseline | `phase5_finetune.py` |

```bash
python phase3.py --train_build dataset/socal_2025-03_<hash> --seed 0                              # M0
python phase3.py --train_build dataset/socal_2025-03_<hash> --channels land,habit --seed 0        # Φ3
python phase5_agree.py --train_build dataset/socal_2025-03_<hash> --seed 0                        # memory model
```

Training evaluates on validation only. Test sets are evaluated in a separate step with `--load_model`, and the architecture is read from the checkpoint.

### 3. Evaluation

| Experiment | Script |
|---|---|
| Test results in the US regions (PAGE-Net = memory model on windows with neighbors, Φ3 elsewhere) | `phase5_final.py` |
| Results by stratum | `paper_strata.py` |
| Training on Houston | `paper_houston.py` |
| EnvShip Track A | `envship_inspect.py`, `envship_run.py` |
| Memory without training (kNN), neighbor aggregation | `phase5_ceiling.py`, `phase5_aggregate.py` |
| Min-of-K error | `multimodal.py` |
| Inference time | `time_inference.py` |
| Error analysis on validation | `diag_errors.py` |

### 4. Tables and figures

```bash
python paper_tables.py      # tables
python paper_figures.py     # figures
python paper_map.py         # study regions and memory density
python paper_examples.py --agree_model <checkpoint>   # example predictions
```

Every number in the tables and figures is read from the result files. The only exceptions are the published EnvShip results, which are entered with their source.

## Notes

- All splits are vessel-disjoint. All model choices were made on validation data, and each test set was evaluated once.
- Results are reported as the mean over seeds (3 in the US regions, 5 on EnvShip), and models are compared with the paired per-seed difference and a 95% vessel bootstrap CI.
- Comments and docstrings are partly in Greek. References to `spec §…` point to the internal protocol document, which is not included.
