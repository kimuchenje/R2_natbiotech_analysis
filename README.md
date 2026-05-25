# R2 Plant Editing Analysis

Analysis of R2Tg-mediated genomic edits in *Nicotiana benthamiana* and *Arabidopsis thaliana* using flow cytometry, 3′ junction PCR, and 3′/rDNA targeted bisulfite sequencing.

Demirer Lab, Caltech Division of Chemistry and Chemical Engineering (CCE)

---

## Scripts

| Step | Script | Description |
|------|--------|-------------|
| 01 | `01_fcs_pipeline.py` | End-to-end flow cytometry analysis of protoplast FCS files. Applies a 4-gate hierarchy (scatter → singlet → mGold2t⁺ → mCherry⁺) and exports publication-quality gating strategy and supplementary figures. |
| 02 | `02_bisulfite_amplicon_analysis.py` | Processes Oxford Nanopore bisulfite amplicon FASTQ data. Performs strand assignment, primer trimming, bisulfite-aware alignment, per-site CpG/CHG/CHH methylation calling, and epiallele analysis. |
| 03 | `03_junction_seq_table.py` | Analyses Nanopore PCR amplicon reads spanning the R2 retrotransposon 3′ junction. Extracts and ranks junction sequences and renders a color-coded nucleotide table. |

---

## Dependencies

```bash
pip install fcsparser numpy matplotlib scipy
```

Python ≥ 3.8

---

## Usage

Each script is self-contained. Edit the `Config` block at the top of each file to point to your input files and output directory, then run:

```bash
python 01_fcs_pipeline.py
python 02_bisulfite_amplicon_analysis.py
python 03_junction_seq_table.py
```

---

## License

MIT — see [LICENSE](LICENSE)
