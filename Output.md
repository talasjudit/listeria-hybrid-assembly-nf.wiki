# Output

## Directory structure

All assembly-mode-dependent outputs are published under a `{assembly_mode}/` subdirectory. This means results from different modes coexist safely in the same `--outdir`. Re-running with a different `--assembly_mode` and `-resume` will use cached preprocessing results and only re-execute assembly and downstream steps.

```
results/
├── qc/
│   ├── fastp/                          # Illumina QC reports (all modes)
│   ├── porechop/                       # Nanopore adapter trimming logs (all modes)
│   ├── filtlong/                       # Nanopore quality filtering logs (all modes)
│   ├── coverage/                       # Coverage gate reports (all modes)
│   ├── unicycler/
│   │   ├── circularity/                # Circularity reports (unicycler mode)
│   │   ├── checkm2/
│   │   ├── quast/
│   │   └── multiqc/
│   ├── flye_unicycler/
│   │   ├── circularity/                # Circularity reports (flye_unicycler mode)
│   │   ├── checkm2/
│   │   ├── quast/
│   │   └── multiqc/
│   └── flye_polypolish/
│       ├── circularity/                # Circularity reports (flye_polypolish mode)
│       ├── dnadiff/                    # Reference comparison (--reference only)
│       ├── checkm2/
│       ├── quast/
│       └── multiqc/
├── assembly/
│   ├── unicycler/
│   │   ├── unicycler/                  # Unicycler graph + log
│   │   └── SAMPLE_dnaapler.fasta       # Final assembly
│   ├── flye_unicycler/
│   │   ├── flye/                       # Flye info + log
│   │   ├── unicycler/                  # Unicycler graph + log
│   │   └── SAMPLE_dnaapler.fasta       # Final assembly
│   └── flye_polypolish/
│       ├── flye/                       # Flye info + log
│       ├── polypolish/                 # Polypolish log
│       └── SAMPLE_dnaapler.fasta       # Final assembly
└── pipeline_info/                      # Nextflow execution reports
```

**The final assembly for each sample is always:**
```
results/assembly/{assembly_mode}/SAMPLE_dnaapler.fasta
```

Intermediate FASTAs (Flye draft, Unicycler output, Polypolish output) are **not published**. They remain in the Nextflow `work/` directory and can be recovered with `nextflow log <run-name> -f workdir` if needed.

---

## Per-tool output descriptions

### FastP — Illumina QC

**Path:** `results/qc/fastp/`

One JSON and one HTML report per sample. The HTML report shows read quality, adapter content, and filtering statistics. Both formats are collected by MultiQC.

### Porechop ABI — Nanopore adapter trimming

**Path:** `results/qc/porechop/`

One log file per sample. Shows reads processed and adapters detected and removed. Collected by MultiQC.

### Filtlong — Nanopore quality filtering

**Path:** `results/qc/filtlong/`

One log file per sample. Shows reads kept and bases retained after filtering. Collected by MultiQC.

### Coverage check

**Path:** `results/qc/coverage/`

One text report per sample stating PASSED or FAILED against the coverage thresholds (`--min_illumina_coverage`, `--min_nanopore_coverage`). Samples that fail are excluded from assembly with a warning in the pipeline log.

### Circularity check

**Path:** `results/qc/{assembly_mode}/circularity/`

Reports produced depend on the assembly mode:

| Mode | Reports per sample |
|------|--------------------|
| `unicycler` | `SAMPLE_unicycler_circularity_mqc.tsv` |
| `flye_unicycler` | `SAMPLE_flye_draft_circularity_mqc.tsv` + `SAMPLE_unicycler_circularity_mqc.tsv` |
| `flye_polypolish` | `SAMPLE_flye_draft_circularity_mqc.tsv` |

Each TSV has columns `sample`, `source`, `contig`, `length_bp`, `circular` — one row per contig. The final line is a comment (`# Status: PASSED` or `# Status: WARNING`) indicating whether any large contig (≥ 500 kb) is linear. Warnings are also printed to the Nextflow log at runtime.

The circularity check is informational only - it does not gate the pipeline.

### Flye — long-read assembly info and log

**Path:** `results/assembly/{assembly_mode}/flye/`

Present in `flye_unicycler` and `flye_polypolish` modes only.

| File | Contents |
|------|----------|
| `SAMPLE_flye_info.txt` | Contig table: length, coverage, circularity (Y/N), repeat status |
| `SAMPLE_flye.log` | Assembly log |

The Flye FASTA is not published (intermediate file).

### Unicycler — assembly graph and log

**Path:** `results/assembly/{assembly_mode}/unicycler/`

Present in `unicycler` and `flye_unicycler` modes only.

| File | Contents |
|------|----------|
| `SAMPLE_unicycler_graph.gfa` | Assembly graph (useful for inspecting assembly structure) |
| `SAMPLE_unicycler.log` | Assembly log |

The Unicycler FASTA is not published; the final assembly is the dnaapler output.

### Polypolish — polishing log

**Path:** `results/assembly/flye_polypolish/polypolish/`

Present in `flye_polypolish` mode only.

| File | Contents |
|------|----------|
| `SAMPLE_polypolish.log` | Polishing log |

The Polypolish FASTA is not published; the final assembly is the dnaapler output.

### dnaapler — final assembly

**Path:** `results/assembly/{assembly_mode}/`

The final reoriented assembly for all modes. Use this file for all downstream analysis.

| File | Contents |
|------|----------|
| `SAMPLE_dnaapler.fasta` | Final assembly, chromosome oriented to start at dnaA |
| `SAMPLE_dnaapler.log` | Reorientation log |

### CheckM2 — assembly completeness

**Path:** `results/qc/{assembly_mode}/checkm2/`

| File | Contents |
|------|----------|
| `SAMPLE_checkm2_summary.tsv` | Completeness and contamination estimates |
| `SAMPLE_checkm2.log` | Analysis log |

| Metric | Good | Acceptable | Problematic |
|--------|------|------------|-------------|
| Completeness | > 95% | 90–95% | < 80% |
| Contamination | < 2% | 2–5% | > 5% |

### QUAST — assembly statistics

**Path:** `results/qc/{assembly_mode}/quast/`

| File | Contents |
|------|----------|
| `SAMPLE_quast_summary.tsv` | Assembly statistics table |
| `SAMPLE_quast/report.html` | Interactive HTML report |
| `SAMPLE_quast/icarus.html` | Icarus contig viewer |
| `SAMPLE_quast.log` | Analysis log |

Key metrics: # contigs, total length, N50, largest contig, GC (%).

### dnadiff — reference comparison and polishing summary

**Path:** `results/qc/flye_polypolish/dnadiff/`

Present only when `--assembly_mode flye_polypolish` and `--reference` are both provided. dnadiff runs twice: Flye draft vs reference, and Polypolish output vs reference.

| File | Contents |
|------|----------|
| `SAMPLE_flye_draft.report` | MUMmer dnadiff report (Flye draft vs reference) |
| `SAMPLE_flye_draft_dnadiff_mqc.tsv` | MultiQC table (identity, aligned %, SNPs, indels) |
| `SAMPLE_polypolish.report` | MUMmer dnadiff report (Polypolish output vs reference) |
| `SAMPLE_polypolish_dnadiff_mqc.tsv` | MultiQC table (identity, aligned %, SNPs, indels) |
| `SAMPLE_polishing_summary_mqc.tsv` | Before/after comparison — IMPROVED / UNCHANGED / WORSE status |

IMPROVED means Polypolish reduced total variant count (SNPs + indels) relative to the reference.

### MultiQC — aggregated report

**Path:** `results/qc/{assembly_mode}/multiqc/`

| File | Contents |
|------|----------|
| `multiqc_report.html` | Interactive aggregated report — open this first |
| `multiqc_report_data/` | Raw data behind the report |

The report aggregates: FastP, Filtlong, QUAST, CheckM2, circularity check, and (in `flye_polypolish` mode with `--reference`) dnadiff × 2 and polishing summary.

### Pipeline info

**Path:** `results/pipeline_info/`

| File | Contents |
|------|----------|
| `execution_timeline.html` | Timeline of all processes |
| `execution_report.html` | Resource usage summary |
| `execution_trace.txt` | Detailed trace log |
| `pipeline_dag.svg` | Workflow diagram |

---

## Post-run checklist

- All samples present as `results/assembly/{assembly_mode}/SAMPLE_dnaapler.fasta`
- All circularity reports show `# Status: PASSED`
- CheckM2 completeness > 90%, contamination < 5% for all samples
- QUAST N50 and total length consistent with expected genome size (~3 Mb for Listeria)
- For `flye_polypolish` with `--reference`: polishing summary shows IMPROVED for all samples
- No failed processes in `results/pipeline_info/execution_trace.txt`
