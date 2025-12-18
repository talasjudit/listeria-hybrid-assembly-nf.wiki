## Profiles

Profiles configure where and how the pipeline runs.


Profile | Executor | Partitions | Use Case
-- | -- | -- | --
qib | SLURM | qib-short, qib-medium, qib-long | QIB/NBI HPC
slurm | SLURM | User-configurable | Generic SLURM clusters
local | Local | N/A | Workstations/servers
test | Inherited | Inherited | Testing with reduced resources

## Usage Examples

```bash
# QIB HPC production
nextflow run main.nf --input samples.csv -profile qib
# QIB HPC testing
nextflow run main.nf --input samples.csv -profile test,qib
# Local workstation
nextflow run main.nf --input samples.csv -profile local
```

## Parameters

### Required

Parameter | Description
-- | --
--input | Path to samplesheet CSV
-- | -- | --

### Optional (has defaults)

Parameter | Description
-- | --
--outdir | results | Output directory
--use_flye | false | Run Flye before Unicycler
--genome_size | 3m | Expected genome size (for Flye)
--min_illumina_coverage | 30 | Minimum Illumina depth (X)
--min_nanopore_coverage | 20 | Minimum Nanopore depth (X)
--min_read_length | 1000 | Minimum Nanopore read length
--filtlong_keep_percent | 95 | Percent of best reads to keep
-- | -- | --

## Config Files

File | Purpose
-- | --
nextflow.config | Main configuration (params, profiles, includes)
conf/base.config | Per-process resource defaults
conf/slurm.config | Generic SLURM settings
conf/qib.config | QIB-specific SLURM partitions
conf/local.config | Local executor settings
conf/test.config | Reduced resources for testing

### Customising for Your HPC

If your HPC uses different partition names, create a new config file or edit the slurm custom config file and then run pipeline using

```bash
nextflow run main.nf --input samples.csv -profile slurm -c <YOUR_CONFIG>
```





