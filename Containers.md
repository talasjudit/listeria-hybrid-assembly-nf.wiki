# Containers

The pipeline uses Singularity/Apptainer containers for all tools. Containers are downloaded once using the built-in `INSTALL` workflow and cached locally or on a shared filesystem.

## Downloading containers

Run the `INSTALL` workflow before your first pipeline run. This downloads all containers (~5–10 GB total) and stores them as SIF files in `--singularity_cachedir`.

**On QIB HPC (from a login node with internet access):**

```bash
nextflow run main.nf -entry INSTALL -profile singularity \
    --singularity_cachedir /path/to/shared/containers
```

**On a local system:**

```bash
nextflow run main.nf -entry INSTALL -profile singularity
```

Run this once. All pipeline runs that point to the same `--singularity_cachedir` will reuse the downloaded images.

## Container list

| Tool | Version | SIF filename |
|------|---------|-------------|
| fastp | 1.0.1 | `fastp-1.0.1.sif` |
| MultiQC | 1.31 | `multiqc-1.31.sif` |
| Porechop ABI | 0.5.1 | `porechop_abi-0.5.1.sif` |
| Filtlong | 0.3.1 | `filtlong-0.3.1.sif` |
| SeqKit | 2.12.0 | `seqkit-2.12.0.sif` |
| Flye | 2.9.6 | `flye-2.9.6.sif` |
| Unicycler | 0.5.1 | `unicycler-0.5.1.sif` |
| BWA | 0.7.19 | `bwa-0.7.19.sif` |
| Polypolish | 0.6.1 | `polypolish_0.6.1.sif` |
| dnaapler | 1.3.0 | `dnaapler-1.3.0.sif` |
| MUMmer (dnadiff) | 4.0.1 | `mummer4-4.0.1.sif` |
| CheckM2 | 1.1.0 | `checkm2-1.1.0.sif` |
| QUAST | 5.3.0 | `quast-5.3.0.sif` |

Note: not all containers are used in every assembly mode. BWA and Polypolish are only used in `flye_polypolish` mode; MUMmer is only used in `flye_polypolish` mode when `--reference` is provided.

## Using a shared cache on HPC

Pointing multiple users to the same cache directory avoids redundant downloads and saves disk space.

```bash
# Download to a shared location (once, by any user)
nextflow run main.nf -entry INSTALL -profile singularity \
    --singularity_cachedir /qib/platforms/singularity/listeria-assembly

# All subsequent pipeline runs by any user
nextflow run main.nf \
    --input samplesheet.csv \
    --outdir results \
    --singularity_cachedir /qib/platforms/singularity/listeria-assembly \
    -profile singularity,slurm
```

The shared directory must be readable by all users who will run the pipeline.

## Offline mode

Once containers are downloaded, the pipeline runs fully offline. No internet access is required during assembly runs. This is the default behaviour on QIB HPC compute nodes (which have no outbound internet access).

## Verifying the download

After running `INSTALL`, check that all expected SIF files are present:

```bash
ls -lh /path/to/singularity_cachedir/*.sif
```

You should see 13 SIF files. If any are missing or zero-size, re-run the INSTALL workflow — it uses `storeDir` caching and will only re-download missing files.
