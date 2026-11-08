> **Legacy page.** This tutorial predates YR-MPE v1.1.0. For the current interface, menu names and screenshots use the [user manual](https://github.com/Gipsy-The-Sheller/YR-MPE/raw/main/docs/manual/manual.pdf) and [case studies](https://github.com/Gipsy-The-Sheller/YR-MPE/raw/main/docs/cases/cases.pdf).

# Tutorial: Apply a Mixture Modelling Scheme with PhyloBayes-MPI

## 教程：使用PhyloBayes进行混合替代模型分析

[English](#English) | [中文](#中文)

## English

> [!NOTE]
> To learn more about Bayesian Inference, switch to MrBayes tutorial.

A dataset's sites may differ in substitution modes (e.g. different codon positions or protein domain structures), resulting in heterogeneous Q matrices. Under such circumstances, accurate phylogenies can be reconstructed with partition models, or (especially for amino acid sequences) mixture models like CAT model. This tutorial uses the infinite CAT model in PhyloBayes-MPI to reconstruct the phylogeny of a protein sequence dataset.

> [!NOTE]
>
> There is a tutorial at *Phylogenetics in the Genomic Era*, chapter 1.5.
>
> Owing to the license (CC BY-NC-ND) of the book, the author therefore cannot excerpt and distribute any part of the chapter content, but write a new one. You may learn more about CAT model, and performing PhyloBayes in command line, in that chapter.
>
> The original chapter is cited as below:
>
> Nicolas Lartillot. PhyloBayes: Bayesian Phylogenetics Using Site-heterogeneous Models. Scornavacca, Celine; Delsuc, Frédéric; Galtier, Nicolas. Phylogenetics in the Genomic Era, No commercial publisher | Authors open access book, pp.1.5:1--1.5:16, 2020. ⟨hal-02535342⟩. [**link**](https://inria.hal.science/PGE/hal-02535342)

### 1. Preparation

This tutorial uses one of PhyloBayes official dataset. The aligned phylip file can be downloaded from [PhyloBayes github repository](https://github.com/bayesiancook/pbmpi/blob/master/data/model_fit_examples/ef2.ali). Therefore, this tutorial will skip the data preparation steps of multiple sequence alignment and trimming.

Bayesian inference phylogenies output a lot of intermediate results essential to MCMC diagnostics. Therefore, `YR-MPEA` does not enable Bayesian inferences in temporay mode. To run Bayesian inferences, configure a workspace directory by `WORKSPACE` -> `Select workspace` -> `Select folder`. Or you will be warned and forced to have it done when open `MrBayes` or `PhyloBayes` plugin.

You can import the phylip file to `YR-MPEA` by `ALIGN` -> `Open sequence files...`. Once imported, a file icon will appear at the centre workspace plate of `YR-MPEA`.

If you need to analyze multiple partitions, create a new dataset by `WORKSPACE` -> `Dataset`. `New` creates an empty dataset to import multiple sequence files and batch align and trim them. `Import from partitioned NEXUS file` can parse NEXUS supermatrices to datasets. `Create by SeqDBG / SeqMatrix` invokes tools to facilitate the formation of some types of datasets. Note that partition information will not be imported to PhyloBayes, as PhyloBayes forces a global mixture modelling.

Once the file is successfully prepared for phylogenetic analyses, click `PHYLOGENY` -> `Bayesian inference (BI)` -> `PhyloBayes`. Then Phylobayes diaglog will pop up and your data will be automatically imported to Phylobayes.

> [!NOTE]
>
> You can also start up an independant `PhyloBayes` plugin at the plugin directory `YR-MPE / Phylogeny / PhyloBayes-MPI`, but I recommend you access PhyloBayes via `YR-MPEA`, since it can automatically convert other sequence formats (fasta / nexus) to phylip.

### 2. Model Configurations
#### 2.1 Configure Substitution Model

There are two subtabs in the `Input & Parameters` tab. The `MCMC` is for running a **Markov Chain Monto Carlo** (MCMC) for Bayesian inference, while the `Compare & Consensus` tab is for summarizing a consensus tree from multiple MCMC runs. Go to `Phylogenetic parameters` to specify a modelling scheme for our analysis.

There are 5 models for protein substitution: the GTR model, the F81-like Poisson model, and the JTT, LG and WAG model. In this tutorial we choose **GTR** as the substitution model, which assumes distinct and free amino-acid substitution rates and different amino acid frequencies. So choose `GTR` at `Substitution Model` combobox. Or you may try to switch to other models, which may result in different topologies.

> [!WARNING]
> When to select GTR model?
>
> As there are 20 types of amino acids, GTR model for amino acid substitutions have 190 rate parameters plus 20 amino acid frequencies (very rich parameters). Therefore, the model parameter estimation may be unstable when there is insuffix phylogenetic information. This dataset is with enough amino acid substitutions for model parameter estimation, but be careful when using this model with small datasets.

#### 2.2 Configure Rate Heterogeneity Gamma Distribution

Then move to `Rate Heterogeneity Model`. This option use a gamma distribution to model rate variance of sites under a same Q matrix. Click `Apply` to use / discard gamma distribution. In general we do not use the full gamma distribution in phylogenetic reconstruction, but use several categories to approach the gamma distribution, which can be modified in the `Gamma Categories` spinbox. The number of gamma categories is 4 by default.

#### 2.3 Configure CAT Model

Next we move to `Site Heterogeneity Model` options to configure the CAT model. Click the `Apply` button to use / discard CAT model. By default, CAT model is enabled. There are 2 general types of CAT model: infinite CAT, or discrete nCAT. Infinite CAT do not have a maximum limitation of categories, while discrete nCAT can at most have n categories.

### 3. Configure MCMC Parameters

Bayesian inference uses MCMC to approach the optimal solution. Once the trace of MCMC converges to a single value, we can then summarize the optimal from the converged MCMC generations. Therefore, MCMC should iterate enough generations to ensure its convergence. In this tutorial we set the `MCMC Generations` 20000 while `Sampling Frequency` 10 generations per sampling. Then we modify `Number of Parallel Chains` to 2 to test cross-chain convergence. Under this circumstance `YR-MPE` will automatically run 2 parallel PhyloBayes programs with different threads. `Number of MPI Parallels` specifies how many MPI parallels is used to run a single chain. More parallels will make the analysis more quick, but a total parallel number approach or bigger than the number of your CPU cores may obstruct other process and thus make you feel lagging. Once the parameters are all configured, click `Run PhyloBayes-MPI`, and 2 chains will be started in parallel. Once the MCMC run is finished you will be informed by a popup messagebox.

The calculation of CAT model costs a lot of time. You may decrease time consumption by decreasing the generation of `MCMC`, though it may then not converged.

### 4. Check MCMC Traces

Once the MCMC run is completed, a `trace file` item will appear at the workspace plate. Click it and the MCMC traces will be imported to `MiniTracer`, the tool of `YR-MPE` for MCMC visualization and diagnosis. MCMC Trace files (`.trace` for PhyloBayes) can also be visualized by [Tracer](https://github.com/beast-dev/tracer). **Remember to keep the `PhyloBayes` dialog open for downstream analyses!**

There are 2 trace files at the lefttop form, each are pre-burned the first 10% of the trace. Click one of them to visualize a single chain, then all parameters recorded at the trace file will be displayed at the leftbottom form, in which the parameters well convergent will be marked green (ESS >= 200), while those somewhat inconvergent (ESS: 100-200) and obviouly inconvergent (ESS < 100) will be marked red.

#### 4.1 Check Single Chain

Click on a single parameter, and its trace plot will be displayed at the right `Analyze Single Chian` page, with its marginal density and KDE estimation displayed at the right side of trace plot. A convergent parameter has a steady and dense trace plot, while a parameter with part of preceding trace higher or lower than the valu steady part converged to **lacks burnin**. By configuring a bigger burnin fraction at the `Burn-in` column at the lefttop form, the inconvergent part can be properly discarded.

> [!Important]
>
> Please make sure that parameters, except for `time`, are convergent. As unrooted tree may have different rooting strategies, the trace of time may fluctuate, which is quite normal.

> [!NOTE] In Tracer, the trace file, the marginal density and KDE estimation can be respectively viewed in `Trace`, `Estimate` and `Marginal Density` tabs.

#### 4.2 Compare 2 Chains

Then we compare two chains to ensure they converge to the same solution. Before this step, make sure they have the same burnin fraction. Then, click to select both chains. Now turn to the tab `Compare 2 chains`, and select a parameter. Then the joint plot of the parameter of 2 chains will be displayed. If 2 chains behave similarily, all dots will fall near the red guide line (x=y).

> [!NOTE] In Tracer, the chain comparison can be viewed at `Joint-Marginal` tab.

### 5. Make Consensus Tree

Once we have ensured the convergence of 2 chains, go back to the `PhyloBayes` dialog and switch to `Compare and Consensus` at the `Input and Parameters` tab to consensus the MCMC.

#### 5.1 Calculate Burnin States

Multiply the burnin fraction specified in `MiniTracer` by the total MCMC generation number, and round it to an interger to get the burnin states. Fill this number to `Burnin (discarded samples)` spinbox.

#### 5.2 Specify Support Cutoff Threashold

Branch **Bayesian posterior probability** (BPP) is the fraction of the trees having a same branch in the burned MCMC chain, and when summarizing a majority-rule consensus tree, branches with a BPP lower than the specified cutoff will be collapsed to polytomies. The default 0.50 refers to a **50% majority-rule consensus**, or **Halfcompat** as called in MrBayes. 0 refers to **Allcompat** in MrBayes.

#### 5.3 Load MCMC Chains and Consensus

After steps `5.1` and `5.2`, click `Load Chain from Results`, and the 2 parallel chains will be automatically imported to the chain directory textarea. Then click `Run Bpcomp Consensus Analysis`, and consensus tree will be displayed at `Output preview` page once `bpcomp` finishes its summarization.

### 6. Tree Visualization and Reroot

The consensus tree is displayed in an embedded `IcyTree`, an interactive phylogenetic tree viewer. You can view branch supports (i.e. BPP) and specify the right tree root via `IcyTree`.

#### 6.1 Reroot at *Entamoeba histolytica*

This dataset uses *Entamoeba histolytica* as the outgroup. Find out the corresponding branch of this tip node, hang your mouse onto it, and then hold on `Shift` and single click to reroot at this branch.

#### 6.2 Visualize Branch Supports

Branch support values can be displayed at `Style` -> `Internal node text` -> `label`. By enabling this option, branch BPP values will be projected to the corresponding nodes and displayed.

#### 6.3 Save the Consensus Tree

You can export consensus tree to 4 formats (Newick / NEXUS / PhyloXML / NeXML), each with a different tree data structure implementation. You can import these formats to IcyTree again whenever you want to modify the consensus tree. The consensus tree can also be rendered to an image (PNG / JPEG / SVG). All these options can be found at `File` -> `Export tree as...`.

English version is written by Zhi-Jie Xu, 2026-3-3.

## 中文

> [!NOTE]
> 要了解更多关于贝叶斯推断的内容，请切换到 MrBayes 教程。

数据集的位点可能在替换模式上存在差异（例如不同的密码子位置或蛋白质结构域结构），导致异质的 Q 矩阵。在这种情况下，可以使用分区模型或（特别是对于氨基酸序列）像 CAT 模型这样的混合模型来重建准确的系统发育树。本教程使用 PhyloBayes-MPI 中的无限 CAT 模型进行一个蛋白质序列数据集的系统发育重建。

> [!NOTE]
>
> 在 *Phylogenetics in the Genomic Era* 一书中有相关教程，第 1.5 章。
>
> 由于该书的许可（CC BY-NC-ND），作者无法摘录和分发该章的任何内容，而是重新编写了一个。你可以在该章节中了解更多关于 CAT 模型的信息，以及如何在命令行中运行 PhyloBayes。
>
> 原始章节引用如下：
>
> Nicolas Lartillot. PhyloBayes: Bayesian Phylogenetics Using Site-heterogeneous Models. Scornavacca, Celine; Delsuc, Frédéric; Galtier, Nicolas. Phylogenetics in the Genomic Era, No commercial publisher | Authors open access book, pp.1.5:1--1.5:16, 2020. ⟨hal-02535342⟩. [**链接**](https://inria.hal.science/PGE/hal-02535342)

### 1. 准备工作

本教程使用 PhyloBayes 官方数据集之一。比对后的 phylip 文件可以从 [PhyloBayes github 仓库](https://github.com/bayesiancook/pbmpi/blob/master/data/model_fit_examples/ef2.ali) 下载。因此，本教程将跳过多序列比对和修剪的数据准备步骤。

贝叶斯推断系统发育会输出大量对 MCMC 诊断至关重要的中间结果。因此，`YR-MPEA` 不在临时模式下启用贝叶斯推断。要运行贝叶斯推断，请通过 `WORKSPACE` -> `Select workspace` -> `Select folder` 配置工作空间目录。或者，当你打开 `MrBayes` 或 `PhyloBayes` 插件时，系统会警告并强制你完成此操作。

你可以通过 `ALIGN` -> `Open sequence files...` 将 phylip 文件导入 `YR-MPEA`。导入后，一个文件图标将出现在 `YR-MPEA` 的中心工作区面板上。

如果你需要分析多个分区，请通过 `WORKSPACE` -> `Dataset` 创建一个新的数据集。`New` 创建一个空的数据集，用于导入多个序列文件并批量比对和修剪它们。`Import from partitioned NEXUS file` 可以解析 NEXUS 超矩阵到数据集。`Create by SeqDBG / SeqMatrix` 调用工具以促进某些类型数据集的形成。注意，分区信息将不会导入到 PhyloBayes，因为 PhyloBayes 强制使用全局混合建模。

一旦文件成功准备好用于系统发育分析，请单击 `PHYLOGENY` -> `Bayesian inference (BI)` -> `PhyloBayes`。然后 PhyloBayes 对话框将弹出，你的数据将自动导入到 PhyloBayes。

> [!NOTE]
>
> 你也可以在插件目录 `YR-MPE / Phylogeny / PhyloBayes-MPI` 中启动一个独立的 `PhyloBayes` 插件，但我建议你通过 `YR-MPEA` 访问 PhyloBayes，因为它可以自动将其他序列格式（fasta / nexus）转换为 phylip。

### 2. 模型配置
#### 2.1 配置替换模型

`Input & Parameters` 选项卡中有两个子选项卡。`MCMC` 用于运行贝叶斯推断的 **马尔可夫链蒙特卡洛**（MCMC），而 `Compare & Consensus` 选项卡用于从多个 MCMC 运行中总结合意树。转到 `Phylogenetic parameters` 为我们的分析指定建模方案。

有 5 种蛋白质替换模型：GTR 模型、类似 F81 的 Poisson 模型，以及 JTT、LG 和 WAG 模型。在本教程中，我们选择 **GTR** 作为替换模型，该模型假设不同且自由的氨基酸替换率和不同的氨基酸频率。因此，请在 `Substitution Model` 组合框中选择 `GTR`。或者你可以尝试切换到其他模型，这可能会导致不同的拓扑结构。

> [!WARNING]
> 何时选择 GTR 模型？
>
> 由于有 20 种类型的氨基酸，氨基酸替换的 GTR 模型有 190 个速率参数加上 20 个氨基酸频率（非常丰富的参数）。因此，当系统发育信息不足时，模型参数估计可能不稳定。本数据集具有足够的氨基酸替换用于模型参数估计，但在小数据集上使用此模型时要小心。

#### 2.2 配置速率异质性 Gamma 分布

然后移动到 `Rate Heterogeneity Model`。此选项使用 gamma 分布来模拟同一 Q 矩阵下位点的速率方差。单击 `Apply` 以使用/丢弃 gamma 分布。通常，我们在系统发育重建中不使用完整的 gamma 分布，而是使用几个类别来逼近 gamma 分布，这可以在 `Gamma Categories` 数字框中修改。gamma 类别的数量默认为 4。

#### 2.3 配置 CAT 模型

接下来，我们转到 `Site Heterogeneity Model` 选项来配置 CAT 模型。单击 `Apply` 按钮以使用/丢弃 CAT 模型。默认情况下，启用 CAT 模型。有 2 种通用类型的 CAT 模型：无限 CAT 或离散 nCAT。无限 CAT 没有类别的最大限制，而离散 nCAT 最多可以有 n 个类别。

### 3. 配置 MCMC 参数

贝叶斯推断使用 MCMC 来逼近最优解。一旦 MCMC 的轨迹收敛到单个值，我们就可以从收敛的 MCMC 代中总结最优解。因此，MCMC 应该迭代足够的代数以确保其收敛。在本教程中，我们将 `MCMC Generations` 设置为 20000，而 `Sampling Frequency` 为每 10 代采样一次。然后我们将 `Number of Parallel Chains` 修改为 2 以测试链间收敛。在这种情况下，`YR-MPE` 将自动使用不同的线程运行 2 个并行的 PhyloBayes 程序。`Number of MPI Parallels` 指定用于运行单个链的 MPI 并行数。更多的并行将使分析更快，但总并行数接近或大于 CPU 核心数可能会阻碍其他进程，从而让你感觉卡顿。一旦所有参数都配置完毕，请单击 `Run PhyloBayes-MPI`，2 条链将并行启动。MCMC 运行完成后，你将收到弹出消息框的通知。

CAT 模型的计算需要大量时间。你可以通过减少 `MCMC` 的代数来减少时间消耗，尽管这样可能无法收敛。

### 4. 检查 MCMC 轨迹

MCMC 运行完成后，工作区面板上将出现一个 `trace file` 项。单击它，MCMC 轨迹将导入到 `MiniTracer`，即 `YR-MPE` 用于 MCMC 可视化和诊断的工具。MCMC 轨迹文件（PhyloBayes 的 `.trace`）也可以通过 [Tracer](https://github.com/beast-dev/tracer) 可视化。**请记住保持 `PhyloBayes` 对话框打开，以便进行下游分析！**

左上角表单中有 2 个轨迹文件，每个都预先烧掉了轨迹的前 10%。单击其中一个以可视化单个链，然后轨迹文件中记录的所有参数将显示在左下角表单中，其中收敛良好的参数将标记为绿色（ESS >= 200），而那些有些不收敛（ESS: 100-200）和明显不收敛（ESS < 100）的参数将标记为红色。

#### 4.1 检查单个链

单击单个参数，其轨迹图将显示在右侧的 `Analyze Single Chain` 页面，边际密度和 KDE 估计显示在轨迹图的右侧。收敛的参数具有稳定且密集的轨迹图，而前部轨迹中部分高于或低于收敛到的稳定值的参数**缺乏 burnin（burnin 指预热期）**。通过在左上角表单的 `Burn-in` 列中配置更大的 burnin 分数，可以适当地丢弃不收敛的部分。

> [!Important]
>
> 请确保除了 `time` 之外的所有参数都是收敛的。由于未定根的树可能有不同的定根策略，time 的轨迹可能会波动，这是很正常的。

> [!NOTE] 在 Tracer 中，轨迹文件、边际密度和 KDE 估计可以分别在 `Trace`、`Estimate` 和 `Marginal Density` 选项卡中查看。

#### 4.2 比较 2 条链

然后我们比较两条链以确保它们收敛到相同的解。在此步骤之前，确保它们具有相同的 burnin 分数。然后，单击以选择两条链。现在转到 `Compare 2 chains` 选项卡，并选择一个参数。然后将显示 2 条链的参数的联合图。如果 2 条链表现相似，所有点将落在红色引导线（x=y）附近。

> [!NOTE] 在 Tracer 中，链比较可以在 `Joint-Marginal` 选项卡中查看。

### 5. 合意

一旦我们确保了 2 条链的收敛，请返回到 `PhyloBayes` 对话框并在 `Input and Parameters` 选项卡中切换到 `Compare and Consensus` 以对 MCMC 进行总结。

#### 5.1 计算 Burnin 状态数

将在 `MiniTracer` 中指定的 burnin 分数乘以总 MCMC 代数，并将其四舍五入为整数以获得 burnin 状态数。将此数字填充到 `Burnin (discarded samples)` 数字框中。

#### 5.2 指定支持截断阈值

分支 **贝叶斯后验概率**（BPP）是在烧掉的 MCMC 链中具有相同分支的树的分数，并且在总结多数规则合意树时，BPP 低于指定截断值的分支将被折叠为多歧节点。默认的 0.50 指的是 **50% 多数一致树**，或如 MrBayes 中所称的 **Halfcompat**。0 指的是 MrBayes 中的 **Allcompat**。

#### 5.3 加载 MCMC 链并生成合意树

完成步骤 `5.1` 和 `5.2` 后，单击 `Load Chain from Results`，2 条并行链将自动导入到链目录文本区域。然后单击 `Run Bpcomp Consensus Analysis`，一旦 `bpcomp` 完成其总结，合意树将显示在 `Output preview` 页面。

### 6. 树可视化和重新定根

合意树显示在嵌入式 `IcyTree` 中，这是一个交互式系统发育树查看器。你可以通过 `IcyTree` 查看分支支持（即 BPP）并指定正确的树根。

#### 6.1 在 *Entamoeba histolytica* 处重新定根

此数据集使用 *Entamoeba histolytica* 作为外群。找出与此末端节点对应的分支，将鼠标悬停在其上，然后按住 `Shift` 并单击以在此分支处重新定根。

#### 6.2 可视化分支支持

分支支持值可以在 `Style` -> `Internal node text` -> `label` 中显示。通过启用此选项，分支 BPP 值将投影到相应的节点并显示。

#### 6.3 保存合意树

你可以将合意树导出为 4 种格式（Newick / NEXUS / PhyloXML / NeXML），每种格式都有不同的树数据结构实现。你可以随时将这些格式导入 IcyTree 以修改合意树。合意树也可以渲染为图像（PNG / JPEG / SVG）。所有这些选项都可以在 `File` -> `Export tree as...` 中找到。

中文版由 GLM-4.7 翻译