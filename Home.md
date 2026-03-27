# Listeria Hybrid Assembly Pipeline

[![CI](https://github.com/talasjudit/listeria-hybrid-assembly-nf/actions/workflows/ci.yml/badge.svg)](https://github.com/talasjudit/listeria-hybrid-assembly-nf/actions/workflows/ci.yml)

Nextflow DSL2 pipeline for hybrid assembly of bacterial genomes (primarily Listeria) using Illumina paired-end reads and Oxford Nanopore long reads. Runs on QIB/NBI HPC (SLURM) or locally via Singularity/Apptainer.

## Pipeline steps

All modes run through the same QC and post-assembly steps. The assembly strategy is selected with `--assembly_mode`.

```
Illumina reads ──► FastP (trim + QC) ──────────────────────────────────────────────────────────────────────┐
                                                                                                             ├──► Coverage check ──► Assembly ──► Circularity check ──► dnaapler ──► CheckM2 / QUAST ──► MultiQC
Nanopore reads ──► Porechop ABI (adapter removal) ──► Filtlong (length + quality filter) ──────────────────┘
```

| Step | Tool(s) | Notes |
|------|---------|-------|
| Illumina QC | FastP | Adapter trimming, quality filtering |
| Nanopore QC | Porechop ABI → Filtlong | Adapter removal, then length/quality filtering |
| Coverage check | SeqKit | Gate: samples below threshold are excluded from assembly |
| Assembly | See below | Three modes available |
| Circularity check | SeqKit | Informational only — does not gate the pipeline |
| Chromosome reorientation | dnaapler | Reorients to dnaA start; applied to all modes |
| Polishing QC | dnadiff × 2 + polishing summary | `flye_polypolish` + `--reference` only |
| Assembly QC | CheckM2, QUAST | Completeness, contamination, statistics |
| Report | MultiQC | Aggregates all QC outputs |

### Assembly modes

| `--assembly_mode` | Strategy |
|-------------------|----------|
| `unicycler` (default) | Unicycler hybrid assembly (Illumina + Nanopore) |
| `flye_unicycler` | Flye long-read draft → Unicycler scaffold + polish |
| `flye_polypolish` | Flye long-read draft → Polypolish Illumina correction |

## Navigation

- [Installation](Installation) — prerequisites, cloning, downloading containers
- [Usage](Usage) — samplesheet format, running the pipeline, monitoring
- [Assembly Modes](Assembly-Modes) — when to use each mode and what to expect
- [Output](Output) — output directory structure and file descriptions
- [Parameters](Parameters) — full parameter reference
