# Code and data for review: dust-onset forecasting at Saudi airports

This repository gives reviewers access to the code and outputs of the manuscript *Wind-informed hourly forecasting of dust-episode onsets at Saudi airports with gradient boosting and an observation-driven hazard model* (A. T. Zaidi, Qassim University).

The material is in three encrypted archives (AES-256, file names encrypted), all opened with the same password, which is given in the cover letter sent to the journal for the editor and the reviewers. Extract them into the same folder: they fill one directory tree, `dust-onset-forecasting-saudi/`. The code will be released openly, without a password, when the paper is accepted.

| Archive | Content | Size | SHA-256 |
|---|---|---|---|
| `dust-onset-forecasting-saudi_review.7z` | Code, text outputs, tests, protocols and guides | 2.0 MB | `f8d527e561a1ebaa21afc06b3e3be987d8172f859e55ab4ca6562d82ffa5c374` |
| `dust-onset-forecasting-saudi_review_cache.7z` | Cached arrays and results of the exploratory reimplementation (`exploratory/cache/`) | 88 MB | `0fb085677f7ff75892dee9fe954c8fed10515fbb5e6061da0da600dd445054ba` |
| `dust-onset-forecasting-saudi_review_forecasts.7z` | Observation-level forecasts of every exploratory model for 2021-2026 (`exploratory/results/predictions/`) and the frozen models of the 2027 protocol (`exploratory/prospective/*.joblib`) | 55 MB | `8da95084169abae35e28feb16be2eb1c5107e548fae84b71f6828fdd2f7b4c7a` |

## Opening the archives

- Windows: 7-Zip (https://www.7-zip.org), right click, "Extract here", then enter the password.
- macOS: Keka or The Unarchiver; or `7zz x <archive>` after `brew install sevenzip`.
- Linux: `7z x <archive>` (package `p7zip-full` or `7zip`).

The built-in archive tools of Windows and macOS cannot open AES-256 7z files.

## Contents

| Folder or file | Content |
|---|---|
| `README.md`, `CODE_GUIDE.md` | How to run the pipeline, and the script that writes every table and figure of the paper and of the Supplementary Material |
| `*.py` | The 51 scripts of the main analysis, including the twelve files frozen before the 2025-2026 holdout |
| `PROTOCOL_*` | Holdout protocol, its three amendments and the SHA-256 digests of the frozen files |
| `results/`, `legacy_results/`, `taf_harvest/` | Text outputs (JSON, CSV) from which the tables are built, and the archived TAFs |
| `exploratory/` | Independent reimplementation used for the exploratory analyses of the paper (common-target benchmarks, regional outbreaks, operational extensions) and Supplementary Section S14, with its tests (`tests/`), lockfile (`requirements-lock.txt`), tables, figures, cached results and forecasts |
| `exploratory/prospective/` | Protocol of the prospective evaluation over 2027, its frozen models and their SHA-256 digests (`MANIFEST.sha256`); the same files are public on Zenodo, https://doi.org/10.5281/zenodo.24894705 |

## Checking the exploratory folder

```sh
cd dust-onset-forecasting-saudi/exploratory
python3.13 -m venv .venv && .venv/bin/pip install -r requirements-lock.txt
.venv/bin/python -m pytest tests                      # 10 tests
.venv/bin/python make_tables.py cache results /tmp/t  # rebuilds the exploratory tables byte for byte
cd prospective && sha256sum -c MANIFEST.sha256         # frozen models of the 2027 protocol
```

`reproduction_log.txt`, outside the archives, records one run of these commands in a clean environment built from the lockfile: the installed package versions, the ten passing tests and the comparison of the 15 rebuilt tables with those of the archive and of the manuscript (all identical).

The large binary arrays of the original pipeline (processed observations, forecast arrays, fitted models) exceed the size limits of this repository; they are available to the editor and the reviewers on request and will be deposited with a DOI at acceptance. The raw METAR and TAF records are not redistributed; the queries and checksums that retrieve them are in the archive.
