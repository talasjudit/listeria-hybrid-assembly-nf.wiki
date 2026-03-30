# Usage

## Samplesheet

Create a CSV file with one row per sample. All file paths must be absolute.

```csv
sample,nanopore,illumina_1,illumina_2
Sample001,/data/nanopore/sample1.fastq.gz,/data/illumina/sample1_R1.fastq.gz,/data/illumina/sample1_R2.fastq.gz
Sample002,/data/nanopore/sample2.fastq.gz,/data/illumina/sample2_R1.fastq.gz,/data/illumina/sample2_R2.fastq.gz
```

| Column | Description |
|--------|-------------|
| `sample` | Unique sample name, no spaces |
| `nanopore` | Nanopore reads (single gzipped FASTQ) |
| `illumina_1` | Illumina R1 reads (gzipped FASTQ) |
| `illumina_2` | Illumina R2 reads (gzipped FASTQ) |

All four columns are required. The header row is required. 

## Running the pipeline

### On QIB HPC (SLURM)

```bash
nextflow run main.nf \
    --input samplesheet.csv \
    --outdir results \
    -profile singularity,qib
```

### On generic HPC (SLURM)

```bash
nextflow run main.nf \
    --input samplesheet.csv \
    --outdir results \
    -profile singularity,slurm
```

### Locally

```bash
nextflow run main.nf \
    --input samplesheet.csv \
    --outdir results \
    --max_cpus 8 \
    --max_memory 32.GB \
    -profile singularity,local
```

### With a non-default assembly mode

```bash
nextflow run main.nf \
    --input samplesheet.csv \
    --outdir results \
    --assembly_mode flye_polypolish \
    --genome_size 3m \
    --reference /path/to/reference.fasta \
    -profile singularity,slurm
```

See [Assembly Modes](Assembly-Modes) for guidance on which mode to use.

## Resuming a run

Add `-resume` to restart from cached results after a failure or parameter change:

```bash
nextflow run main.nf \
    --input samplesheet.csv \
    --outdir results \
    -profile singularity,slurm \
    -resume
```

Re-running with a different `--assembly_mode` and `-resume` is safe — QC and coverage check steps are cached and only the assembly and downstream steps re-execute.

Do not use `-resume` if input data has changed or you want a fully fresh run.
