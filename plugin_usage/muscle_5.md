> **Legacy page.** This plugin note predates YR-MPE v1.1.0. The current reference is the [tool reference](https://github.com/Gipsy-The-Sheller/YR-MPE/raw/main/docs/manual/tool-reference.pdf) and [user manual](https://github.com/Gipsy-The-Sheller/YR-MPE/raw/main/docs/manual/manual.pdf).

# Usage: Muscle 5

[English](#English) | [中文](#中文)

![](https://img.shields.io/badge/sort-multiple_sequence_alignment-blue.svg)
![](https://img.shields.io/badge/license-GPL_3.0-green.svg)

<img src="../YR_MPE/icons/align.svg" width="auto" height="25"/><img src="../YR_MPE/icons/alignby.svg" width="auto" height="25"/><img src="../YR_MPE/icons/software/muscle.svg" width="auto" height="25"/>

## English

> [!important]
>
> If you use Muscle 5 in your research, please cite the following article, as you can find it at the plugin's `Citation` tab:
>
> Edgar, R.C. Muscle5: High-accuracy alignment ensembles enable unbiased assessments of sequence homology and phylogeny. <i>Nat Commun</i> <b>13</b>, 6968 (2022). DOI: <a href="https://doi.org/10.1038/s41467-022-34630-w">10.1038/s41467-022-34630-w</a>
>
> The official web site of Muscle 5 is: https://www.drive5.com/muscle5/ , where you can get a copy of Muscle 5 binary file. The repository of Muscle 5 source codes is: https://github.com/rcedgar/muscle

`Muscle 5` is the newest version of the [iterative multiple sequence alignment](../algorithms/alignment/iterative) algorithm `Muscle`. To use `Muscle 5` in `YR-MPE`, 

1. open the `Muscle 5` plugin in `YR-MPE / Alignment` at `YRTools`' side bar,
2. or at `YR-MPEA`'s `Align / Align by... / Muscle 5` menu to invoke a pop-up plugin dialog.

To align `DNA / RNA / Protein` sequences in `Muscle 5`, 

1. click `Browse Files...` button at `Input / Output` group in default `Input & Parameters` group,
2. and then select a [**FASTA file**](../file_format/FASTA) to align. Multiple selection is enabled. In that case `Muscle 5` plugin will align each file in order.
3. The default `Save to...` strategy will generate an aligned FASTA file in the original directory, with the suffix `_m5`  (suffix can be customized).
4. **Important parameter**: There are 2 modes of `Muscle 5`, sensu the normal align mode `-align` and `-super5` for large-scale datasets. You can change this option in `Alignment mode` combobox in `Parameters` group.
5. Then click `Run Muscle 5` button. Once the alignments are all completed, you will be informed by a messagebox.

> [!Note]
>
> Muscle 5 performs well when dealing with hundreds of thousands of sequences, but will crash when aligning too-long sequences, in which case MSA is not recommended (due to structural variants). If you insist to do multiple sequene alignment, switch to [**MAFFT**]().

For any bug shoot, refer to the logs in `Console` tab.

## 中文

> [!important]
>
> 若您的研究中使用了 Muscle 5，请引用以下文章。您也可以在插件的 `Citation` 标签页中找到此信息：
>
> Edgar, R.C. Muscle5: 高精度比对集成方法可实现序列同源性和系统发育的无偏评估。<i>Nat Commun</i> <b>13</b>, 6968 (2022). DOI: <a href="https://doi.org/10.1038/s41467-022-34630-w">10.1038/s41467-022-34630-w</a>
>
> Muscle 5 的官方网站为：https://www.drive5.com/muscle5/，您可以在该网站获取 Muscle 5 的二进制程序文件。Muscle 5 的源代码仓库地址为：https://github.com/rcedgar/muscle

`Muscle 5` 是迭代式多序列比对算法 `Muscle` 的最新版本。若要在 `YR-MPE` 中使用 `Muscle 5`，您可以通过以下两种方式：

1. 在 `YRTools` 侧边栏的 `YR-MPE / Alignment` 中找到 `Muscle 5` 插件
2. 在 `YR-MPEA` 的 `Align / Align by... / Muscle 5` 菜单中点击，打开插件对话框

使用 `Muscle 5` 比对 `DNA / RNA / 蛋白质` 序列的步骤如下：

1. 在默认的 `Input & Parameters` 分组中，找到 `Input / Output` 组
2. 点击 `Browse Files...` 按钮，选择一个或多个待比对的 [**FASTA 文件**](../file_format/FASTA)。支持多选，选中多个文件时，插件将按顺序依次对每个文件进行比对
3. 默认的 `Save to...` 保存策略会在原始文件所在目录生成一个比对后的 FASTA 文件，文件名会添加后缀 `_m5`（此后缀可自定义）
4. **重要参数**：Muscle 5 提供两种运行模式，分别是常规比对模式 `-align` 和适用于大规模数据集的 `-super5` 模式。您可以在 `Parameters` 组的 `Alignment mode` 下拉框中切换此选项
5. 点击 `Run Muscle 5` 按钮开始比对。所有比对任务完成后，系统会通过消息框进行提示

> [!Note]
>
> Muscle 5 在处理数十万条序列时表现良好，但在比对过长的序列时可能会崩溃，这种情况下不建议进行多序列比对（由于存在结构变异）。如果坚持要进行多序列比对，请切换到 [**MAFFT**]()。

如需排查任何错误，请查看 `Console` 标签页中的日志信息