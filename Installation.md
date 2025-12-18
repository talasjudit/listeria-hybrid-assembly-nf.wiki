# Installation

## Prerequisites

- **Nextflow** ≥ 23.04.0
- **Singularity/Apptainer**
- **Git**

## Step 1: Clone Repository

```bash
git clone https://github.com/talasjudit/listeria-hybrid-assembly-nf.git
cd listeria-hybrid-assembly-nf
```

## Step 2: Download Containers

The pipeline uses Singularity containers for all tools. These must be downloaded before running (this design was implemented due to the NBI HPC not having internet access on all nodes.

### On QIB/NBI HPC

```bash
# Switch to software node (has internet access)
software

# Navigate to pipeline directory
cd /path/to/listeria-hybrid-assembly-nf

# Download containers

nextflow run main.nf -entry INSTALL -profile qib
```

### On Other Systems

From any node with internet access:

```bash
nextflow run main.nf -entry INSTALL -profile <YOUR_PROFILE>
```

Containers are downloaded to ./singularity_cache/ by default. To use a custom location:

```bash
nextflow run main.nf -entry INSTALL -profile <YOUR_PROFILE> --singularity_cachedir /path/to/cache
```

## HPC Offline Mode
If your HPC compute nodes don't have internet access, set these environment variables before running the pipeline:

```bash
export NXF_OFFLINE=true
export NXF_DISABLE_REMOTE_LOGS=true
```

You can add these to your .bashrc or SLURM submission script for convenience.
