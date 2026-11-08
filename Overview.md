# Project Overview / 项目概述

**English** | [中文](#中文)

## English

### What YR-MPE is

**YR-MPE** is a collection of molecular phylogenetics and evolution plugins
for [YRTools](https://github.com/Gipsy-The-Sheller/YRTools). It wraps
alignment, trimming, model selection, distance, maximum-likelihood, Bayesian,
species-tree, dating, selection and visualization tools behind one plugin
contract.

**YPhylo Workbench** is the integrated environment inside YR-MPE. It adds:

- a persistent, typed workspace (alignment, model, distance matrix, tree, tree
  set, chain, table, dataset);
- a provenance graph linking every output to its run, inputs and command;
- a selection model (active, multi-selection, Selected basket) and type-aware
  tool recommendations;
- a local agent bridge and a JSONL workflow compiler.

YR-MPE is the plugin package; YPhylo Workbench is the workbench component. The
paper title uses YR-MPE.

### Design principles

1. **Modularity.** One method per plugin. A repository update can be released
   without recompiling the workbench.
2. **Typed hand-off.** A plugin consumes and produces workspace objects, not
   implicit filename conventions.
3. **Provenance.** Every run records inputs, parameters, command, output paths
   and version metadata.
4. **One semantic surface.** GUI clicks, workflow steps and agent commands
   reach the same handler.
5. **Windows-first packaging.** Verified x86_64 Windows builds are bundled for
   tools that are normally UNIX-only.

### What is in v1.1.0

- **Data management:** SeqMatrix, SeqDBG, Sequence Concatenator, TreeMerger,
  One-Step OrthoFinder.
- **Alignment:** MAFFT, MUSCLE 5, Clustal Omega, MACSE 2, TrimAl, GBlocks,
  Sequence Viewer.
- **Models and distances:** ModelFinder, ModelTest-NG, ML distance,
  p-distance, substitution saturation, DecentTree.
- **Tree inference:** IQ-TREE 3, RAxML-NG, MrBayes-MPI-BEAGLE, PhyloBayes-MPI,
  MPBoot.
- **Species tree and concordance:** ASTRAL-IV, wASTRAL, CASTER-site, TreeRecs,
  gCF, sCF, Site Diagnostics, MSC Diagnostics, BEST/MrBayes MSC.
- **Dating:** LSD2, MrBayes dating.
- **Selection:** codon Z-test (NG86/YN00), batch dN/dS, IQ-TREE codon MLE.
- **Visualization:** IcyTree, MiniTracer, sequence viewer, distance and
  concordance previews.

### Scope and limitations

YR-MPE is a research workbench, not a replacement for the individual analysis
programs. See [Status and limitations](https://github.com/Gipsy-The-Sheller/YR-MPE#status-and-limitations)
for the current boundaries: ASTER v1.24 rather than ASTER2, no general
workflow executor yet, and MCMCTree/IQ2MC, CodeML and HyPhy not wired.

### Documentation

- [User manual](https://github.com/Gipsy-The-Sheller/YR-MPE/raw/main/docs/manual/manual.pdf)
- [Case studies](https://github.com/Gipsy-The-Sheller/YR-MPE/raw/main/docs/cases/cases.pdf)
- [Tool reference](https://github.com/Gipsy-The-Sheller/YR-MPE/raw/main/docs/manual/tool-reference.pdf)
- [Agent bridge](Agent-Bridge)
- [Architecture](Architecture)

## 中文

**YR-MPE** 是 YRTools 的分子系统发育与进化插件集；**YPhylo Workbench**
是其中的集成工作台，提供类型化 workspace、provenance、选择篮、agent
文件桥和 JSONL workflow 编译。

v1.1.0 覆盖数据管理、比对/修剪、模型与距离、ML/BI、物种树与 concordance、
dating、selection 和可视化。当前 ASTER 仍为 v1.24，通用 workflow executor
尚未完成，MCMCTree/IQ2MC、CodeML/HyPhy 尚未接入。

完整说明见 PDF 用户手册与 case studies。
