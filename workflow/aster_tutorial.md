> **Legacy page.** This tutorial predates YR-MPE v1.1.0. For the current interface, menu names and screenshots use the [user manual](https://github.com/Gipsy-The-Sheller/YR-MPE/raw/main/docs/manual/manual.pdf) and [case studies](https://github.com/Gipsy-The-Sheller/YR-MPE/raw/main/docs/cases/cases.pdf).

# Species tree inference with ASTER methods

## 1. Quartet puzzling method

**Quartet**: for 4 taxa A, B, C and D, their probable phylogenetic binary tree topology can be generalized as: ((T1, T2), (T3, T4)), when unrooted. in which Tn is in set {A, B, C and D}. A quartet can be illustrated as:

```
T1        T2
 \       /
  +-----+
 /       \
T3        T4
```

or if rooted:

```
   (balanced)         (catepillar)
        +                   +
       / \                 /\
      /   \               /  \
     /     \             +    \
    /       \           / \    \
   +         +         +   \    \
  / \       / \       / \   \    \
 /   \     /   \     /   \   \    \
T1   T2   T3   T4   T1   T2   T3   T4
```

for taxa A, B, C and D, there are 3 possible unrooted quartets, corresponding to 3 bipartitions: AB | CD, AC | BD and BC | AD. A quartet can be divided into bipartition when split from its only internal branch.

Allman et al. (2010) proved that under multi-species coalescent (MSC) model, for a four-taxa tree (so-called a **quartet**), the most frequent topology appear in gene trees is the most possible topology of species tree, which is the theoretical basis of ASTRAL (and other software in **ASTER**). Legried et al. (2021) further extended this conclusion to the scene under gene duplication and loss (GDL) model, which is the basis of **ASTRAL-Pro**.

>  Allman, E.S., Degnan, J.H. & Rhodes, J.A. Identifying the rooted species tree from the distribution of unrooted gene trees under the coalescent. J. Math. Biol. 62, 833–862 (2011). https://doi.org/10.1007/s00285-010-0355-7

> Legried, B., Molloy, E. K., Warnow, T., & Roch, S. (2021). Polynomial-Time Statistical Estimation of Species Trees Under Gene Duplication and Loss. Journal of computational biology : a journal of computational molecular cell biology, 28(5), 452–468. https://doi.org/10.1089/cmb.2020.0424

## 2. The ASTER software package

**ASTER** includes a set of tools to efficiently search for species tree using quartets obtained from gene trees (ASTRAL-IV, wASTRAL or ASTRAL-hybrid, ASTRAL-Pro), supermatrices (CASTER and SISTER) or HTS reads (WASTER). `YR-MPE` integrates the ASTRAL session (ASTRAL-IV, ASTRAL-Pro 3, wASTRAL) and CASTER-site.

## 3. ASTRAL (incl. wASTRAL and ASTRAL-Pro)

### 3.1 The difference between ASTRAL-IV and wASTRAL

> [!NOTE]
>
>When writing this version of document, the version of ASTER integrated in YR-MPE is **version 1**; while in **version 2** under development, wASTRAL is then included in ASTRAL-IV.

When running ASTRAL, gene trees are split into quartets. However, error exists in some quartet owing to: 1) **long-branch attraction** and **substitution saturation** (corresponding to long  branches); 2) little, fuzzy or conflicted phylogenetic information (corresponding to low branch supports). ASTRAL itself cannot identify these signals and needs manual contraction of poorly-supported branches, while wASTRAL then use them to weight each quartet: quartets with smaller total branch lengths or (and) bigger internal path branch support multiplication will get a higher weight. Then there are 3 mode of wASTRAL: weight by branch lengths, weight by branch supports, or weight by both (ASTRAL-hybrid).

> [!NOTE]
>
> Though it is not specifically benchmarked, I suppose that ASTRAL-hybrid is the most reasonable weighting method, as quartet confidence is not seriously negatively correlated to branch lengths. When lacking phylogenetic information, quartets are with very small branch lengths and randomized topology, but which can be offset by weighting by branch support (since branch supports will be very low then).

### 3.2 ASTRAL-Pro

While ASTRAL and wASTRAL apply a MSC model, ASTRAL-Pro extends to **GDL model** (see section 1), which models gene duplication and loss events. ASTRAL-Pro allows multiple paralogs of a same taxa appear in a gene tree and use them to infer the species tree. Otherwise it equals to ASTRAL. As `YR-MPE` do not explicitly includes gene family analysis pipeline, then using ASTRAL-Pro in `YR-MPE`, in most cases, is identical to using ASTRAL.

## 4. SISTER (not yet implemented) and CASTER

quartet information can not only obtained from gene trees, but also sequence alignments or other character matrices. E.g. for 4 taxa A, B, C and D, a site: character 1 / character 1 / character 2 / character 2, obviously supports the bipartition AB | CD, therefore the quartet ((A, B), (C, D)). CASTER and SISTER take advantage of these information and infer species trees direct from alignments or matrices, not gene trees.

The difference between CASTER and SISTER is the existence of penalization (CASTER) or not (SISTER). 


