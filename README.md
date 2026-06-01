# LEND Neutron Data Pipeline

Multi-stage Python ingestion pipeline for NASA Lunar Exploration Neutron
Detector (LEND) CSETN data from the Lunar Reconnaissance Orbiter mission.
Built as independent graduate research at Virginia Commonwealth University,
2025-2026.

## Outputs

Two peer-reviewed analyses published on Zenodo under Apache 2.0 license:

- Epithermal Neutron Suppression Heterogeneity in Lunar South Polar Craters:
  Evidence from LRO/LEND CSETN Observations During Forbush Decrease Events
  https://zenodo.org/records/18822403

- Hydrogen Detection in Lunar Neutron Data Using an Environmental
  Double-Difference Framework: Explorations into the Chandrayaan-3–Amundsen
  Corridor
  https://zenodo.org/records/18917788

## Pipeline Architecture

Five modular stages, each independently developable and validatable:

1. Binary parsing — fixed-length 594-byte PDS records, byte offsets
   verified against LEND_RDR_RSCI.FMT format specification
2. Quality filtering — physics-based thresholds per SIS Section 2.3.2.1
   (altitude 50-90 km, count rate bounds, ratio 0.5-5.0)
3. Spatial assignment — crater bin assignment by lat/lon bounds
4. Temporal aggregation — daily means, dropout correction for 11
   artifact dates
5. Analysis — HDI double-difference across Forbush decrease events

## Dataset

Final processed dataset: lend_full_records_v4_final.parquet

| Period | Records |
|--------|---------|
| 2016-01-01 through 2016-03-31 | 4,501,649 |
| 2018-01-01 through 2018-11-22 | 7,439,524 |
| Total | 11,941,173 |

Working files deleted after publication to recover storage.
Pipeline is reconstructable from raw PDS data at:
https://pds-geosciences.wustl.edu/missions/lro/lend.htm

## Documentation

- DEDUPLICATION_CASE_STUDY.md — real debugging episode from March 2026,
  diagnostic approach, resolution, prevention

## Data Sources

LEND at PDS Geosciences Node:
https://pds-geosciences.wustl.edu/missions/lro/lend.htm

LRO Mission at PDS Geosciences Node:
https://pds-geosciences.wustl.edu/missions/lro/

LRO LEND EDR Dataset Record:
https://pds.nasa.gov/ds-view/pds/viewDataset.jsp?dsid=LRO-L-LEND-2-EDR-V1.0
