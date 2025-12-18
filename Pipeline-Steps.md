## 1. Input Validation

Parses the samplesheet CSV and validates:

File paths exist
Required columns present
Sample names are valid (no spaces)
Files are gzipped FASTQ format

## 2. Illumina QC

Feature | Description
-- | --
Adapter removal | Automatic detection and trimming
Quality filtering | Removes low-quality bases (Q<20)
Length filtering | Removes reads shorter than 50bp
Base correction | Corrects errors in overlapping paired reads

## 3. Nanopore QC
### 3a. Porechop ABI

Removes sequencing adapters from Nanopore reads using ab initio adapter detection.

### 3b. Filtlong

Filters reads by quality score and length:

- Minimum read length: 1000bp (configurable via --min_read_length)
- Keep percent: 95% best reads (configurable via --filtlong_keep_percent)

## 4. Coverage Check
Validates sequencing depth before assembly:

Check | Default Threshold | Parameter
-- | -- | --
Illumina coverage | ≥30X | --min_illumina_coverage
Nanopore coverage | ≥20X | --min_nanopore_coverage


- PASSED: Sample proceeds to assembly
- FAILED: Sample is skipped with a warning (logged in report)

## 5. Assembly

### Standard Mode (default)

Unicycler performs hybrid assembly

### Flye Mode (--use_flye)

Two-step assembly:

Flye: Creates long-read-only assembly from Nanopore reads
Unicycler: Uses Flye assembly as a scaffold

## 6. Assembly QC

- CHECKM2: assesses completeness and contamination of assemblies
- QUAST: calculates assembly statistics
- MULTIQC report: Aggregates all QC outputs into single HTML report

