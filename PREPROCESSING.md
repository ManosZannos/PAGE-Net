# Preprocessing of the NOAA AIS data (stage A)

This file documents every rule of the cleaning and resampling stage, `preprocess_noaa.py` (configuration version
`stageA-v3.7`). The paper (Section 4.2) gives a summary; the values below are the defaults of `DEFAULT_CONFIG` and can
be changed with `--config`. Each build writes its configuration, the commit, the library versions, the SHA-256 of
inputs and outputs, and a funnel of all removals to `build_meta.json`; the funnel closes (raw rows = kept reports +
all removals).

```bash
python preprocess_noaa.py --raw_dir data/2025_03 --month 2025-03 --region socal
```

## Input

- Marine Cadastre daily files `ais-YYYY-MM-DD.csv.zst`. Columns are read by name (`mmsi`, `base_date_time`,
  `latitude`, `longitude`, `sog`, `cog`, `heading`, `vessel_type`, `status`, `transceiver`), never by position.
- All days of the month are concatenated before any per-vessel step, so that no track is split at midnight UTC.
- Regions are 5° × 5° boxes (`REGIONS`). Reports are kept within the box extended by a 10 km margin
  (`margin_km`; latitude ± 10 km / R, longitude ± 10 km / (R cos lat)), so that vessels near the border keep their
  neighbors; only grid points inside the box are marked as prediction targets (`IN_CORE`).

## Cleaning

| Rule | What it does | Parameter | Code |
|---|---|---|---|
| Position and time | Remove reports with a missing time or a latitude/longitude outside the valid range | — | `run_stage_a` |
| MMSI | Keep only nine-digit MMSIs with Maritime Identification Digits 201–775 (ship stations), excluding placeholders of the form MID + 000000 | — | `valid_mmsi` |
| Sentinels | Set heading ≥ 360°, COG ≥ 360°, and SOG ≥ 102.2 kn (and negative values) to missing; the report is kept | — | `run_stage_a` |
| Implausible SOG | Set SOG above 55 kn to missing; the report is kept | `speed_caps_kn.global` | `run_stage_a` |
| Duplicates | Of reports with the same MMSI and timestamp, keep the most complete (most non-missing SOG, COG, heading), with a deterministic tie-break | — | `run_stage_a` |
| Vessel type and transceiver | Per MMSI, the most frequent value of the month | — | `vessel_category`, `_mode` |

### Spike removal

A report *i* with neighbors *i* − 1 and *i* + 1 is a candidate only when both intervals are at most 10 min. The speed
threshold of a pair of reports is

thr = min(max(27 kn, 1.5 × SOG + 5 kn), 55 kn + 5 kn),

where SOG is the larger reported value at the two ends (27 kn when both are missing). A reported SOG can only raise
the threshold, so an erroneously low SOG does not cut a track.

1. **Speed criterion.** The implied speeds *i* − 1 → *i* and *i* → *i* + 1 both exceed their thresholds, while the
   jump *i* − 1 → *i* + 1 does not.
2. **Deviation criterion.** Report *i* lies more than max(150 m, 0.25 × SOG × Δt) from the position predicted at its
   time from *i* − 1 and *i* + 1, where SOG is the mean reported speed of the two neighbors and Δt the time between
   them. The prediction is kinematic Hermite when both neighbors have SOG ≥ 3 kn and a COG, otherwise constant speed
   along the chord. The criterion applies only when both neighbors have a valid COG within 30° of the chord bearing and
   the jump *i* − 1 → *i* + 1 is plausible.

Candidates are removed in order of how far they exceed their threshold, never two adjacent ones in the same pass, for
up to 10 passes. At most two consecutive reports are removed; a third consecutive spike is kept and the track is cut
before it instead.

| Parameter | Value |
|---|---|
| `despike.fallback_kn` | 27 kn |
| `despike.factor`, `despike.margin_kn` | 1.5, 5 kn |
| `despike.chord_min_m`, `despike.chord_k` | 150 m, 0.25 |
| `despike.cog_agree_deg` | 30° |
| `despike.max_consecutive`, `despike.max_passes` | 2, 10 |

Code: `despike_vessel`, `_pair_threshold`.

## Segmentation

- A track is cut at gaps longer than 10 min (`seg_gap_s`), at any remaining jump whose implied speed exceeds the pair
  threshold above, and before a spike kept by the limit on consecutive removals.
- Segments shorter than 5 min (`min_segment_s`) are removed.
- After a cut, the next segment starts at least one empty grid minute later.

Code: `segment_vessel`, `run_stage_a`.

## Resampling to a 1 min grid

Grid points are whole UTC minutes within each segment (`grid_s` = 60 s).

| Quantity | Rule | Parameter |
|---|---|---|
| Gaps | No grid point is placed in an interval between reports longer than 180 s | `bridge_max_s` |
| Position | Kinematic Hermite interpolation, with end velocities from the SOG and COG of the two surrounding reports | `interp_method` |
| Position, fallback | Linear interpolation when either report lacks SOG or COG or has SOG below 3 kn, and for every report interval in which the Hermite curve would make a one-minute step faster than the spike threshold | `hermite_min_sog_kn` |
| SOG | Linear when both reports have SOG and differ by at most 5 kn; otherwise the nearest report | `sog_interp_max_diff_kn` |
| COG | Circular interpolation of the valid values; a COG is invalid when missing or when the SOG of its report is below 0.5 kn | `cog_valid_min_sog_kn` |
| Heading | Circular interpolation when both reports have a heading, otherwise the available one; where still missing, the valid COG; otherwise the last earlier value (forward fill only) | — |

Code: `resample_segment`, `_hermite_guard`.

## Causal information per grid point

Each grid point stores the reports it depends on, so that model inputs can be restricted to what is known at the end
of the observation window:

| Column | Meaning |
|---|---|
| `R_AFTER_S` | Seconds from the grid point to the later report used in its interpolation (0 on a report). A grid point is available at time T only if t + `R_AFTER_S` ≤ T. |
| `P_AGE_S`, `P_LAT`, `P_LON`, `P_SOG`, `P_COG` | Age and raw values of the last report at or before the grid point |
| `INTERP_SPAN` | Length of the report interval (`P_AGE_S` + `R_AFTER_S`) |

## Flags (no rows removed)

| Column | Meaning | Parameter |
|---|---|---|
| `GAP_IMP` | Interpolated across more than 120 s | `gap_imp_flag_s` |
| `STATIONARY` | Speed below 0.5 kn | `stationary_sog_kn` |
| `COG_VALID` | COG valid at the grid point | `cog_valid_min_sog_kn` |
| `QC_SOG` | Reported SOG (≥ 3 kn) differs by more than 20% from the speed of the positions | `qc_sog_rel`, `qc_sog_min_kn` |
| `QC_COG` | Valid COG differs by more than 30° from the bearing of the positions | `qc_cog_max_deg` |
| `MMSI_QC` | Vessel with at least 50 reports, more than 5% of which were removed as spikes or caused cuts | `mmsi_qc_max_anomaly_frac`, `mmsi_qc_min_reports` |

## Output

`dataset/<region>_<YYYY-MM>_<config-hash>/day_YYYY-MM-DD.parquet` (one file per day) and `build_meta.json`. The
configuration hash changes with any parameter, so builds with different settings never overwrite each other.
