# Parameters Reference

## Quick reference

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--input` | required | Samplesheet CSV |
| `--outdir` | `results` | Output directory |
| `--assembly_mode` | `unicycler` | `unicycler` \| `flye_unicycler` \| `flye_polypolish` |
| `--genome_size` | `3m` | Expected genome size (Flye + coverage check) |
| `--reference` | `null` | Reference FASTA for dnadiff (flye_polypolish only) |
| `--min_read_length` | `6000` | Filtlong minimum read length (bp) |
| `--filtlong_keep_percent` | `95` | Filtlong: percentage of best reads to keep |
| `--min_illumina_coverage` | `30` | Coverage gate threshold (Illumina) |
| `--min_nanopore_coverage` | `20` | Coverage gate threshold (Nanopore) |
| `--singularity_cachedir` | `${launchDir}/singularity_cache` | Container cache directory |
| `--max_cpus` | `12` | Max CPUs per process |
| `--max_memory` | `128.GB` | Max memory per process |
| `--max_time` | `24.h` | Max wall time per process |

---

## Required parameters

### `--input`

Path to the samplesheet CSV. Must contain columns `sample`, `nanopore`, `illumina_1`, `illumina_2` with absolute file paths.

```bash
--input samplesheet.csv
--input /scratch/$USER/project/samples.csv
```

See [Usage — Samplesheet format](Usage#samplesheet-format).

---

## Input / output

### `--outdir`

Output directory. Created if it does not exist.

```bash
--outdir results
--outdir /scratch/$USER/assembly_results
```

---

## Assembly options

### `--assembly_mode`

Assembly strategy. Validated at runtime against the allowed values.

| Value | Strategy |
|-------|----------|
| `unicycler` | Unicycler hybrid assembly (Illumina + Nanopore) |
| `flye_unicycler` | Flye long-read draft → Unicycler with `--existing_long_read_assembly` |
| `flye_polypolish` | Flye long-read draft → Polypolish Illumina correction |

```bash
--assembly_mode unicycler        # default
--assembly_mode flye_unicycler
--assembly_mode flye_polypolish
```

See [Assembly Modes](Assembly-Modes) for guidance on when to use each.

### `--genome_size`

Expected genome size. Used by Flye (required for `flye_unicycler` and `flye_polypolish`) and by the coverage check (all modes).

Format: number + unit (`k`, `m`, `g`). For Listeria: `3m`.

```bash
--genome_size 3m      # Listeria (~3 Mb)
--genome_size 4.6m    # E. coli (~4.6 Mb)
--genome_size 3000k
```

### `--reference`

Path to a reference genome FASTA for dnadiff comparison. Only used in `flye_polypolish` mode. If omitted, the dnadiff and polishing summary steps are skipped.

```bash
--reference /path/to/reference.fasta
```

---

## QC options

### `--min_illumina_coverage`

Minimum Illumina coverage to pass the coverage gate. Samples below this threshold are excluded from assembly with a warning. Coverage is estimated by SeqKit against `--genome_size`.

```bash
--min_illumina_coverage 30    # default
--min_illumina_coverage 50    # stricter
```

### `--min_nanopore_coverage`

Minimum Nanopore coverage to pass the coverage gate.

```bash
--min_nanopore_coverage 20    # default
--min_nanopore_coverage 40    # stricter
```

### `--min_read_length`

Minimum Nanopore read length for Filtlong filtering. Reads shorter than this are discarded.

```bash
--min_read_length 6000    # default
--min_read_length 5000    # more permissive
--min_read_length 8000    # stricter
```

### `--filtlong_keep_percent`

Percentage of best-quality Nanopore reads to retain after Filtlong ranking.

```bash
--filtlong_keep_percent 95    # default — keep top 95%
--filtlong_keep_percent 90    # more aggressive
```

---

## Resource options

These parameters cap the maximum resources any single process can request. Per-process defaults are set in `conf/base.config`; these flags override the cap.

### `--max_cpus`

```bash
--max_cpus 12     # default
--max_cpus 24     # for larger nodes
```

### `--max_memory`

```bash
--max_memory 128.GB    # default
--max_memory 64.GB     # for smaller systems
```

### `--max_time`

```bash
--max_time 24.h    # default
--max_time 48.h    # for long queues
```

---

## Container options

### `--singularity_cachedir`

Directory where Singularity SIF files are stored. Defaults to `singularity_cache/` in the launch directory. On HPC, point this to a shared location to avoid each user downloading the full set (~5–10 GB).

```bash
--singularity_cachedir /shared/singularity
--singularity_cachedir $HOME/.singularity
```

---

## Common combinations

### Standard HPC run (default mode)

```bash
nextflow run main.nf \
    --input samplesheet.csv \
    --outdir results \
    -profile singularity,slurm \
    -resume
```

### Flye + Polypolish with reference QC

```bash
nextflow run main.nf \
    --input samplesheet.csv \
    --outdir results \
    --assembly_mode flye_polypolish \
    --genome_size 3m \
    --reference /path/to/reference.fasta \
    --max_cpus 24 \
    --max_memory 256.GB \
    -profile singularity,slurm
```

### Stricter QC filtering

```bash
nextflow run main.nf \
    --input samplesheet.csv \
    --outdir results \
    --min_read_length 8000 \
    --filtlong_keep_percent 90 \
    --min_illumina_coverage 50 \
    --min_nanopore_coverage 40 \
    -profile singularity,slurm
```

### Local workstation

```bash
nextflow run main.nf \
    --input samplesheet.csv \
    --outdir results \
    --max_cpus 8 \
    --max_memory 32.GB \
    -profile singularity,local
```
