---
title: QUAST
parent: Assembly
nav_order: 2
nav_exclude: false
has_children: false
has_toc: true
permalink: /quast/
---

# Assessing genome assemblies with `QUAST`

---

{: .objectives }
> By the end of this practical, you should be able to:
> 
> - run QUAST on a Flye assembly
> - locate the main QUAST reports
> - interpret basic assembly metrics
> - compare assemblies using the same settings
> - recognize limitations of reference-free assembly QC

---

## Overview

`QUAST` summarizes genome assemblies using metrics such as assembly length, number of contigs, largest contig, N50, L50, GC content, and ambiguous bases.

This practical continues from the Flye lesson. It expects the default-filter assembly at:

`analyses/flye/output/<sample>_fastplong/assembly.fasta`

You will first run QUAST on this assembly, then compare it with assemblies made from two other fastplong filtering thresholds for the same sample.

{: .important }
> QUAST describes assembly contiguity and composition, but it does not prove that an assembly is complete or biologically correct. A highly contiguous assembly can still contain contamination or misassemblies.

---

## 1. Install QUAST

Move to the workshop directory and create the Conda environment:

```bash
cd ~/2026-bioinf-ToT-EPIC-Namibia

conda create -n quast \
  -c conda-forge \
  -c bioconda \
  quast \
  -y
```

Activate the environment and check the installed version:

```bash
conda activate quast
quast.py --version
```

---

## 2. Select a Flye assembly

Select the same sample. This example uses `AR-1049-GC_fastplong`:

```bash
SAMPLE=AR-1049-GC
ASSEMBLY="analyses/flye/output/${SAMPLE}_fastplong/assembly.fasta"
OUTDIR="analyses/quast/output/${SAMPLE}_fastplong"
LABELS="${SAMPLE}_fastplong_Flye"

mkdir -p "$OUTDIR"
ls -lh "$ASSEMBLY"
```
{: .note }
> To analyse another isolate, change only the value assigned to `SAMPLE`.

---

## 3. Run QUAST

Run QUAST with eight CPU threads:

```bash
quast.py "$ASSEMBLY" \
  --labels "${LABELS}" \
  --threads 8 \
  -o "$OUTDIR"
```

Check that the run completed and inspect the output files.

The main reports are:

| File | Description |
|---|---|
| `report.txt` | Plain-text summary for terminal inspection |
| `report.tsv` | Tab-separated report for scripts or spreadsheets |
| `report.html` | Interactive report with tables and plots |
| `icarus.html` | Interactive contig-size visualization |
| `quast.log` | QUAST command and run log |

---

## 4. Interpret the report

The most useful reference-free metrics are:

| Metric | Interpretation |
|---|---|
| `# contigs` | Number of contigs included at the active length threshold |
| `Largest contig` | Length of the longest contig |
| `Total length` | Sum of the evaluated contig lengths |
| `N50` | Contig length at which at least 50% of the assembly is contained in contigs of that length or longer |
| `L50` | Minimum number of largest contigs required to reach 50% of the assembly length |
| `GC (%)` | Percentage of bases that are G or C |
| `# N's per 100 kbp` | Number of ambiguous bases per 100,000 assembly bases |

For these *Klebsiella pneumoniae* isolates, compare the total assembly length with the expected genome size of approximately 5.7–5.8 Mb.

Check whether:

- the total length is biologically plausible
- one chromosome-sized contig is present
- smaller contigs may represent plasmids
- the N50 and largest-contig values are consistent with a contiguous assembly
- the assembly contains ambiguous `N` bases

{: .important }
> N50 measures contiguity, not correctness. It does not detect contamination, duplicated sequence, unsupported joins, or all structural errors.

{: .note }
> By default, QUAST calculates its main statistics using contigs of at least 500 bp. Therefore, `# contigs (>= 0 bp)` and `# contigs` may differ. Use the same minimum-contig threshold when comparing assemblies.

{: .task }
> Record the number of contigs, total length, largest contig, N50, L50, GC content, and number of ambiguous bases. Does the assembly appear plausible for a *K. pneumoniae* isolate?

---

## 5. Compare assemblies

After all Flye assemblies from previous tutorial have been generated, QUAST can compare them in one report.

Confirm that the assemblies exist:

```bash
ls -lh analyses/flye/output/*/assembly.fasta
```

Use the default-filter assembly and the two assemblies you created with other fastplong filtering thresholds in the Flye practical. Replace `threshold_1` and `threshold_2` with the names of the output directories you used for those runs.

```bash
quast.py \
  "analyses/flye/output/${SAMPLE}_fastplong/assembly.fasta" \
  "analyses/flye/output/${SAMPLE}_threshold_1/assembly.fasta" \
  "analyses/flye/output/${SAMPLE}_threshold_2/assembly.fasta" \
  --labels default,threshold_1,threshold_2 \
  --threads 8 \
  -o "analyses/quast/output/${SAMPLE}/comparison"

Inspect the comparison report:

```bash
less "analyses/quast/output/${SAMPLE}/comparison/report.txt"
```

{: .task }
Compare the assembly size, number of contigs, largest contig, N50, and circularity information for the three filtering approaches. Which assembly looks most plausible? Explain your choice using several metrics, not N50 alone.

When comparing assemblies, prefer results that combine:

- a plausible total genome size
- few contigs
- a large chromosome-sized contig
- high N50 and low L50
- little or no ambiguous sequence
- plausible GC content

{: .warning }
> Do not select the best assembly using N50 alone. Interpret QUAST together with Flye's `assembly_info.txt`, contig coverage, circularity, the assembly graph, read mapping, and contamination screening.

---

## 📌 Summary

In this practical, you used `QUAST` to assess the Flye assembly made from the default fastplong output and compare it with assemblies made using two other filtering thresholds.

Assembly metrics can help compare the results, but they do not prove that an assembly is complete or correct. Interpret QUAST together with the Flye output and the filtering settings used to produce each assembly.

This practical uses reference-free QUAST because the dataset lesson does not download a reference genome. Reference-based metrics should only be added after selecting and documenting a suitable, closely related reference sequence.

---

## Further reading

- [QUAST repository](https://github.com/ablab/quast)
- [QUAST manual](https://quast.sourceforge.net/docs/manual.html)
