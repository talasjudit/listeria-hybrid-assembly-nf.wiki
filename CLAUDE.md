# CLAUDE.md — listeria-hybrid-assembly-nf Wiki

## What this repo is

The GitHub wiki for `github.com/talasjudit/listeria-hybrid-assembly-nf` — a Nextflow
DSL2 pipeline for hybrid assembly of bacterial genomes (primarily Listeria) using
Illumina short reads + Oxford Nanopore long reads. Audience: bioinformaticians and
wet lab scientists running assemblies on QIB/NBI HPC (SLURM). Write for that level —
competent bioinformaticians, not beginners, but include practical command examples.

## Source material

Main repo (read docs from here):
`/Volumes/informatics/transfer/outgoing/qib_pipelines/listeria-hybrid-assembly-nf/`

Key files to read before writing any page:
- `/Volumes/informatics/transfer/outgoing/qib_pipelines/listeria-hybrid-assembly-nf/docs/usage.md`
- `/Volumes/informatics/transfer/outgoing/qib_pipelines/listeria-hybrid-assembly-nf/docs/output.md`
- `/Volumes/informatics/transfer/outgoing/qib_pipelines/listeria-hybrid-assembly-nf/docs/parameters.md`
- `/Volumes/informatics/transfer/outgoing/qib_pipelines/listeria-hybrid-assembly-nf/CLAUDE.md`

This wiki repo lives at:
`/Volumes/informatics/transfer/outgoing/qib_pipelines/listeria-hybrid-assembly-nf.wiki/`

---

## Wiki page structure

These are the pages that should exist. Update or rewrite each one in turn.

### Home.md
Overview page. Should cover:
- One-paragraph description of what the pipeline does
- Three-mode summary table (unicycler / flye_unicycler / flye_polypolish)
- Quick start (3 commands: clone, install containers, run)
- Links to all other wiki pages
- CI badge

### Usage.md
From `docs/usage.md`. Covers:
- Prerequisites (Nextflow ≥23.04.0, Singularity/Apptainer, SLURM)
- Installation (clone repo, run INSTALL workflow to download containers)
- Samplesheet format (CSV: sample, nanopore, illumina_1, illumina_2)
- Running on QIB HPC (singularity,slurm profile) and locally (local profile)
- Background execution (nohup / screen / tmux)
- Monitoring (squeue, nextflow log, .nextflow.log)
- Resume (-resume flag, when to use / not use)
- Best practices

### Assembly-Modes.md
The most important page for users choosing what to run. Covers:
- All three modes with: what it does step by step, when to use it, typical results
- Decision table (genome complexity, Nanopore quality/coverage, compute time, reference needed)
- Background: why three modes exist — 4 samples (BL86-009, BL86-012, BL87-019,
  BL87-023) failed Unicycler circularisation due to high-copy-number repeats; Flye
  circularised all 4 cleanly. flye_unicycler gave little improvement for those cases.
- Note on dnaapler: applied to all modes for uniform output orientation
- Note on dnadiff/polishing_summary: only runs in flye_polypolish + --reference

### Output.md
From `docs/output.md`. Covers:
- Full directory tree (results/assembly/{mode}/, results/qc/{mode}/)
- Key point: outputs are assembly-mode-namespaced so modes coexist safely in one --outdir
- Final assembly is always: `results/assembly/{mode}/SAMPLE_dnaapler.fasta`
- Intermediate FASTAs are NOT published — they stay in the Nextflow work directory
- Per-tool output descriptions (what each file is, when it appears)
- MultiQC report location and what sections it contains

### Parameters.md
From `docs/parameters.md`. Full parameter reference table. Key params:

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--input` | required | Samplesheet CSV |
| `--outdir` | `results` | Output directory |
| `--assembly_mode` | `unicycler` | `unicycler` \| `flye_unicycler` \| `flye_polypolish` |
| `--genome_size` | `3m` | Expected genome size (Flye + coverage check) |
| `--reference` | null | Reference FASTA for dnadiff (flye_polypolish only) |
| `--min_read_length` | `6000` | Filtlong minimum read length |
| `--filtlong_keep_percent` | `95` | Filtlong quality filter |
| `--min_illumina_coverage` | `30` | Coverage gate (Illumina) |
| `--min_nanopore_coverage` | `20` | Coverage gate (Nanopore) |
| `--singularity_cachedir` | `${launchDir}/singularity_cache` | Container cache |
| `--max_cpus` | `12` | Per-process CPU cap |
| `--max_memory` | `128.GB` | Per-process memory cap |
| `--max_time` | `24.h` | Per-process time cap |

### Containers.md
Container download and management. Covers:
- How to download all containers (nextflow run main.nf -entry INSTALL)
- Container table (tool, version, SIF filename):

| Tool | Version | SIF |
|------|---------|-----|
| fastp | 1.0.1 | fastp-1.0.1.sif |
| MultiQC | 1.31 | multiqc-1.31.sif |
| Porechop ABI | 0.5.1 | porechop_abi-0.5.1.sif |
| Filtlong | 0.3.1 | filtlong-0.3.1.sif |
| SeqKit | 2.12.0 | seqkit-2.12.0.sif |
| Flye | 2.9.6 | flye-2.9.6.sif |
| Unicycler | 0.5.1 | unicycler-0.5.1.sif |
| BWA | 0.7.19 | bwa-0.7.19.sif |
| Polypolish | 0.6.1 | polypolish_0.6.1.sif |
| dnaapler | 1.3.0 | dnaapler-1.3.0.sif |
| MUMmer (dnadiff) | 4.0.1 | mummer4-4.0.1.sif |
| CheckM2 | 1.1.0 | checkm2-1.1.0.sif |
| QUAST | 5.3.0 | quast-5.3.0.sif |

- Using a shared cache dir on HPC (--singularity_cachedir /path/to/shared)
- Offline mode: once downloaded, pipeline runs fully offline

### Troubleshooting.md
From `docs/usage.md` troubleshooting section + CLAUDE.md gotchas. Include:
- Pipeline won't start (samplesheet validation, missing containers)
- Coverage check fails (all samples excluded → no assembly output)
- Assembly fails (OOM, timeout, poor read quality)
- Poor assembly quality (low completeness, fragmented, high contamination)
- How to inspect failed processes (work/ directory, .command.log, .command.err)
- How to use nextflow log to find work directories
- When to switch assembly mode

---

## Style guidance

- Use second person ("Run the pipeline with...", "Check the log with...")
- Keep commands copy-pasteable — full commands with all flags, not partial snippets
- For QIB-specific notes (HPC paths, partitions), use a note block
- Do not add content not in the source material — accuracy over completeness
- No emojis
