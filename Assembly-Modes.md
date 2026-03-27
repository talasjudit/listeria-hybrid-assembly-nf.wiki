# Assembly Modes

Select the assembly strategy with `--assembly_mode`. All modes share the same upstream QC steps and downstream QC steps - the mode controls only the assembly and polishing.

## Choosing a mode

| Factor | `unicycler` | `flye_unicycler` | `flye_polypolish` |
|--------|-------------|------------------|-------------------|
| Genome complexity | Standard | Complex repeats | Complex repeats; Unicycler cannot circularise |
| Nanopore quality | Q10+ | Q15+ preferred | Q15+ |
| Nanopore coverage | ≥ 20x | ≥ 50x | ≥ 50x |
| Compute time | 2–8 h | 6–14 h | 6–14 h |
| Reference needed | No | No | No (optional, enables dnadiff QC) |

**Start with `unicycler`.** If samples fail to circularise (check `results/qc/unicycler/circularity/`), re-run with `--assembly_mode flye_polypolish`.

## Why three modes exist

Four samples (BL86-009, BL86-012, BL87-019, BL87-023) failed Unicycler circularisation due to high-copy-number repeats preventing the SPAdes graph from bridging. Flye, which uses a repeat graph, circularised all four cleanly. This motivated the three-mode design. `flye_unicycler` (Flye scaffold → Unicycler polish) gave little improvement over Flye alone for these cases; `flye_polypolish` gave the cleanest results.

---

## `unicycler` (default)

Unicycler builds a short-read assembly graph from Illumina reads, uses Nanopore reads to bridge contigs and resolve repeats, then polishes with Illumina reads.

```bash
nextflow run main.nf \
    --input samplesheet.csv \
    --outdir results \
    -profile singularity,slurm
```

**Typical results for Listeria:** 1–5 contigs; chromosome often circularised; N50 up to complete chromosome.

---

## `flye_unicycler`

Flye assembles Nanopore reads into a draft using a repeat graph. Unicycler then receives this as a scaffold (`--existing_long_read_assembly`) and applies Illumina polishing. Circularity is checked at both the Flye draft stage and after Unicycler.

```bash
nextflow run main.nf \
    --input samplesheet.csv \
    --outdir results \
    --assembly_mode flye_unicycler \
    --genome_size 3m \
    -profile singularity,slurm
```

**Typical results for Listeria:** 1–10 contigs; circularised chromosome; N50 up to complete chromosome.

---

## `flye_polypolish`

Flye assembles Nanopore reads. BWA aligns Illumina R1 and R2 reads **independently** against the Flye assembly (required by Polypolish). Polypolish corrects base-level errors. If `--reference` is provided, dnadiff runs twice (Flye draft vs reference, Polypolish output vs reference) and a polishing summary reports IMPROVED / UNCHANGED / WORSE per sample.

```bash
nextflow run main.nf \
    --input samplesheet.csv \
    --outdir results \
    --assembly_mode flye_polypolish \
    --genome_size 3m \
    --reference /path/to/reference.fasta \
    -profile singularity,slurm
```

`--reference` is optional. Without it, dnadiff and polishing summary are skipped.

**Typical results for Listeria:** Single circularised chromosome + plasmid(s) if present; N50 up to complete chromosome.

---

## Notes

**dnaapler is applied to all modes.** Unicycler does its own dnaA rotation, but on the `flye_unicycler` path it may skip this when receiving an existing assembly. Applying dnaapler uniformly ensures consistent output orientation regardless of mode.

**Circularity check does not gate the pipeline.** All samples continue to dnaapler regardless. A warning is printed to the Nextflow log for any sample with a large linear contig (≥ 500 kb). Check `results/qc/{assembly_mode}/circularity/` for per-sample reports.
