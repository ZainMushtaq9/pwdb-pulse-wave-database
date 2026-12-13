# Pulse Wave Database (PWDB)

Mirror of the Pulse Wave Database for research on non-invasive central aortic pressure reconstruction.

- **Original source:** Charlton et al., King's College London — Zenodo record 3275625, DOI `10.5281/zenodo.3275625`
- **Licence:** Open Data Commons Public Domain Dedication and License (ODC-PDDL) v1.0 — public domain
- **Subjects:** 4,374 virtual subjects, ages 25/35/45/55/65/75
- **Signals:** 500 Hz pressure (P), flow velocity (U), luminal area (A), flow and PPG at aorta (ascending/descending), carotid, brachial, radial, finger and femoral sites

## Files

The data files are attached to the [v1.0 release](../../releases/tag/v1.0) (the ZIP is 242.8 MB, above GitHub's 100 MB file limit for direct uploads):

- `PWs_csv.zip` (242.8 MB, MD5 `81067f96d6078bbbb5cd9fce5d73f5bd`) — waveforms in CSV format
- `pwdb_haemod_params.csv` (927 kB) — haemodynamic parameters per subject

Also on Kaggle: `zainmushtaq/pwdb-pulse-wave-database`

## Use

Each CSV holds one wave type at one site for all subjects (one row per subject, one column per time sample at 500 Hz). Pair a peripheral pressure wave (e.g. `PWs_Radial_P.csv`) with the central aortic reference (`PWs_AscAorta_P.csv`) for reconstruction tasks.

## Citation

Charlton PH et al. (2019). *A database of virtual healthy subjects for pulse wave analysis.* American Journal of Physiology – Heart and Circulatory Physiology. Please cite the original authors when you use this data.

---

**Author:** Muhammad Zain Mushtaq — AI/ML Engineer & Data Scientist, Multan, Pakistan

**Portfolio:** [zainmushtaq9.github.io](https://zainmushtaq9.github.io/) · **LinkedIn:** [Muhammad Zain Mushtaq](https://www.linkedin.com/in/muhammad-zain-mushtaq-ab54871b2)

**Free tools:** [CreatorToolbox](https://zainmushtaq9.github.io/creator-toolbox/) — 60 free online tools for creators, no sign-up
