# Listeria Hybrid Assembly Pipeline

[![CI](https://github.com/talasjudit/listeria-hybrid-assembly-nf/actions/workflows/ci.yml/badge.svg)](https://github.com/talasjudit/listeria-hybrid-assembly-nf/actions/workflows/ci.yml)

A Nextflow DSL2 pipeline for hybrid assembly of bacterial genomes using Illumina short reads and Oxford Nanopore long reads. Designed for Listeria isolates but applicable to other bacteria of similar genome size. Runs on QIB/NBI HPC (SLURM) or locally via Singularity/Apptainer.

The pipeline handles read QC, coverage gating, assembly, chromosome reorientation (dnaapler), circularity checking, assembly QC (CheckM2, QUAST), and a MultiQC aggregated report — all in a single command.

## Assembly modes

| Mode | Strategy | When to use |
|------|----------|-------------|
| `unicycler` (default) | Unicycler hybrid (Illumina + Nanopore) | Most isolates; adequate Illumina + Nanopore coverage |
| `flye_unicycler` | Flye long-read assembly → Unicycler scaffold | Complex repeats; Unicycler fails to circularise |
| `flye_polypolish` | Flye long-read assembly → Polypolish (Illumina polishing) | Unicycler cannot circularise even with Flye scaffold; high-quality Nanopore data |

## Quick start

```bash
# 1. Clone the repository
git clone https://github.com/talasjudit/listeria-hybrid-assembly-nf.git
cd listeria-hybrid-assembly-nf

# 2. Download all Singularity containers (~5-10 GB, run once)
nextflow run main.nf -entry INSTALL -profile singularity \
    --singularity_cachedir /path/to/shared/containers

# 3. Run the pipeline
nextflow run main.nf \
    --input samplesheet.csv \
    --outdir results \
    -profile singularity,slurm
```

## Wiki pages

- [Usage](Usage) — prerequisites, installation, samplesheet format, running on HPC and locally, monitoring, resume
- [Assembly Modes](Assembly-Modes) — detailed guide to choosing and understanding each mode
- [Output](Output) — full directory structure and per-tool output descriptions
- [Parameters](Parameters) — complete parameter reference
- [Containers](Containers) — container download, management, and offline use
- [Troubleshooting](Troubleshooting) — common failures and how to diagnose them
