# Using YPhylo Workbench / 使用工作台

**English** | [中文](#中文)

## English

This page is the current usage index. The complete button-level reference is
the [PDF user manual](https://github.com/Gipsy-The-Sheller/YR-MPE/raw/main/docs/manual/manual.pdf).

### Two ways to work

- **Standalone plugin** — open a single tool from the YRTools sidebar. Load a
  file, set options, run, save the output.
- **YPhylo Workbench** — select typed objects in the workspace and launch a
  tool; the active input is imported, and the result is appended as a new
  workspace object.

### The common plugin window

Most analysis plugins share four tabs:

1. **Input & Parameters** — file/text input, options, batch input and the
   Save-to choice.
2. **Output Preview** — table, tree, matrix, plot or report.
3. **Console** — colour-coded command and stderr/stdout log.
4. **Citation** — citation keys for the tool and YR-MPE.

The bottom bar has **Run**, **Stop**, a progress bar and, when opened from the
workbench, **Import to current platform** / **Send to workspace**.

### Menu map

| Menu | Actions |
|---|---|
| **WORKSPACE** | Select Workspace; Dataset (New, Import partitioned NEXUS, Create by SeqMatrix, Create by SeqDBG, One-Step OrthoFinder); Import Workflow; Workflow Preview |
| **ALIGN** | Open Sequence Files; Align by MAFFT/MUSCLE 5/Clustal Omega/MACSE 2; Trim by TrimAl/GBlocks |
| **MODEL** | ModelFinder; ModelTest-NG; model-parameter estimation |
| **DISTANCE** | ML distance (IQ-TREE 3); uncorrected p-distance; substitution saturation |
| **PHYLOGENY** | IQ-TREE 3; RAxML-NG; MrBayes; PhyloBayes; MPBoot; DecentTree; RF comparison; MiniTracer; IcyTree |
| **SPECIES TREE** | ASTRAL-IV; wASTRAL; CASTER-site; TreeRecs; gCF; sCF; Site Diagnostics; MSC Diagnostics; BEST/MrBayes MSC |
| **CLOCK** | LSD2; MrBayes dating |
| **SELECTION** | Codon Z-test (NG86/YN00); batch dN/dS; IQ-TREE codon MLE |

### Basic single-gene workflow

1. **ALIGN → Open Sequence Files** and import the FASTA.
2. **ALIGN → Align by → MAFFT**. For Sanger reads of unknown orientation, use
   Advanced Parameters → Direction adjustment → `--adjustdirection`.
3. Optionally trim with **TrimAl** `-automated1`.
4. **DISTANCE → Calculate & Plot Substitution Saturation** for nucleotide data.
5. **MODEL → Find Best Substitution Model (ML)** (BIC default).
6. **PHYLOGENY → Maximum Likelihood → IQ-TREE 3** with UFBoot.
7. Inspect the tree in IcyTree; show support under **Style → Internal node
   text → Label**. Root at the outgroup for display.

RAxML-NG is an alternative ML engine for the same alignment; model names are
not identical to IQ-TREE, and the outgroup is applied after inference.

### Multi-locus workflow

1. **WORKSPACE → Dataset → Create by SeqMatrix**; drag sequences into locus
   columns and import the dataset.
2. Align each partition (MAFFT with strand correction for Sanger reads).
3. Trim each partition.
4. **Sequence Concatenator**: concatenate with a partitioned NEXUS charset.
5. **ModelFinder** partition mode: edge-linked proportional (`-p`), edge-linked
   equal (`-q`), edge-unlinked (`-Q`) or topo-unlinked (`-S`).
6. **IQ-TREE 3** with the partition scheme and UFBoot.

### Bayesian workflow

1. Select a persistent workspace.
2. **PHYLOGENY → Bayesian Inference → MrBayes3-MPI-BEAGLE** or
   **PhyloBayes-MPI**.
3. Set model, rate heterogeneity, generations, sampling, runs and chains.
4. Run; inspect the consensus tree in IcyTree.
5. **PHYLOGENY → MCMC Diagnostics (MiniTracer)**; check ESS, trace, density and
   two-chain PSRF. ESS ≥ 200 is green, 100–200 yellow, < 100 red.
6. PhyloBayes: run **bpcomp** under **Compare & Consensus**; `maxdiff < 0.1`
   indicates agreement.

### Species tree and concordance

- **ASTRAL-IV** — standard quartet species tree.
- **wASTRAL** — weighted by support and branch length; **ASTRAL-Hybrid** is a
  wASTRAL preset, not a separate method.
- **gCF/sCF** — concordance factors on a fixed species tree.
- **MSC Diagnostics** — table, overview, simplex and bipartition matrix.
- **TreeRecs** — gene/species reconciliation with duplication/loss events.

### Workspace and provenance

A workspace object is a typed item (sequence, alignment, model, distance,
tree, tree set, chain, table, dataset). Selecting an object marks it active;
the Selected basket can hold multiple objects. The Inspector shows the
forward provenance DAG: input → run → output, including the command and
artifacts. Reopening a workspace restores the same graph.

### Agent bridge and workflow recording

The local bridge uses `commands.jsonl`, `responses.jsonl`, `events.jsonl`,
`control.json` and `READY`. It is token-protected, local-only and exposes no
arbitrary shell. See [Agent bridge](Agent-Bridge) for the action surface and
JSONL workflow format.

## 中文

本页是当前使用索引；完整按钮级说明以 PDF 用户手册为准。工作台的核心是
typed workspace：选择对象后启动工具，输入自动导入，结果作为新对象进入
workspace；Inspector 记录 run 和 provenance。

常用流程：SeqMatrix → MAFFT（Sanger 加 `--adjustdirection`）→ TrimAl →
ModelFinder → IQ-TREE 3；或 MrBayes/PhyloBayes → MiniTracer（ESS/PSRF）→
bpcomp。物种树使用 ASTRAL-IV/wASTRAL，concordance 使用 gCF/sCF/MSC
Diagnostics，基因树调和使用 TreeRecs。
