# Case studies / 案例

**English** | [中文](#中文)

## English

The [case studies PDF](https://github.com/Gipsy-The-Sheller/YR-MPE/raw/main/docs/cases/cases.pdf)
contains nine worked examples. Each chapter states the question, data,
pre-run checks, steps, parameter rationale, expected output, interpretation
and pitfalls. The input data are in
[`examples/cases/`](https://github.com/Gipsy-The-Sheller/YR-MPE/tree/main/examples/cases),
with a README recording provenance and reproduction commands.

| # | Case | Data |
|---|---|---|
| 1 | Single-gene maximum-likelihood phylogeny (ITS2) | 25 GenBank ITS2 sequences; MAFFT `--adjustdirection`, TrimAl, ModelFinder, IQ-TREE 3, IcyTree. RAxML-NG is an alternative ML engine in §1.4.1. |
| 2 | Concatenated multi-gene phylogeny from Sanger amplicons | 12 taxa, 18S/ITS/28S; SeqMatrix, MAFFT strand correction, partition model, IQ-TREE 3 |
| 3 | Comparative organelle genomics | Four annotated chloroplast genomes; SeqDBG gene statistics/Sankey, plus the One-Step OrthoFinder route |
| 4 | Distance-based phylogeny | ITS2 p-distance/ML distance, saturation, BIONJ; negative-branch caveat and DecentTree fallback |
| 5 | Bayesian inference with MrBayes | `locus001.nex`, two runs, MiniTracer trace/density/ESS/PSRF |
| 6 | Inferring deep evolution with infinite mixture models | `prmA.phy`, PhyloBayes infinite CAT, `bpcomp` |
| 7 | Species tree, concordance factors and reconciliation | 10-taxon ILS species tree, 150 gene trees, gCF/sCF/MSC diagnostics, TreeRecs |
| 8 | Molecular dating | Simulated six-taxon tree, LSD2 root calibration, dated NEXUS; MrBayes dating alternative |
| 9 | Selection analysis | Four-sequence codon alignment, NG86/YN00, Z-test table/matrix, batch MLE |

### Figure highlights

- SeqMatrix blue/red states: `docs/manual/figures/case_seqmatrix_colors.png`
- ITS2 single-gene workflow: `docs/cases/figures/case_single_gene.png`
- Species tree + simplex + TreeRecs: `docs/cases/figures/case_species_tree.png`
- MrBayes MiniTracer/PSRF: `docs/cases/figures/case_mrbayes.png`

## 中文

PDF case studies 共 9 章：单基因 ITS2、Sanger 多位点、细胞器比较、距离法、
MrBayes、PhyloBayes infinite CAT、物种树/concordance/TreeRecs、dating 和
selection。每章包含问题、数据、步骤、参数理由、预期输出、解释和 pitfalls。
数据在 `examples/cases/`，按目录和 README 可复现。
