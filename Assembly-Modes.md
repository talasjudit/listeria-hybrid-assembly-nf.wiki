# Assembly Modes

The pipeline implements three assembly strategies, selected with `--assembly_mode`. All modes share the same upstream QC steps (FastP, Porechop ABI, Filtlong, coverage check) and the same downstream steps (circularity check, dnaapler reorientation, CheckM2, QUAST, MultiQC). The mode controls only the assembly and polishing steps in between.

## Why three modes exist

During development, four samples (BL86-009, BL86-012, BL87-019, BL87-023) failed Unicycler circularisation. Investigation showed that high-copy-number repeats in the SPAdes short-read assembly graph prevented Unicycler from bridging and circularising the chromosome. Flye, which uses a repeat graph instead of a de Bruijn graph, circularised all four cleanly. This motivated the addition of `flye_unicycler` and `flye_polypolish` modes.

`flye_unicycler` (Flye scaffold → Unicycler polish) gave little improvement over Flye alone for these cases. `flye_polypolish` (Flye assembly → Polypolish Illumina correction) produced the cleanest results and is the recommended mode when Unicycler cannot circularise.

## Mode 1: `unicycler` (default)

### What it does

1. Unicycler builds a short-read assembly graph from Illumina reads (SPAdes)
2. Nanopore reads bridge contigs and resolve repeats
3. Illumina reads polish the final assembly
4. dnaapler reorients the chromosome to start at the dnaA gene

### Command

```bash
nextflow run main.nf \
    --input samplesheet.csv \
    --outdir results \
    -profile singularity,slurm
```

### When to use

- Standard bacterial isolate genomes without complex high-copy-number repeats
- Illumina coverage ≥ 30x, Nanopore coverage ≥ 20x (pipeline defaults)
- Nanopore read quality Q10+

### Typical results for Listeria

- 1–5 contigs; chromosome often circularised
- N50: 100 kb to complete chromosome

---

## Mode 2: `flye_unicycler`

### What it does

1. Flye assembles Nanopore long reads into a draft assembly, resolving complex repeats using a repeat graph
2. Unicycler uses the Flye assembly as a scaffold (`--existing_long_read_assembly`) and applies Illumina polishing
3. dnaapler reorients the chromosome

Circularity is checked at both the Flye draft stage and after Unicycler, so you can see whether Flye circularised the genome and whether Unicycler preserved that circularity.

### Command

```bash
nextflow run main.nf \
    --input samplesheet.csv \
    --outdir results \
    --assembly_mode flye_unicycler \
    --genome_size 3m \
    -profile singularity,slurm
```

### When to use

- Unicycler fails to circularise in `unicycler` mode
- Nanopore read quality Q15+, coverage ≥ 50x
- Maximum contiguity is the goal

### Typical results for Listeria

- 1–10 contigs; circularised chromosome
- N50: complete chromosome

---

## Mode 3: `flye_polypolish`

### What it does

1. Flye assembles Nanopore reads into a circularised draft
2. BWA aligns Illumina R1 and R2 reads independently against the Flye assembly
3. Polypolish corrects base-level errors using the independent Illumina alignments
4. dnaapler reorients the chromosome
5. If `--reference` is provided: dnadiff runs twice (Flye draft vs reference, Polypolish output vs reference) and `polishing_summary` produces a before/after TSV with IMPROVED / UNCHANGED / WORSE status per sample

### Command

```bash
nextflow run main.nf \
    --input samplesheet.csv \
    --outdir results \
    --assembly_mode flye_polypolish \
    --genome_size 3m \
    --reference /path/to/reference.fasta \
    -profile singularity,slurm
```

`--reference` is optional. Without it, the dnadiff and polishing summary steps are skipped.

### When to use

- Unicycler cannot circularise even with a Flye scaffold (`flye_unicycler` mode does not improve things)
- High-quality Nanopore data (Q15+, ≥ 50x coverage)
- A validated reference genome is available for polishing QC

### Typical results for Listeria

- Single circularised chromosome + plasmid(s) if present
- N50: complete chromosome

---

## Choosing a mode

| Factor | `unicycler` | `flye_unicycler` | `flye_polypolish` |
|--------|-------------|------------------|-------------------|
| Genome complexity | Simple / average | Complex repeats | Complex repeats; Unicycler cannot circularise |
| Nanopore quality | Q10+ | Q15+ preferred | Q15+ |
| Nanopore coverage | ≥ 20x | ≥ 50x | ≥ 50x |
| Compute time | 2–8 h | 6–14 h | 6–14 h |
| Reference required | No | No | No (optional for dnadiff QC) |
| Post-assembly rotation | dnaapler | dnaapler | dnaapler |
| Reference comparison QC | — | — | dnadiff × 2 + polishing summary (optional) |

**Recommended starting point:** Run `unicycler` first. If any samples fail to circularise (check `results/qc/unicycler/circularity/`), re-run those samples with `--assembly_mode flye_polypolish`.

## Notes

### dnaapler applied to all modes

Unicycler performs its own dnaA reorientation internally, but on the `flye_unicycler` path Unicycler receives an existing assembly and may skip rotation. Applying dnaapler to all three modes ensures uniform output orientation regardless of which assembler was used.

### dnadiff and polishing_summary

These steps only run in `flye_polypolish` mode when `--reference` is provided. dnadiff runs twice — once on the Flye draft and once on the Polypolish output — so you can quantify what Polypolish actually improved. The polishing summary reports IMPROVED if total variants (SNPs + indels) decreased after polishing relative to the reference.

### Circularity check is not a gate

The circularity check reports whether contigs are circular but does not stop the pipeline. All samples continue to dnaapler regardless. A warning is printed to the Nextflow log for any sample with a large linear contig (≥ 500 kb). Check `results/qc/{assembly_mode}/circularity/` for the per-sample TSV reports.
