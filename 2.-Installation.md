# Installation

## Prerequisites

- **Nextflow** ≥ 23.04.0
- **Singularity or Apptainer** (any recent version)
- **Git**

Install Nextflow if you don't have it:

```bash
curl -s https://get.nextflow.io | bash
chmod +x nextflow
mv nextflow ~/.local/bin/   # or any directory on your PATH
nextflow -version
```

## Clone the repository

```bash
git clone https://github.com/talasjudit/listeria-hybrid-assembly-nf.git
cd listeria-hybrid-assembly-nf
```

## Download containers

All tools run in Singularity containers. Download them once before your first run using the built-in `INSTALL` workflow (~5–10 GB total). Containers are cached in `--singularity_cachedir` and reused for all future runs.

> **On QIB/NBI HPC:** Compute nodes have no outbound internet access. Download containers from the `software` node (or any node with internet access) before submitting pipeline jobs.

**On QIB HPC:**

```bash
# Switch to a node with internet access
software

cd /path/to/listeria-hybrid-assembly-nf

nextflow run main.nf -entry INSTALL -profile singularity \
    --singularity_cachedir /path/to/shared/containers
```

**On a local system:**

```bash
nextflow run main.nf -entry INSTALL -profile singularity
```

Using a shared `--singularity_cachedir` means all users on the HPC avoid re-downloading the same images.

### Containers downloaded

| Tool | Version | Purpose |
|------|---------|---------|
| fastp | 1.0.1 | Illumina QC + trimming |
| Porechop ABI | 0.5.1 | Nanopore adapter removal |
| Filtlong | 0.3.1 | Nanopore quality filtering |
| SeqKit | 2.12.0 | Coverage estimation, circularity check |
| Flye | 2.9.6 | Long-read assembly |
| Unicycler | 0.5.1 | Hybrid assembly |
| BWA | 0.7.19 | Illumina alignment (flye_polypolish mode) |
| Polypolish | 0.6.1 | Illumina-based polishing (flye_polypolish mode) |
| dnaapler | 1.3.0 | Chromosome reorientation |
| MUMmer (dnadiff) | 4.0.1 | Reference comparison (flye_polypolish + --reference) |
| CheckM2 | 1.1.0 | Assembly completeness/contamination |
| QUAST | 5.3.0 | Assembly statistics |
| MultiQC | 1.31 | Aggregated QC report |

### Verify the download

```bash
ls /path/to/singularity_cachedir/*.sif | wc -l   # should be 13
```

If any files are missing or zero-size, re-run the `INSTALL` workflow — it uses `storeDir` caching and will only re-download what is missing.

## Offline mode

Once containers are downloaded, no internet access is required. Pipeline runs on QIB HPC compute nodes are fully offline by default.
