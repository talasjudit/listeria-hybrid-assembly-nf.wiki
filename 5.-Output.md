The pipeline organises outputs into directories under your specified --outdir (default: results/).

```bash
results/
├── assembly/                    # Final assemblies
│   ├── flye/                    # Flye assemblies (if --use_flye)
│   │   ├── {sample}_flye.fasta
│   │   └── {sample}_flye_info.txt
│   └── unicycler/               # Hybrid assemblies ← MAIN OUTPUT
│       ├── {sample}_assembly.fasta
│       └── {sample}_assembly.gfa
│
├── qc/                          # Quality control outputs
│   ├── fastp/                   # Illumina QC
│   │   ├── {sample}.json
│   │   └── {sample}.html
│   ├── coverage/                # Coverage check reports
│   │   └── {sample}_coverage_report.txt
│   ├── checkm2/                 # Completeness assessment
│   │   └── {sample}_checkm2_report.tsv
│   └── quast/                   # Assembly statistics
│       ├── {sample}_quast/
│       └── report.tsv
│
├── multiqc/                     # Aggregated QC report
│   ├── multiqc_report.html
│   └── multiqc_report_data/
│
└── pipeline_info/               # Execution reports
```