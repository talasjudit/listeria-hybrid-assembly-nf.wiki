# Usage Guide

## Prerequisites

### Required software

- **Nextflow** ≥ 23.04.0
- **Singularity or Apptainer** (any recent version)
- **Git**

### System requirements

**Minimum (testing):** 8 CPU cores, 16 GB RAM, 50 GB disk
**Recommended (production):** 16+ CPU cores, 64+ GB RAM, 500 GB disk
**HPC:** SLURM job scheduler, shared filesystem

## Installation

### 1. Install Nextflow

```bash
curl -s https://get.nextflow.io | bash
chmod +x nextflow
sudo mv nextflow /usr/local/bin/
nextflow -version
```

### 2. Clone the repository

```bash
git clone https://github.com/talasjudit/listeria-hybrid-assembly-nf.git
cd listeria-hybrid-assembly-nf
```

### 3. Download containers

Run this once. It downloads ~5–10 GB of Singularity images and caches them for all future runs.

**On QIB HPC (from a login node with internet access):**

```bash
nextflow run main.nf -entry INSTALL -profile singularity \
    --singularity_cachedir /path/to/shared/containers
```

**On a local system:**

```bash
nextflow run main.nf -entry INSTALL -profile singularity
```

See [Containers](Containers) for the full container list and shared cache guidance.

## Samplesheet format

Create a CSV file with one row per sample:

```csv
sample,nanopore,illumina_1,illumina_2
Sample001,/data/nanopore/sample1.fastq.gz,/data/illumina/sample1_R1.fastq.gz,/data/illumina/sample1_R2.fastq.gz
Sample002,/data/nanopore/sample2.fastq.gz,/data/illumina/sample2_R1.fastq.gz,/data/illumina/sample2_R2.fastq.gz
```

Rules:
- Header row is required
- All four columns are required: `sample`, `nanopore`, `illumina_1`, `illumina_2`
- Use absolute paths
- Sample names must be unique; no spaces
- All files must exist before the pipeline starts

Verify your samplesheet before running:

```bash
# Check all files exist
for file in $(tail -n +2 samplesheet.csv | cut -d',' -f2-4 | tr ',' '\n'); do
    [ ! -f "$file" ] && echo "Missing: $file"
done
```

## Running the pipeline

### On QIB HPC (SLURM)

```bash
nextflow run main.nf \
    --input samplesheet.csv \
    --outdir results \
    -profile singularity,slurm
```

### On a local workstation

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

See [Assembly Modes](Assembly-Modes) and [Parameters](Parameters) for all options.

## Background execution

**nohup:**

```bash
nohup nextflow run main.nf \
    --input samplesheet.csv \
    --outdir results \
    -profile singularity,slurm \
    > pipeline.log 2>&1 &
```

**screen:**

```bash
screen -S assembly
nextflow run main.nf --input samplesheet.csv --outdir results -profile singularity,slurm
# Detach: Ctrl+A, D
# Reattach: screen -r assembly
```

**tmux:**

```bash
tmux new -s assembly
nextflow run main.nf --input samplesheet.csv --outdir results -profile singularity,slurm
# Detach: Ctrl+B, D
# Reattach: tmux attach -t assembly
```

## Monitoring

**Check running SLURM jobs:**

```bash
squeue -u $USER
```

**Follow the Nextflow log in real time:**

```bash
tail -f .nextflow.log
```

**List all pipeline runs and their status:**

```bash
nextflow log
```

**Find work directories for a specific run:**

```bash
nextflow log <run-name> -f name,status,workdir
```

Execution reports are written to `results/pipeline_info/`:
- `execution_timeline.html` — per-process timeline
- `execution_report.html` — resource usage summary
- `execution_trace.txt` — detailed trace log

## Resume

Add `-resume` to restart from cached results after a failure or parameter change:

```bash
nextflow run main.nf \
    --input samplesheet.csv \
    --outdir results \
    -profile singularity,slurm \
    -resume
```

**When to use `-resume`:**
- A process timed out or was preempted
- You increased resource limits and want to retry
- You fixed a configuration error

**When NOT to use `-resume`:**
- Input data has changed
- You want a fully fresh run
- You changed pipeline logic

Re-running with a different `--assembly_mode` and `-resume` is safe: preprocessing steps (QC, coverage check) are cached from the first run. Only assembly and downstream steps re-execute.

## Best practices

1. Test with a single sample before submitting a full batch.
2. Use absolute paths in the samplesheet — relative paths can break inside SLURM jobs.
3. Keep the `work/` directory until the run completes successfully; `-resume` depends on it.
4. Use a shared `--singularity_cachedir` to avoid re-downloading containers for each user.
5. Check `results/pipeline_info/execution_trace.txt` after completion to confirm all processes succeeded.
