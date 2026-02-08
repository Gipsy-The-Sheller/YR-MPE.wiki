# Plugins / 插件列表

**English** | [中文](#中文)

---

## English

### Plugin Categories

YR-MPE organizes plugins into functional categories:

- **Sequence Alignment** - Multiple sequence alignment tools
- **Sequence Trimming** - Alignment quality filtering tools
- **Model Selection** - Substitution model selection tools
- **Distance Calculation** - Genetic distance computation
- **Phylogenetics** - Tree construction methods, including **Coalescent Analysis** - Species tree inference.
- **Visualization** - Result viewing and visualization
- **Utilities** - Helper tools and utilities

---

## 中文

### 插件分类

YR-MPE 将插件按功能分类：

- **序列比对** - 多序列比对工具
- **序列修剪** - 比对质量过滤工具
- **模型选择** - 替代模型选择工具
- **距离计算** - 遗传距离计算
- **系统发育** - 树构建方法，包括 **溯祖法** - 物种树推断
- **可视化** - 结果查看和可视化
- **实用工具** - 辅助工具和实用程序

---

## Multiple Sequence Alignment Plugins / 多序列比对插件

YR-MPE provides several popular multiple sequence aligners as listed below:

YR-MPE提供了数种流行的多序列比对器，在下表中列出：

|Name / 名称|Features / 特性|
|:--|:--|
|MAFFT 7|High-accuracy, efficient & robust bulk MSA, with the ability of **automatic sequence direction adjustment**. 准确、高效和稳定的大规模多序列比对器，具备**自动调节序列方向**的能力。|
|Muscle 5|Very fast & accurate iterative multiple sequence aligner. 超快且准确的迭代式多序列比对器。|
|Clustal Omega|The latest version of clustal progressive MSA. Clustal系列渐进式比对器的最新版本。|
|MACSE 2|**Codon aligner** capable of processing errors and frameshifts of CDS. **可处理编码区错误和移码**的**密码子**比对器。|


## Sequence Trimming Plugins / 序列修剪插件

|Name / 名称|Feature / 特性|
|:--|:--|
|TrimAl|**Automated selection** of trimming strategy. 自动选择修剪模式|
|GBlocks|Selection of conserved blocks from multiple alignments, for nucleotide / amino acid / **codon** sequences. 对核苷酸/蛋白质/**密码子**序列进行保守区选择|

For trimmers, YR-MPE provides trimming strategy preview once the task is completed.

一旦修剪任务完成，YR-MPE即提供修剪策略预览。

## Model Selection Plugin / 模型选择插件

YR-MPE selects ModelFinder as its model selection plugin, as it supports various substitution models, partitioned scheme, and fast estimation.

YR-MPE 选择ModelFinder 作为模型选择器。它支持众多替代模型、分区模型方案、快速模型估计。

## Distance Calculation Plugin / 遗传距离计算插件

YR-MPE implements a distance calculation function with IQ-Tree, so that it supports maximum likelihood distance estimation for complex models (e.g. GTR), automatic gamma distribution parameter estimation, capability of complex parameters (e.g. invariable sites [+I] and freerate model [+R]), without the worry of calculation overflow. Cons are the inability to output standard deviations (which is necessary for BioNJ reconstruction), fast bootstrap, and p-distance calculation.

YR-MPE 使用IQ-Tree 实现了遗传距离计算功能，所以它支持复杂替代模型（如GTR）、自动Gamma分布参数估计、复杂参数（如不变位点和FreeRate模型）的遗传距离最大似然估计，且不必担心计算溢出问题。弊端包括无法输出标准差（这对于重建BioNJ树是必要的）、无法超快自举检验、未实现未校准遗传距离的估计。

## Phylogenetics Plugins / 系统发育插件

|Name / 名称|Methodology / 方法学|Feature / 特性|
|:--|:--|:--|
|IQ-Tree 3|Maximum Likelihood (ML) | Efficient and accurate maximum likelihood phylogenetic inference, with the support of ultrafast bootstrap and rapid model selection. 高效、准确的最大似然法系统发育分析，支持超快自举和超快模型选择。|
|MrBayes-MPI[1] -BEAGLE3[2]|Bayesian Inference (BI)| Efficient Bayesian inference with complex modeling schemes. 支持复杂模型方案的高效贝叶斯推断。|
|PhyloBayes-MPI[1]|BI| Bayesian inference with infinite CAT mixture models. 使用无限分割CAT混合模型进行贝叶斯推断。|

[1]:[](####Note_1&2)
[2]:[](####Note_1&2)

* * *

#### Note_1&2

YR-MPE is the **first** phylogenetic platform with BEAGLE & MPI Bayesian inference acceleration support on **x86_64 Windows**.

YR-MPE 是**首个**在**x86_64 Windows系统**支持贝叶斯推断的MPI和BEAGLE加速的系统发育平台。

* * *

for coalescent species tree inference, YR-MPE integrates 2 quartet sampling algorithms:

对于溯祖法物种树推断，YR-MPE 整合了2个四叶树采样算法：

|Name / 名称|Feature / 特性|
|:---|:---|
|CASTER-site|Ultra-fast species tree inference with site-based quartet sampling. 使用位点四叶树采样进行超快物种树推断。|
|ASTRAL-IV|Species tree inference based on gene tree quartet sampling. 使用基因树四叶树采样进行物种树推断。|

## Visualization Plugins / 可视化插件

YR-MPE supports visualization for multiple steps:

|Name / 名称|Description / 描述|
|:---|:---|
|Sequence Viewer|Interactive nucleotide & protein sequence viewer. 交互式核苷酸与蛋白质序列查看器。|
|MiniTracer|Lightweight BI MCMC visualization for convergence diagnostics. 轻量级贝叶斯推断MCMC可视化，用于收敛性诊断。|
|IcyTree|Rapid & interactive phylogenetic tree visualization & manipulation. 快速、交互式系统发育树可视化与操作。|

## Plugin Development / 插件开发

Please refer to [Developer Guide](Developer-guide.md).

参见[开发者指南](Developer-guide.md)。

**Last Updated**: 2026-02-08