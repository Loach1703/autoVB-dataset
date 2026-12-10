# autoVB: A Structure-Level Valence Bond Dataset for Conjugated Molecules

This dataset contains 251 conjugated molecules with valence bond self-consistent-field (VBSCF) results generated using autoVB. The structure-level records include electron-pairing information and four structure weights: Coulson-Chirgwin, Lowdin, inverse, and renormalized.

Download [`json_dataset.tar.gz`](json_dataset.tar.gz) and extract it to access the per-molecule JSON files and the combined JSONL file. The tab-separated [file index](all_jsonl_files.txt) lists the per-molecule files. The unpacked `all.jsonl` is not tracked separately in this repository.

The molecular set was drawn from the DLVB study and the [OCELOT chromophore v1 dataset](https://doi.org/10.18126/iqex-p27w). The VBSCF records in this archive were generated for the autoVB study.
