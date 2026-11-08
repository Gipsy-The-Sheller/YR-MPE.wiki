> **Legacy page.** This tutorial predates YR-MPE v1.1.0. For the current interface, menu names and screenshots use the [user manual](https://github.com/Gipsy-The-Sheller/YR-MPE/raw/main/docs/manual/manual.pdf) and [case studies](https://github.com/Gipsy-The-Sheller/YR-MPE/raw/main/docs/cases/cases.pdf).

# Tutorial: Single-gene Maximum Likelihood Phylogeny

## 教程：单基因最大似然法系统发育

[English](#English) | [中文](#中文)

## English

> [!note]
>
> In this tutorial we will use plugins for single-gene phylogentic reconstructions in YR-MPEA platform. Using them separatedly is okay, but you need to do extra steps on data transfer and format convertion.
>
> For convenience, in this tutorial we use YR-MPE via YRTools. Also, you may launch it by all means, like a simple python script or a CLI command.

Before start our operation, you may be curious about main steps we will do next. Below is a flowchart to simply illustrate them.

```mermaid
flowchart TD
A[Import your sequence file] --> B[Align sequences]
B --> C[**Optional**: refine coding sequence alignment]
C --> D[**Optional**: trim alignment]
D --> E[**Optional, for nucleotide sequences**: Test substitution saturation]
E --> F[Find best-fit substitution model]
B --> F
F --> G[ML tree search]
G --> H[**Optional**: test of phylogeny]
H --> I[Visualize phylogenetic tree]
G --> I
I --> J[Root the tree manually]
```

### 1. Dataset retrieval and import

In this tutorial we will use the dataset of **ITS2** in Wu & Liu (2019). ITS2 refers to internal transcribe spacer 2, an rDNA region between nuclear 5.8s and 28s rDNA. Owing to that it does not code rRNAs or other functional RNAs, ITS2 is more variable, thus is a commonly used marker carrying more phylogenetic information than rRNAs to solve phylogenetic relationships between closely-related species.

> [!Note]
> Original article:
>
> Wu M, Liu Z (2019) The first proven oxychilid land snail endemic to China (Eupulmonata, Gastrodontoidea). ZooKeys 870: 33-50. https://doi.org/10.3897/zookeys.870.32903

The dataset given in Wu & Liu (2019) is:

|Family|Species|Genbank Accession No.|
|:---|:---|:---|
|Euconulidae|Euconulus alderi (J.E. Gray, 1840)|MK299689|
|||MK299710|
||E. chersinus (Say, 1821)|MK299741|
||E. dentatus (Sterki, 1893)|MK299732|
|||MK299739|
||E. fulvus (O.F. Müller, 1774)|MK299691|
|||MK299693|
|||MK299695|
|||MK299702|
|||MK299723|
|||MK299724|
|||MK299737|
|||MK299738|
||E. trochulus (Reinhardt, 1883)|MK299730|
|||MK299731|
||E. polygyratus (Pilsbry, 1899)|MK299747|
|Pristilomatidae|Vitrea crystalline (O.F. Müller, 1774)|AY014113|
|Oxychilidae|Oxychilus alliarius (Miller, 1822)|JF837183|
|||AY014114|
||O. cellarius (O.F. Müller, 1774)|AY014116|
||O. helveticus (Blum, 1881)|AY014115|
||Sinoxychilus melanoleucus gen. nov. & sp. nov.|MN056416|
|||MN056417|
|Camaenidae (Outgroup)|Pseudiberus liuae Wu, 2017|MN056414|
|||MN056415|

You may retrieve the fasta file of these data by [NCBI Batch EntreZ](https://www.ncbi.nlm.nih.gov/sites/batchentrez) or YR-MPE's plugin: `SeqMatrix`.

Once you've finished data retrieval, open YR-MPEA, find the tool button `ALIGN` on top of YR-MPEA interface. Single click, then select `Open Sequence Files`. Chose your fasta file from the popup dialog.

<img width="400" height="auto" alt="open-file" src="https://github.com/user-attachments/assets/f0a12697-cf85-4b4f-acfe-532b60719241" />

Once the fasta file is successfully loaded, a `Success` message box will pop up and inform that 25 sequences are successfully imported, and an interactive file icon marked green will appear on the interface. To preview the sequences, double-click the icon and an interactive sequence viewer will pop up.

<img width="400" height="auto" alt="sequence-viewer" src="https://github.com/user-attachments/assets/37b53e39-7bea-4e1d-b9e5-672268516b23" />

### 2. Multiple sequence alignment

The downloaded sequences are not yet aligned. To align them, click the `ALIGN` tool button -- `Align by...` to click to choose an aligner. Our sequences are non-coding nucleotides, thus, `MAFFT`, `Muscle 5` and `Clustal Omega` are okay. `MACSE` is for protein-coding genes (PCGs) alignment and refinement. It is inappropriate to use it to process non-coding nucleotide sequences \[e.g. nuclear, mitochondrial, chloroplast and prokaryotic rRNAs (18s, 28s, 5.8s, 12s, 16s, 23s) and transcribed spacers, tRNAs and mitogenome's D-loop region\].

<img width="400" height="auto" alt="choose-aligner" src="https://github.com/user-attachments/assets/6629c29a-fe31-4566-8442-87adb25435bd" />

After choosing the aligner, its dialog will appear, with your file automatically imported. If no parameter adjustion is needed, click `Run {aligner name}` button straight to launch the align. The command-line logs of the aligner process can be viewed at the `Console` tab, including any error information.

> [!Important]
>
> If you use any `functions` (or `plugins`) in academic works, please cite YR-MPE and the plugin's articles in each plugin's `Citation` tab.

Once the alignment is done, you'll be informed by a `Success` message box. At this time, a `Import to current platform` button will appear at the right of the bottom. Click it and the sequences behind the icon will be replaced by the aligned ones. Close the aligner's dialog, then you can view the alignment results by double-click the icon again.

> [!Note]
> **Solve reverse complements**
>
> Sometimes some nucleotide sequences on the database are reversely-sequencesd and are reverse-complemented to other sequences. Owing to that multiple sequence alignment algorithms inherently do not process reverse-complemented aligns, these sequences, if not handled properly, may cause errorneous alignments. However, `MAFFT` can adjust each sequence's direction to the same before align them.
>
> Therefore, if you find an alignment odd, (particularly) with lots of gaps, try to use `MAFFT` to solve this. The function of automatic direction adjustion can be enabled at its `Advanced parameters...` dialog, at `Direction adjustment`. Choose `adjust directions` or `adjust directions accurately`.

### 3. Refine coding sequence alignment (Optional, skipped in this tutorial)

If your sequence codes a protein, you may open `MACSE` and import the alignment. Then choose `Refine Alignment` mode on top, then run `MACSE` to refine the alignment. Once the refinement is finished, click `Import to current platform` to save the refinement results. This is especially useful to genes with a fast mutation rate, like animal mitochondrial CDS, or genes from distantly related taxa.

Align coding sequences directly with `MACSE` is okay, but may cost more time than the align - refine workflow.

### 4. Trim alignment (Optional)

Sometimes aligners may produce wrong or ambiguious alignment regions, with little phylogenetic information and many gaps. Also, most aligners refuse to introduce gaps at frontends and backends, thus may produce low-quality alignments at these 2 parts, especially when sequences' front and back ends are uneven.

We use alignment trimming algorithms to discard these regions. In `YR-MPE`, `TrimAl` and `GBlocks` are for alignment trimming. To use them in `YR-MPEA`, click `ALIGN` - `Trim Alignment by ...`. This quick tutorial selects `TrimAl` for trimming, as it can automatically decide the best trimming strategy. Open the `TrimAl` dialog, and then click `Run TrimAl` straight. The default mode `automated1` will automatically select the best-fit trimming strategy. You can also choose other modes (`Gappyout`, `Strict`, `Strict Plus`) in the `Trimming mode` combo box. Once the trimming is completed, a preview will be displayed at `Output preview` tab, in which retained parts are marked **grey**. You can refer to the preview to decide whether to apply this result. If you want to keep it for following analyses, click `Import to current platform` button. Or you can just close the dialog or adjust parameters to run `TrimAl` again.

<img width="400" height="auto" alt="trimal" src="https://github.com/user-attachments/assets/23dad8df-8179-4d49-ab09-bd102b6090f4" />

> [!Warning]
>
> Excessive trimming may be much more harmful than alignment errors, as it:
>
> 1. discards too many phylogenetic informative sites.
> 2. make the alignment fragmented and break the original charcter frequencies, thus strongly influence the calculation of **likelihood** in the following steps.
>
> Manual trimming are sometimes excessive, and they are not well reproduceable and lacks universal standards. Therefore, YR-MPE do not support manual trimming. 

### 5. Test substitution saturation (Optional, for nucleotide sequences)

Recurrent mutations (called `multiple hits`) results in the underestimation of substitutions. Also, when a big number of `multiple hits` exists, substitutions between sequences tend to be randomized, as too much mutations have happened, so-called `substitution saturation`. Under these circumstances, sequence alignments are with little useful information for phylogeny, and the analysis should stop best.

`YR-MPE` integrates a batch substitution saturation test method by scatter plot and C-value. launch it by clicking `DISTANCE` - `Calculate & Plot Substitution Saturation`.

The only parameter is the gap treatment (`Pairwise deletion` or `Complete deletion`). `Pairwise deletion` deletes 2 sequences' gap sites when counting their differences, while `Complete deletion` first delete all gap sites, then compare pairwise differences. **When testing substitution saturation for an alignment with lots of gaps, please use `Pairwise deletion` to retain more information and prevent bias**.

After the analyses, 2 plots will be displayed on `Output preview` page. 1) The transitions & transvertions versus p-distances plot, where the red and blue dots represents transitions and transvertions. The strong approach or overlap of red and blue dots or trend lines, and a small C-value, indicate strong substitution saturation.

Another plot is the overview of all C-values when testing multiple files. In batch mode, you can switch the first plot by the File selection combo box.

<img width="400" height="auto" alt="test-saturation" src="https://github.com/user-attachments/assets/ffa273cc-7945-4829-9d35-4fbed2e2a89b" />

### 6. Find best-fit substitution model

> [!Note]
> This step can be also performed in step 7-8 with `IQ-Tree`.

Since maximum likelihood phylogenies strongly relies on a proper evolutionary hypothesis (i.e. a substitution model) to estimate a correct tree topology, this step is **important**. A fit model helps algorithms calibrate the substitution process, thus eliminate the influence of underestimated substitutions. 

To select the best-fit model for an alignment, click `MODEL` - `Find Best Substitution Model (ML)` to open the `ModelFinder` wrapper. `ModelFinder` is an ultra-fast and accurate model selector based on maximum likelihood (ML) estimation implemented in `IQ-Tree`.

The main parameter of `ModelFinder` is the `Criterion`, referring to 3 types of **information criteria** - Bayesian information criterion (BIC), Akaike information criterion (AIC) and corrected Akaike information criterion (AICc). These values help evaluate a model's simplicity and effectiveness to a regression. BIC is the default option as recommended by `IQ-Tree`.

After the calculation, a table will be displayed at `Output preview` page, containing models, the natural logarithm of their likelihood (LogL), the value of each criterion and their weights (with prefix `w-`). The best-fit model according to the selected criterion will be displayed on top. click `Import to current platform` to import the model selection results to `YR-MPEA`. After that, `YR-MPEA` will automatically import the best-fit model to downstream analyses and downgrade to a compatible model with most high ranking when the best-fit model isn't compatible in some analyses.

<img width="400" height="auto" alt="modelfinder" src="https://github.com/user-attachments/assets/fc4262c0-f9de-4f36-ae82-544cbc8e7e55" />

### 7. ML tree search with IQ-Tree

To open the `IQ-Tree` interface, click `PHYLOGENY` - `Maximum Likelihood (ML)` - `IQ-Tree 3`. Then the alignment and the best-fit model (if exists) will be automatically imported to `IQ-Tree`.

If you did not select a model, leave the `Substitution Model` combo box `AUTO`, 4 checkboxes (+G, +I, +R, +ASC) blank, the `State Freq.` combo box `Estimated` and run the program, then `IQ-Tree` will select best-fit model under **BIC** criterion with `ModelFinder` and apply it to the following tree search. If you need to specify a customized model, select the main substitution assumption with `Substitution Model` combo box. `Gamma Distribution`, `Invariable Sites` and `Free Rate Model` are for rate heterogeneity modeling. The spinbox after the `+G` checkbox refers to the count of **gamma categories**. `+ASC` corrects asertain biases for a matrix without constant sites (i.e. a morphological matrix or a SNP matrix) to prevent overestimation of branch lengths, thus isn't applicable in this scene.

If you do not need to test your phylogeny and generate support values (e.g. Bootstrap) for branches, you can now run `IQ-Tree` straight. If not, see **8. Test of Phylogeny**.

<img width="400" height="auto" alt="iqtree" src="https://github.com/user-attachments/assets/fce101e8-995e-4e24-ac22-b5c421039783" />

### 8. Test of phylogeny (Optional)

`IQ-Tree` provides multiple methods to test a branch. `YR-MPE` integrates 3 of them to its graphical interface, i.e. `Ultrafast bootstrap` (UFBoot) `Approximate Bayes Test` (aBayes), and `Shimodaira-Hasegawa approximate likelihood ratio test` (SH-aLRT). For more information of these methods, please refer to [**IQ-Tree tutorial**](https://iqtree.github.io/doc/Tutorial). You may config these parameters before starting `IQ-Tree`.

### 9. Visualize

Once the phylogenetic reconstruction is finished, the maximum likelihood phylogram will be displayed in an embedded `IcyTree` on `IQ-Tree`'s `Output preview` page. Also, you may import it to `YR-MPEA` and open it in `IcyTree` dialog by clicking a new tree file
icon.

<img width="400" height="auto" alt="icytree" src="https://github.com/user-attachments/assets/1377253b-5859-4213-8579-467b9162952e" />

To showcase a branch's support value, click `Style` - `Internal node text` - `Label`. Then branch's support will be projected to its corresponding clade.

To collapse clades to resemble original article's layout, hover your mouse on the targeted clade and single click.

To save a copy of tree topology and metadata, click `File` - `Export tree as` - \[`NEXUS` / `Newick` / `PhyloXML` / `NeXML`\]. These formats can be identified by `IcyTree` for further annotation and edit. To save tree's vector graphics, export the tree as `SVG image`, then edit the graph with `InkSpace`, `Adobe illustrator`, etc. To save the tree's bitmap, export it as `PNG image` or `JPEG image`.

> [!Note]
>
> For more information about `IcyTree`, refer to its [**manual**](https://icytree.org/manual/).
>
> You can also use IcyTree online at its [**website**](https://icytree.org).

### 10. Reroot

Our tutorial dataset selects `Pseudiberus liuae MN056414-MN056415` as its outgroup. Thus, to reroot the tree, find out the clade containing only `MN056414` and `MN056415`, hover your mouse onto its branch, then hold on `Shift` and single click to reroot the tree at this branch.

> [!Note] **Should I specify the outgroup prior to tree reconstruction or reroot the tree after it?**
>
> Reroot the tree Reroot after the reconstruction is okay for time-reversible models (the `GTR` model and its simplified models, like `JC`, `HKY`, `TN` for nucleotides, and `JTT`, `LG`, `WAG` for protein) . It only causes deviations when a time-irreversible model (e.g. `UNREST`), which are not selected with our workflow and standard (information critrion).

<img width="400" height="auto" alt="collapse-nodes-and-reroot" src="https://github.com/user-attachments/assets/25a77e23-cd22-4054-b08c-b551d6d1881f" />

Engligh version created by: Zhi-Jie Xu at 2026-2-20

## 中文

> [!note]
>
> 在本教程中，我们将使用 YR-MPEA 平台中的插件进行单基因系统发育重建。虽然单独使用它们也是可以的，但你需要进行额外的数据传输和格式转换步骤。
>
> 为了方便，在本教程中我们通过 YRTools 使用 YR-MPE。当然，你也可以通过任何其他方式启动它，比如简单的 Python 脚本或 CLI 命令。

在开始操作之前，你可能对我们接下来的主要步骤感到好奇。下面是一个流程图，简单说明了这些步骤。

```mermaid
flowchart TD
A[导入序列文件] --> B[序列比对]
B --> C[**可选**：优化编码序列比对]
C --> D[**可选**：修剪比对]
D --> E[**可选，仅核苷酸序列**：检测替换饱和度]
E --> F[寻找最佳替换模型]
B --> F
F --> G[ML 树搜索]
G --> H[**可选**：系统发育检验]
H --> I[可视化系统发育树]
G --> I
I --> J[手动对树进行重新定根]
```

### 1. 数据集获取和导入

在本教程中，我们将使用 Wu & Liu (2019) 中的 **ITS2** 数据集。ITS2 指的是内部转录间隔区 2，是核 5.8s 和 28s rDNA 之间的 rDNA 区域。由于它不编码 rRNA 或其他功能性 RNA，ITS2 更加可变，因此是一个常用的标记，携带比 rRNA 更多的系统发育信息，用于解决近缘物种之间的系统发育关系。

> [!Note]
> 原始文章：
>
> Wu M, Liu Z (2019) The first proven oxychilid land snail endemic to China (Eupulmonata, Gastrodontoidea). ZooKeys 870: 33-50. https://doi.org/10.3897/zookeys.870.32903

Wu & Liu (2019) 提供的数据集如下：

|科|物种|Genbank 登录号|
|:---|:---|:---|
|Euconulidae|Euconulus alderi (J.E. Gray, 1840)|MK299689|
|||MK299710|
||E. chersinus (Say, 1821)|MK299741|
||E. dentatus (Sterki, 1893)|MK299732|
|||MK299739|
||E. fulvus (O.F. Müller, 1774)|MK299691|
|||MK299693|
|||MK299695|
|||MK299702|
|||MK299723|
|||MK299724|
|||MK299737|
|||MK299738|
||E. trochulus (Reinhardt, 1883)|MK299730|
|||MK299731|
||E. polygyratus (Pilsbry, 1899)|MK299747|
|Pristilomatidae|Vitrea crystalline (O.F. Müller, 1774)|AY014113|
|Oxychilidae|Oxychilus alliarius (Miller, 1822)|JF837183|
|||AY014114|
||O. cellarius (O.F. Müller, 1774)|AY014116|
||O. helveticus (Blum, 1881)|AY014115|
||Sinoxychilus melanoleucus gen. nov. & sp. nov.|MN056416|
|||MN056417|
|Camaenidae (外群)|Pseudiberus liuae Wu, 2017|MN056414|
|||MN056415|

你可以通过 [NCBI Batch EntreZ](https://www.ncbi.nlm.nih.gov/sites/batchentrez) 或 YR-MPE 的插件 `SeqMatrix` 获取这些数据的 fasta 文件。

完成数据获取后，打开 YR-MPEA，在 YR-MPEA 界面顶部找到工具按钮 `ALIGN`。单击它，然后选择 `Open Sequence Files`。在弹出的对话框中选择你的 fasta 文件。

<img width="400" height="auto" alt="open-file" src="https://github.com/user-attachments/assets/f0a12697-cf85-4b4f-acfe-532b60719241" />

当 fasta 文件成功加载后，会弹出一个 `Success` 消息框，通知已成功导入 25 条序列，界面上会出现一个标记为绿色的交互式文件图标。要预览序列，双击该图标，将弹出一个交互式序列查看器。

<img width="400" height="auto" alt="sequence-viewer" src="https://github.com/user-attachments/assets/37b53e39-7bea-4e1d-b9e5-672268516b23" />

### 2. 多序列比对

下载的序列尚未比对。要对它们进行比对，单击 `ALIGN` 工具按钮 -- `Align by...` 单击以选择一个比对器。我们的序列是非编码核苷酸，因此 `MAFFT`、`Muscle 5` 和 `Clustal Omega` 都是可以的。`MACSE` 是用于蛋白编码基因 (PCGs) 的比对和优化。用它来处理非编码核苷酸序列是不合适的 \[例如细胞核、线粒体、叶绿体和原核 rRNA (18s、28s、5.8s、12s、16s、23s) 和转录间隔区、tRNA 以及线粒体基因组的 D-loop 区域\]。

<img width="400" height="auto" alt="choose-aligner" src="https://github.com/user-attachments/assets/6629c29a-fe31-4566-8442-87adb25435bd" />

选择比对器后，将出现其对话框，你的文件会自动导入。如果不需要调整参数，直接单击 `Run {aligner name}` 按钮启动比对。比对过程的命令行日志可以在 `Console` 选项卡中查看，包括任何错误信息。

> [!Important]
>
> 如果你在学术作品中使用YR-MPE的任何功能 （或者说，插件），请在每个插件的 `Citation` 选项卡中引用 YR-MPE 和插件的文章。

比对完成后，你会收到一个 `Success` 消息框的通知。此时，底部右侧会出现一个 `Import to current platform` 按钮。单击它，图标背后的序列将被比对后的序列替换。关闭比对器的对话框，然后你可以再次双击图标查看比对结果。

> [!Note]
> **解决反向互补**
>
> 有时数据库中的一些核苷酸序列是反向测序的，并且与其他序列反向互补。由于多序列比对算法本身不处理反向互补比对，如果处理不当，这些序列可能会导致错误的比对。然而，`MAFFT` 可以在比对之前将每条序列的方向调整为相同。
>
> 因此，如果你发现比对结果奇怪，（特别是）有很多间隙，尝试使用 `MAFFT` 来解决这个问题。自动方向调整的功能可以在其 `Advanced parameters...` 对话框中的 `Direction adjustment` 下启用。选择 `adjust directions` 或 `adjust directions accurately`。

### 3. 优化编码序列比对（可选，本教程中跳过）

如果你的序列编码蛋白质，你可以打开 `MACSE` 并导入比对。然后在顶部选择 `Refine Alignment` 模式，然后运行 `MACSE` 来优化比对。优化完成后，单击 `Import to current platform` 保存优化结果。这对于突变率较快的基因特别有用，比如动物线粒体 CDS，或来自远缘类群的基因。

直接使用 `MACSE` 比对编码序列也是可以的，但可能比对-优化工作流程花费更多时间。

### 4. 修剪比对（可选）

有时比对器可能会产生错误或不明确的比对区域，这些区域包含很少的系统发育信息和许多间隙。此外，大多数比对器拒绝在前端和后端引入间隙，因此可能会在这两个部分产生低质量的比对，特别是当序列的前端和后端不均匀时。

我们使用比对修剪算法来丢弃这些区域。在 `YR-MPE` 中，`TrimAl` 和 `GBlocks` 用于比对修剪。要在 `YR-MPEA` 中使用它们，单击 `ALIGN` - `Trim Alignment by ...`。本快速教程选择 `TrimAl` 进行修剪，因为它可以自动决定最佳修剪策略。打开 `TrimAl` 对话框，然后直接单击 `Run TrimAl`。默认模式 `automated1` 将自动选择最佳的修剪策略。你也可以在 `Trimming mode` 组合框中选择其他模式（`Gappyout`、`Strict`、`Strict Plus`）。修剪完成后，将在 `Output preview` 选项卡中显示预览，其中保留的部分标记为 **灰色**。你可以参考预览来决定是否应用此结果。如果你想将其用于后续分析，请单击 `Import to current platform` 按钮。或者你可以直接关闭对话框或调整参数再次运行 `TrimAl`。

<img width="400" height="auto" alt="trimal" src="https://github.com/user-attachments/assets/23dad8df-8179-4d49-ab09-bd102b6090f4" />

> [!Warning]
>
> 过度修剪可能比比对错误更有害，因为它：
>
> 1. 丢弃了太多的系统发育信息位点。
> 2. 使比对片段化并破坏原始字符频率，从而强烈影响后续步骤中 **似然 (likelihood)** 的计算。
>
> 手动修剪有时会过度，而且它们不能很好地重现，并且缺乏通用标准。因此，YR-MPE 不支持手动修剪。

### 5. 检测替换饱和度（可选，仅核苷酸序列）

重复突变（称为 `多重击中 (multiple hits)`）导致替换的低估。此外，当存在大量`多重击中`时，序列之间的替换往往会随机化，因为发生了太多的突变，这被称为 `替代饱和度`。在这种情况下，序列比对包含很少对系统发育有用的信息，最好停止分析。

`YR-MPE` 集成了一种批量替换饱和度检测方法，通过散点图和 C 值实现。通过单击 `DISTANCE` - `Calculate & Plot Substitution Saturation` 启动它。

唯一的参数是间隙处理（`成对删除 (Pairwise deletion)` 或 `完全删除 (Complete deletion)`）。`Pairwise deletion` 在计算差异时删除两条序列的间隙位点，而 `Complete deletion` 首先删除所有间隙位点，然后比较成对差异。**当对具有大量间隙的比对进行替换饱和度检测时，请使用 `Pairwise deletion` 以保留更多信息并防止偏差**。

分析完成后，`Output preview` 页面将显示两个图表。1）转换和颠换与 p 距离图，其中红色和蓝色点表示转换和颠换。红色和蓝色点或趋势线的强烈接近或重叠，以及小的 C 值，表明存在强烈的替换饱和。

另一个图表是测试多个文件时所有 C 值的概览。在批量模式下，你可以通过文件选择组合框切换第一个图表。

<img width="400" height="auto" alt="test-saturation" src="https://github.com/user-attachments/assets/ffa273cc-7945-4829-9d35-4fbed2e2a89b" />

### 6. 寻找最佳替换模型

> [!Note]
> 此步骤也可以在步骤 7-8 中使用 `IQ-Tree` 执行。

由于最大似然系统发育强烈依赖于一个适当的进化假设（即替换模型）来估计正确的树拓扑，此步骤**很重要**。一个合适的模型有助于算法校准替换过程，从而消除被低估替换的影响。

要为比对选择最佳拟合模型，单击 `MODEL` - `Find Best Substitution Model (ML)` 打开 `ModelFinder` 封装器。`ModelFinder` 是一个超快且准确的模型选择器，基于在 `IQ-Tree` 中实现的最大似然 (ML) 估计。

`ModelFinder` 的主要参数是 `Criterion`，指的是 3 种类型的 **信息准则** - 贝叶斯信息准则 (BIC)、赤池信息准则 (AIC) 和修正的赤池信息准则 (AICc)。这些值有助于评估模型对回归的简单性和有效性。根据 `IQ-Tree` 的建议，BIC 是默认选项。

计算完成后，将在 `Output preview` 页面显示一个表格，包含模型、它们似然度的自然对数 (LogL)、每个准则的值及其权重（带有前缀 `w-`）。根据所选准则的最佳拟合模型将显示在顶部。单击 `Import to current platform` 将模型选择结果导入 `YR-MPEA`。之后，`YR-MPEA` 将自动将最佳拟合模型导入下游分析，并在最佳拟合模型在某些分析中不兼容时降级为排名最高的兼容模型。

<img width="400" height="auto" alt="modelfinder" src="https://github.com/user-attachments/assets/fc4262c0-f9de-4f36-ae82-544cbc8e7e55" />

### 7. 使用 IQ-Tree 进行 ML 树搜索

要打开 `IQ-Tree` 界面，单击 `PHYLOGENY` - `Maximum Likelihood (ML)` - `IQ-Tree 3`。然后比对和最佳拟合模型（如果存在）将自动导入到 `IQ-Tree`。

如果你没有选择模型，将 `Substitution Model` 组合框保留为 `AUTO`，4 个复选框（+G、+I、+R、+ASC）为空，`State Freq.` 组合框为 `Estimated` 并运行程序，则 `IQ-Tree` 将使用 `ModelFinder` 在 **BIC** 准则下选择最佳拟合模型并将其应用于后续的树搜索。如果你需要指定自定义模型，请使用 `Substitution Model` 组合框选择主要替换假设。`Gamma Distribution`、`Invariable Sites` 和 `Free Rate Model` 用于速率异质性建模。`+G` 复选框后面的旋转框指的是 **gamma 类别** 的数量。`+ASC` 纠正没有常数位点的矩阵（即形态学矩阵或 SNP 矩阵）的鉴定偏差，以防止高估分支长度，因此不适用于此场景。

如果你不需要检验你的系统发育并为分支生成支持值（例如 Bootstrap），你现在可以直接运行 `IQ-Tree`。如果需要，请参阅 **8. 系统发育检验**。

<img width="400" height="auto" alt="iqtree" src="https://github.com/user-attachments/assets/fce101e8-995e-4e24-ac22-b5c421039783" />

### 8. 系统发育检验（可选）

`IQ-Tree` 提供多种方法来检验分支。`YR-MPE` 将其中 3 种集成到其图形界面中，即 `Ultrafast bootstrap` (UFBoot)、`Approximate Bayes Test` (aBayes) 和 `Shimodaira-Hasegawa approximate likelihood ratio test` (SH-aLRT)。有关这些方法的更多信息，请参阅 [**IQ-Tree 教程**](https://iqtree.github.io/doc/Tutorial)。你可以在启动 `IQ-Tree` 之前配置这些参数。

### 9. 可视化

系统发育重建完成后，最大似然系统发育图将显示在 `IQ-Tree` 的 `Output preview` 页面上的嵌入式 `IcyTree` 中。此外，你可以将其导入 `YR-MPEA` 并通过单击新的树文件图标在 `IcyTree` 对话框中打开它。

<img width="400" height="auto" alt="icytree" src="https://github.com/user-attachments/assets/1377253b-5859-4213-8579-467b9162952e" />

要显示分支的支持值，单击 `Style` - `Internal node text` - `Label`。然后分支的支持将投影到其对应的节点。

要折叠分支群以模仿原始文章的布局，将鼠标悬停在目标分支群上并单击。

要保存树拓扑和元数据的副本，单击 `File` - `Export tree as` - \[`NEXUS` / `Newick` / `PhyloXML` / `NeXML`\]。这些格式可以被 `IcyTree` 识别以进行进一步的注释和编辑。要保存树的矢量图形，将树导出为 `SVG image`，然后使用 `InkSpace`、`Adobe illustrator` 等编辑图形。要保存树的位图，将其导出为 `PNG image` 或 `JPEG image`。

> [!Note]
>
> 有关 `IcyTree` 的更多信息，请参阅其 [**用户手册**](https://icytree.org/manual/)。
>
> 你也可以在其[**网站**](https://icytree.org)上在线使用 IcyTree。

<img width="400" height="auto" alt="collapse-nodes-and-reroot" src="https://github.com/user-attachments/assets/25a77e23-cd22-4054-b08c-b551d6d1881f" />

### 10. 重新定根

我们的教程数据集选择 `Pseudiberus liuae MN056414-MN056415` 作为外群。因此，要重新定根，找出只包含 `MN056414` 和 `MN056415` 的分支群，将鼠标悬停在其分支上，然后按住 `Shift` 并单击以在此分支处重新定根。

> [!Note] **我应该是在系统树重建之前指定外群还是在重建后重新定根？**
>
> 对于时间可逆模型（`GTR` 模型及其简化模型，如核苷酸的 `JC`、`HKY`、`TN`，以及蛋白质的 `JTT`、`LG`、`WAG`），在重建后重新定根是可以的。它只在使用时间不可逆模型（例如 `UNREST`）时会导致偏差，这些模型不会被我们的工作流程和标准（信息准则）选择。

![Reroot & Collapse](../images/single_gene_ML/collapse-nodes-and-reroot.png)

中文版由 GLM-4.7 翻译