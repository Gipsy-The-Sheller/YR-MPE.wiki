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

You may retrieve the fasta file of these data by [NCBI Batch EntreZ](https://www.ncbi.nlm.nih.gov/sites/batchentrez) or YR-MPE's plugin: SeqMatrix.

Once you've finished data retrieval, open YR-MPEA, find the tool button `ALIGN` on top of YR-MPEA interface. Single click, then select `Open Sequence Files`. Chose your fasta file from the popup dialog.

Once the fasta file is successfully loaded, a `Success` message box will pop up and inform that 25 sequences are successfully imported, and an interactive file icon marked green will appear on the interface. To preview the sequences, double-click the icon and an interactive sequence viewer will pop up.

### 2. Multiple sequence alignment

The downloaded sequences are not yet aligned. To align them, click the `ALIGN` tool button -- `Align by...` to click to choose an aligner. Our sequences are non-coding nucleotides, thus, `MAFFT`, `Muscle 5` and `Clustal Omega` are okay. `MACSE` is for protein-coding genes (PCGs) alignment and refinement. It is inappropriate to use it to process non-coding nucleotide sequences \[e.g. nuclear, mitochondrial, chloroplast and prokaryotic rRNAs (18s, 28s, 5.8s, 12s, 16s, 23s) and transcribed spacers, tRNAs and mitogenome's D-loop region\].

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

### 6. Find best-fit substitution model

> [!Note]
> This step can be also performed in step 7-8 with `IQ-Tree`.

Since maximum likelihood phylogenies strongly relies on a proper evolutionary hypothesis (i.e. a substitution model) to estimate a correct tree topology, this step is **important**. A fit model helps algorithms calibrate the substitution process, thus eliminate the influence of underestimated substitutions. 

To select the best-fit model for an alignment, click `MODEL` - `Find Best Substitution Model (ML)` to open the `ModelFinder` wrapper. `ModelFinder` is an ultra-fast and accurate model selector based on maximum likelihood (ML) estimation implemented in `IQ-Tree`.

The main parameter of `ModelFinder` is the `Criterion`, referring to 3 types of **information criteria** - Bayesian information criterion (BIC), Akaike information criterion (AIC) and corrected Akaike information criterion (AICc). These values help evaluate a model's simplicity and effectiveness to a regression. BIC is the default option as recommended by `IQ-Tree`.

After the calculation, a table will be displayed at `Output preview` page, containing models, the natural logarithm of their likelihood (LogL), the value of each criterion and their weights (with prefix `w-`). The best-fit model according to the selected criterion will be displayed on top. click `Import to current platform` to import the model selection results to `YR-MPEA`. After that, `YR-MPEA` will automatically import the best-fit model to downstream analyses and downgrade to a compatible model with most high ranking when the best-fit model isn't compatible in some analyses.

### 7. ML tree search with IQ-Tree

To open the `IQ-Tree` interface, click `PHYLOGENY` - `Maximum Likelihood (ML)` - `IQ-Tree 3`. Then the alignment and the best-fit model (if exists) will be automatically imported to `IQ-Tree`.

If you did not select a model, leave the `Substitution Model` combo box `AUTO`, 4 checkboxes (+G, +I, +R, +ASC) blank, the `State Freq.` combo box `Estimated` and run the program, then `IQ-Tree` will select best-fit model under **BIC** criterion with `ModelFinder` and apply it to the following tree search. If you need to specify a customized model, select the main substitution assumption with `Substitution Model` combo box. `Gamma Distribution`, `Invariable Sites` and `Free Rate Model` are for rate heterogeneity modeling. The spinbox after the `+G` checkbox refers to the count of **gamma categories**. `+ASC` corrects asertain biases for a matrix without constant sites (i.e. a morphological matrix or a SNP matrix) to prevent overestimation of branch lengths, thus isn't applicable in this scene.

If you do not need to test your phylogeny and generate support values (e.g. Bootstrap) for branches, you can now run `IQ-Tree` straight. If not, see **8. Test of Phylogeny**.

### 8. Test of phylogeny (Optional)

`IQ-Tree` provides multiple methods to test a branch. `YR-MPE` integrates 3 of them to its graphical interface, i.e. `Ultrafast bootstrap` (UFBoot) `Approximate Bayes Test` (aBayes), and `Shimodaira-Hasegawa approximate likelihood ratio test` (SH-aLRT). For more information of these methods, please refer to [**IQ-Tree tutorial**](https://iqtree.github.io/doc/Tutorial). You may config these parameters before starting `IQ-Tree`.

### 9. Visualize

Once the phylogenetic reconstruction is finished, the maximum likelihood phylogram will be displayed in an embedded `IcyTree` on `IQ-Tree`'s `Output preview` page. Also, you may import it to `YR-MPEA` and open it in `IcyTree` dialog by clicking a new tree file
icon.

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

Engligh version created by: Zhi-Jie Xu at 2026-2-20

## 中文