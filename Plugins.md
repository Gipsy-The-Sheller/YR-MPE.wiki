# Plugins / 插件清单

**English** | [中文](#中文)

## English

YR-MPE v1.2.0 documents 41 plugins in eight menu groups. The PDF
[tool reference](https://github.com/Gipsy-The-Sheller/YR-MPE/raw/main/docs/manual/tool-reference.pdf)
is generated from the same skill files and is the authoritative per-plugin
reference.

### WORKSPACE — data and datasets

| Plugin | Purpose |
|---|---|
| SeqMatrix | Drag-and-drop taxon × locus matrix; NCBI accession download; partition export |
| SeqDBG | Annotated organelle genome graph, gene statistics, Sankey, standardisation and dataset export |
| Sequence Concatenator | Concatenate alignments with a NEXUS charset |
| TreeMerger | Merge Newick gene-tree files |
| One-Step OrthoFinder | GBFF/GB → proteomes/CDS → OrthoFinder → single-copy orthogroups |
| Workflow Runner | Compile and execute a JSONL workflow; rebind placeholders and collect typed outputs |

### ALIGN — alignment and trimming

| Plugin | Purpose |
|---|---|
| MAFFT | Nucleotide/protein alignment; `--adjustdirection` and accurate strand correction |
| MUSCLE 5 | Fast alignments, including large datasets |
| Clustal Omega | General nucleotide/protein alignment |
| MACSE 2 | Codon-aware CDS alignment; frameshift and stop-codon handling |
| TrimAl | Automated/gappy/strict trimming |
| GBlocks | Block-based trimming |
| Sequence Viewer | Coloured alignment viewer with editing/navigation |

### MODEL and DISTANCE

| Plugin | Purpose |
|---|---|
| ModelFinder | IQ-TREE model selection, including partition mode |
| ModelTest-NG | Alternative model selection |
| Model parameters | Estimate model parameters |
| ML distance | IQ-TREE pairwise ML distance matrix |
| Uncorrected distance | p-distance with gap/substitution rules |
| Substitution saturation | BaCoCa C-value and Ti/Tv vs p-distance |

### PHYLOGENY

| Plugin | Purpose |
|---|---|
| IQ-TREE 3 | ML tree, partition models, UFBoot/SH-aLRT/aBayes |
| RAxML-NG | ML tree with RAxML-NG model names and bootstrap |
| MrBayes-MPI-BEAGLE | Bayesian inference with MPI + BEAGLE |
| PhyloBayes-MPI | Infinite/finite CAT, gamma, bpcomp |
| MPBoot | Maximum parsimony with ultrafast bootstrap |
| DecentTree | NJ/BIONJ distance trees |
| RF comparison | Pairwise/all-to-all Robinson–Foulds |
| MiniTracer | Trace, ESS, HPD, density, skyline, two-chain PSRF |
| IcyTree | Interactive tree viewer |

### SPECIES TREE and concordance

| Plugin | Purpose |
|---|---|
| ASTRAL-IV | Standard quartet species tree |
| wASTRAL | Weighted ASTRAL; ASTRAL-Hybrid is a wASTRAL preset |
| CASTER-site | Site-based species tree |
| TreeRecs | Gene/species reconciliation with SVG events |
| gCF | Gene concordance factors |
| sCF | Likelihood site concordance factors |
| Site Diagnostics | sCF + CASTER q1–q3 |
| MSC Diagnostics | gCF + ASTER CU, simplex and bipartition |
| BEST/MrBayes MSC | MrBayes multispecies-coalescent configuration |

### CLOCK and SELECTION

| Plugin | Purpose |
|---|---|
| LSD2 | Least-squares dating with tip/node calibrations |
| MrBayes dating | Strict/relaxed clock dating mode |
| Codon Z-test | NG86/YN00 pairwise dN/dS and Z-test |
| Batch dN/dS | Counting and IQ-TREE codon MLE |
| CodeML/HyPhy | Planned placeholder, not wired |

### Status notes

- Bundled ASTER reports **v1.24**; ASTER2 is not part of v1.1.0.
- ASTRAL-Pro 3 is not exposed.
- MCMCTree and IQ2MC are not wired; use the external PAML workflow.
- CodeML/HyPhy site and branch-site models are placeholders.
- DecentTree can fail on particular matrices; use the IQ-TREE NJ fallback.

## 中文

v1.2.0 记录 41 个插件，按 WORKSPACE、ALIGN、MODEL、DISTANCE、PHYLOGENY、
SPECIES TREE、CLOCK、SELECTION 八组组织。完整参数和 GUI/CLI 映射见 PDF
tool reference。当前 ASTER 仍为 v1.24；ASTER2、MCMCTree/IQ2MC、CodeML/HyPhy
尚未接入。
