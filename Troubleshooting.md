# Troubleshooting

## Inspecting failed processes

When a process fails, Nextflow prints the work directory hash. Navigate to that directory to find the logs:

```bash
# Find the work directory for a failed process
nextflow log <run-name> -f name,status,workdir | grep FAILED

# Examine the logs
cat work/ab/cdef1234567890/.command.log   # stdout
cat work/ab/cdef1234567890/.command.err   # stderr
cat work/ab/cdef1234567890/.command.sh    # exact command that ran
```

The `.nextflow.log` in the launch directory also contains a summary of failures:

```bash
grep -i "error\|warn\|fail" .nextflow.log
```

---

## Pipeline won't start

### Samplesheet validation fails

```
ERROR ~ Validation of pipeline parameters failed!
```

Check:
- The file exists and is valid CSV
- The header row is present with the exact column names: `sample`, `nanopore`, `illumina_1`, `illumina_2`
- All file paths are absolute
- All files referenced in the samplesheet exist on disk
- Sample names are unique and contain no spaces

```bash
# Quick check — list any missing files
for file in $(tail -n +2 samplesheet.csv | cut -d',' -f2-4 | tr ',' '\n'); do
    [ ! -f "$file" ] && echo "Missing: $file"
done
```

### Container not found

```
FATAL: Unable to open image file: /path/to/container.sif
```

Run the `INSTALL` workflow first:

```bash
nextflow run main.nf -entry INSTALL -profile singularity \
    --singularity_cachedir /path/to/singularity_cachedir
```

Then verify the SIF files exist:

```bash
ls /path/to/singularity_cachedir/*.sif
```

Ensure `--singularity_cachedir` in your pipeline run command points to the same directory.

---

## Coverage check fails — all samples excluded

If all samples fail the coverage gate, no assembly output will be produced. The pipeline completes without error but `results/assembly/` will be empty.

Check `results/qc/coverage/` for per-sample reports showing actual vs required coverage:

```bash
cat results/qc/coverage/*.txt
```

Options:
- Lower the thresholds: `--min_illumina_coverage 20 --min_nanopore_coverage 10`
- Check whether `--genome_size` is set correctly (coverage is calculated relative to genome size)
- Verify the correct FASTQ files are in the samplesheet — wrong files are a common cause

---

## Assembly fails

### Out of memory

```
Process requirement exceeds available memory -- req: 32 GB; avail: 16 GB
```

Increase the memory cap:

```bash
--max_memory 256.GB
```

If running on HPC, check that the SLURM partition has nodes with sufficient RAM. Flye and Unicycler are the memory-intensive steps (32–64 GB typical for Listeria).

### Timeout

```
Process exceeded running time limit -- time: 24h
```

Increase the time limit:

```bash
--max_time 48.h
```

Check that you are submitting to a SLURM partition whose wall time limit is at least as long as `--max_time`. On QIB HPC the `qib-compute` partition is used by default.

### Assembly produces no output

Check `.command.err` in the work directory for the assembly process. Common causes:
- Nanopore reads too short or too few after Filtlong filtering — check `results/qc/filtlong/` logs
- Unicycler SPAdes graph build failed — look for SPAdes errors in `SAMPLE_unicycler.log`
- Flye could not estimate coverage — verify `--genome_size` is correct

---

## Poor assembly quality

### Low completeness (CheckM2 < 90%)

Check sequencing coverage in the FastP and Filtlong reports. For reliable Listeria assemblies: ≥ 30x Illumina, ≥ 20x Nanopore (pipeline defaults). Higher coverage (50x+) improves results with Flye-based modes.

If coverage is adequate, try switching to `flye_polypolish` mode.

### Fragmented assembly (many contigs, low N50)

Likely caused by insufficient or low-quality Nanopore reads. Check:
- Nanopore read length distribution in the Filtlong log
- Whether coverage passed the gate with significant margin or barely

Options:
- Increase `--min_read_length` to discard short reads and keep only longer ones
- Switch to `flye_unicycler` or `flye_polypolish` mode — Flye's repeat graph handles complex regions better than the Unicycler SPAdes approach
- Reduce `--filtlong_keep_percent` slightly to retain more reads if coverage is marginal

### High contamination (CheckM2 > 5%)

This is a sample quality issue rather than a pipeline issue. Check the FastP reports for unexpected adapter sequences or read length distributions. Contamination at this level typically requires re-extraction or re-sequencing.

### Chromosome not circularised

Check the circularity report in `results/qc/{assembly_mode}/circularity/`. If the Unicycler report shows a `# Status: WARNING` for a large linear contig, consider switching to `flye_polypolish` mode for those samples — this is the scenario the mode was designed for (see [Assembly Modes](Assembly-Modes#why-three-modes-exist)).

---

## When to switch assembly mode

| Observation | Action |
|-------------|--------|
| Large contig linear in unicycler mode | Re-run affected samples with `--assembly_mode flye_polypolish` |
| Flye circularises but Unicycler does not (flye_unicycler mode) | Switch to `flye_polypolish` |
| polishing_summary shows WORSE for some samples | Check dnadiff reports; may indicate reference mismatch rather than polishing failure |
| Low N50 in all modes | Check read quality; may require re-sequencing with longer reads |

When switching modes, use `-resume` to avoid re-running QC and read filtering:

```bash
nextflow run main.nf \
    --input samplesheet.csv \
    --outdir results \
    --assembly_mode flye_polypolish \
    --genome_size 3m \
    -profile singularity,slurm \
    -resume
```
