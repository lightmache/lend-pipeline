# September Deduplication: A Debugging Case Study

Micah Tinklepaugh | NASA LEND Pipeline | VCU Graduate Research | March 2026

---

## Background

This case study documents a real debugging episode from March 2026 during construction of a multi-stage Python ingestion pipeline for NASA's Lunar Exploration Neutron Detector (LEND) CSETN data from the Lunar Reconnaissance Orbiter. The pipeline parsed 11,941,173 fixed-length binary records in the 594-byte PDS RDR format across two mission windows: January through March 2016 and January through November 22, 2018.

Raw data source: https://pds-geosciences.wustl.edu/missions/lro/lend.htm
Format specification: LEND_RDR_RSCI.FMT, 594 bytes per record, 46 columns

---

## The Problem

During a full directory audit, the source data on Google Drive showed September 2018 present in four separate locations simultaneously:

- /AAAA/all_raw — 212 files, September 2018 through March 2019
- /AAAA/cartorder — 182 files, October 2018 through March 2019
- /AAAA/cartorder/cartorder — 119 files, January through September 2018
- /AAAA/september — 30 files, September 2018 only

The audit found 543 total .dat files against an expected ~362 unique days. A naive recursive traversal of the data root would ingest September 2018 up to four times, silently inflating neutron detection counts for that month without any error or warning. The pipeline produced numbers, ran without errors, and returned plausible-looking output. There was no exception and no failed assertion. Pipelines that fail quietly are more dangerous than pipelines that fail loudly.

---

## Discovery

The file naming convention is lend_rdr_rsci_YYYYMMDD.dat — one file per day. A directory audit script walked all source paths and reported file counts, date ranges, and month coverage per directory. Counting unique dates against total files immediately surfaced the discrepancy. September 2018 was present in all four directories simultaneously.

---

## Resolution

The fix replaced recursive traversal with an explicit canonical source map, assigning each time period to exactly one authoritative directory:

- /AAAA2016/ — 91 files, January through March 2016
- /AAAA/cartorder/cartorder/ — January through August 2018 only, stopping before September
- /AAAA/all_raw/ — September 2018 onward, authoritative for September

A duplicate-date check ran against the combined file list before any parsing began. Output confirmed: Duplicate dates: none.

/AAAA/all_raw/ was selected as authoritative for September 2018 because it contained the complete 30-day month and was the most recently organized directory.

Final record counts after deduplication:

- 2016-01-01 through 2016-03-31: 4,501,649 records
- 2018-01-01 through 2018-11-22: 7,439,524 records
- Total: 11,941,173 records across 362 unique files

The 2018 data hard-stops at November 22, 2018 — SETN went offline after that date. 2019 data produced zero valid records.

---

## Prevention

Two provenance documents were written to final_pipeline/docs/ after resolution.

manifest.md documents source files, format specification, parser version, coverage periods, known gaps, verified byte offsets, and quality filters applied. It explicitly records the parser version history — LOCAL_HOUR was incorrectly read as float64 in parser versions 1 and 2, corrected in versions 3 and 4 — so any future analyst can trace why earlier results differ from the final parquet. The manifest also documents that STN1 and STN3 were offline throughout all observation periods, meaning SETN/STN2 was the only available ratio.

reconciliation.md documents why the original parquet results differed from v4 — a broken altitude filter caused a biased subsample in earlier versions, and the ratio direction was inverted in the original pipeline. The correct direction is STN2/SETN: more hydrogen moderates epithermal neutrons down to thermal energies, increasing STN2 counts and decreasing SETN counts, so higher STN2/SETN indicates more hydrogen present.

Prevention was structural rather than per-record. The manifest documents what went in and the duplicate-date check runs before parsing begins. No source_dir column was added to the parquet rows themselves.

---

## What This Taught Me

The anomaly was invisible until a sanity check on total file counts surfaced it. Checking the pipeline structure first — before concluding anything about the data — is the right sequence. The instinct would have been to look for a space weather event or instrument anomaly in September 2018. The actual cause was a directory structure problem that accumulated during partial downloads across multiple sessions.

Silent duplication is harder to catch than noisy failure.

---

## Pipeline Outputs

Both analyses that ran on the deduplicated v4 dataset are published on Zenodo under Apache 2.0 license:

Forbush decrease HDI analysis: https://zenodo.org/records/18822403
Chandrayaan-3 corridor analysis: https://zenodo.org/records/18917788
Raw data reconstructable from: https://pds-geosciences.wustl.edu/missions/lro/lend.htm
