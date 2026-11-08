> **Legacy page.** This tutorial predates YR-MPE v1.1.0. For the current interface, menu names and screenshots use the [user manual](https://github.com/Gipsy-The-Sheller/YR-MPE/raw/main/docs/manual/manual.pdf) and [case studies](https://github.com/Gipsy-The-Sheller/YR-MPE/raw/main/docs/cases/cases.pdf).

# Tutorial: General Bayesian Inference with MrBayes

## 教程：使用MrBayes进行通用贝叶斯推断

[English](#English) | [中文](#中文)

> **Abbreviations:**
>
> BI: Bayesian Inference
>
> MCMC: Markov Chain Monte Carlo
> 
> MC³: Metropolis-Coupled Markov Chain Monte Carlo

## English

In this tutorial we will learn basic concepts of Bayesian inference, Markov Chain Monte Carlo (MCMC) and take MrBayes as an example to learn how to set up, run, diagnose and summarize a Bayesian inference phylogeny.

## 0. Basic Concepts

### 0.1 Bayes Formula and Bayes statistics

> [!NOTE]
> 
> I know that for novices (especially without mathematical or computational background) it seems hard to understand. So will not discuss a lot on the definition, but illustrate the theory straight by examples.

The Bayesian Formula:

$$P(x|D) = \frac{P(D|x) \cdot P(x)}{P(D)}$$

represents the probability of event x happening under a certain background (event D). For molecular phylogenetics, x refers to a tree / a set of parameters we need to estimate or evaluate, while D refers to the data we have (incl. sequence alignments, model schemes, etc.).

$P(x|D)$ is called the posterior probability, which is the probability of event x happening under the certain background D. $P(x)$ is called the prior probability, which is the probability of occurrence of solely event x without specific conditioning. $P(D|x)$ is called the likelihood, which represents the probability of observing data D given that event x occurs. $P(D)$ is called the marginal probability, 
which is the total probability of observing data D.

Taken that the definitions are hard to understand, we will use the following examples to better illustrate the concepts:

> **Example 1**
>
> One day you had a severe stomach ache. At first you did not know the cause of your illness. Then you found the chip you ate yesterday was expired, and you bet it is the culprit.

In example 1, you initially do not know the exact cause of your illness. You may have no idea or a few assumptions, from expired coffee to a bad diet. They are seemingly more correlated to a stomach ache (relatively higher $P(x)$, x = \<something\> is the cause of the stomach ache). Then you find the chip expired, which provides a more comprehensive evidence $D$ (my stomach ached and the chip is expired). You think that if the chip is the culprit, then $D$ is likely to be observed (a bigger likelihood $P(D|x)$), i.e. if expired chip causes a stomach ache, then you may ill, plus the chip is expired. Then you can assert that the chip is the cause of your stomach ache (a biggest posterior probability $P(x|D)$ for x: the chip is the cause of the stomach ache). In the process, as $P(D)$ is a fixed value, you ignored it and only compared relative posterior probabilities of different assumptions.

> **Example 2**
>
> As an evolutionary biologist, you certainly do not have a time machine to catch a glimpse of the real evolution process. However, you may have several assumptions, and have evidences to test them.

In example 2, for a group of taxa, you initially do not know their evolutionary relationships (denote a relationship as x, then all $P(x)$ are equal) or you may have several assumptions (their $P(x)$ are equal, while others are zero). You also have evidences $D$, which are sequence alignments and substitution models. Then you can calculate the likelihood under each relationship (i.e. $P(D|x)$) just as maximum likelihood method usually do, and in the end get the posterior probability ($P(x|D)$) of each assumption. Then you may choose one or some with the highest posterior probability.

### 0.2 Why MCMC and how to use it?

The solutions of Bayesian inference phylogenies exist in a high-dimensional space. Therefore, posterior distributions are hard to solve directly. Under such circumstances, approximate solutions are needed. MCMC is a powerful tool to solve such problems.

Computational complexity is another important limitation. The number of possible topologies boosts significantly with the increase of taxa: for 4 taxa, there are 15 unrooted topologies; for 5, 105; for 6, 945; for 10, 2,027,025. We therefore certainly cannot calculate posterior probability for each topology, but need a heuristic solution like mountain climbing in ML tree search.

MCMC uses the random sampling of Monte Carlo methods to approach the posterior distribution, and calculate the posterior probability. What's different from common Monte Carlo methods is that the random sampling process is guided by a prior distribution.

The following flowchart shows the basic process of MCMC, taking `Metropolis-Hastings` as an example:

```mermaid
flowchart TD
A[Original sample] --> C
B[Proposal Distribution] --> C
C[Random Sampling] --> J[Calculate Posterior Probability]
J --> E
E[Posterior of new sample > Posterior original sample] --> F[Accept Sample]
J --> H[Posterior of new sample < Posterior of original sample]
H --> I[Randomly accept or reject Sample*]
F --> K[Store sampling point]
I --> K
K --> L[Repeat Steps]
L --> M[Convergence]
M --> N[Summary]
N --> O[Posterior Distribution]
```

> \* by comparing posterior ratio with a random number ∈ Uniform(0,1)

#### 0.2.1 Sampling

In each generation, the MCMC generates a new sample and make state transition according to the posterior probability comparison. MCMC surely moves to the new sample when it is with a higher posterior probability, and may move to the new sample when it is with a lower posterior probability (under this circumstance, the acceptance rate is positively correlated to the posterior probability). Therefore, the overall transition tendancy is towards the zone with higher posterior probability, while the acceptances under lower posterior probabilities ensure more sufficient exploration of the parameter space (but not the stop at the highest posterior probability).

When we start from a (e.g. random) point with a lower posterior probability, we will quickly move to the higher posterior probability zone. Then the chain of MCMC will converge to the solution, as samples of the following generations **approach the solution distribution\***, i.e. for an array of converged generations, **the posterior distribution is our goal**.

* * *

\* Why (optional for understanding the tutorial):

Taking normal distribution $N(μ, \sigma^2)$ as an example: Now we do not know any detail of this distribution and assumes a uniform prior distribution. Then, let us start our first sample from the peak of the distribution (the scene that a chain have converged), and the posterior probability of the next sample cannot be higher than the first sample.

The probability density function (PDF) of the normal distribution is:
$$f(x|\mu, \sigma^2) = \frac{1}{\sqrt{2\pi\sigma^2}}exp({-\frac{(x-\mu)^2}{2\sigma^2}})$$

For a sample x, 

$$L(x)\propto exp(\frac{-(x-\mu)^2}{2\sigma^2}) $$

$$P(x | D) = \frac{L(x) \cdot P(x)}{P(D)} \propto L(x) \cdot P(x)$$

where $L(x)$ is likelihood, i.e. $P(D | x)$.

As we assumes a uniform prior distribution, then the prior probability is constant, so the posterior probability is proportional to the likelihood:

$$P(x | D) \propto L(x)$$

Therefore, the posterior probability proportion of a new sample x1 versus the first sample x0 is:

$$\frac{P(x_1 | D)}{P(x_0 | D)} = \frac{exp(\frac{-(x_1-\mu)^2}{2\sigma^2})}{exp(\frac{-(x_0-\mu)^2}{2\sigma^2})} = \frac{\frac{1}{\sqrt{2\pi\sigma^2}} \cdot exp(\frac{-(x_1-\mu)^2}{2\sigma^2})}{\frac{1}{\sqrt{2\pi\sigma^2}} \cdot exp(\frac{-(x_0-\mu)^2}{2\sigma^2})} = \frac{f(x_1|\mu, \sigma^2)}{f(x_0|\mu, \sigma^2)}$$

and for sample x1, we sample a random number u from a uniform distribution $Uniform(0,1)$. When the posterior proportion is bigger than u, we accept the new sample. Therefore, The acceptance probability is:

$$P(Acceptance) = \int_0^\frac{P(x_1 | D)}{P(x_0 | D)} du = \frac{P(x_1)}{P(x_0)} \propto P(x_1) \propto L(x_1) \propto f(x_1|\mu, \sigma^2)$$

, as x0 is a fixed point, corresponding to fixed prior and posterior probabilities. Therefore,

$$P(Acceptance) \propto P(x_1) \propto L(x_1) \propto f(x_1|\mu, \sigma^2)$$

which means that the acceptance distribution corresponds to our intended normal distribution. Therefore, by sampling thousands of times from the peak, the MCMC will approach $N(μ, \sigma^2)$.

More universally, for other distributions this conclusion also establishes. For a unknown distribution $F$ with pdf $f(x|args)$:

$$P(Acceptance) \propto P(x_1) \propto L(x_1) \propto f(x_1|args) $$

* * *

#### 0.2.2 Burn-in

Now we know that MCMC approaches the solution distribution when it has converged, and the posterior distribution is the solution distribution. Therefore, to get it right, we need to discard, or **burn** the first few generations when the chain is still exploring the parameter space and constantly moving to the higher posterior probability zone. This is called **burn-in**.

#### 0.2.3 Summarization and Consensus

From a converged and finely burned MCMC chain, we can summarize the samples and get the posterior distribution. For some numercial samples, we can get their mean value, median value, and standard deviation straight. 

However, in molecular phylogenetics, our main samples are not numerical, but a set of tree topologies. A standard MCMC run outputs a table (containing all sample's diagnostic parameters for MCMC) and a tree list (all sample's topology). To summarize hundreds of thousands of tree to a single representative topology as the final result, we need special methods, namely, **consensus**.

There are multiple consensus methods, e.g. majority-rule comsensus adopted by MrBayes, and maximum clade credibility tree (MCC) adopted by BEAST. This tutorial will not discuss these methods in detail. You may move to maximum likelihood tree tutorial to learn more about majority-rule consensus.

### 0.3 Metropolis-Coupled Markov Chain Monte Carlo for MrBayes

> Assume that you want to climb the highest mountain of the world, but you now lack necessary geological knowledge (like those about Tibetan plateau). Then you may be limited by your scope, and regard the mountain near your home city as the highest. But if you are in a outdoor club, then you may get additional information for your climb, or have mates to explore the highest mountain. You can seek mountains seperately in the whole world, but not climb one in a hurry.

In the high-dimensional space for tree topology, there are usually multiple peaks, namely zones with local maximum posterior probability, but **not always the global maximum posterior probability**. MCMC may sometimes be stuck in these local maxima. One method to avoid this is to use **Metropolis-Coupled Markov Chain Monte Carlo (abbr. MCMCMC or MC³)**, which is a method to combine multiple MCMC chains to explore the whole parameter space.

For a MC³ run, there are multiple MCMC chains, of which one is a **cold chain**, and others are **hot chains**. Hot chains tend to transit more in a single move, thus are suitable for exploring the whole parameter space, while cold chain explores a small zone in detail and is more easy to converge. To avoid local maxima, hot chains and the cold chain are designed able to swap. That's to say, when a hot chain enters a region with similar or higher posterior probability than the cold chain, cold chain may swap with the hot chain, to explore the region to see if there is a peak with higher posterior probability.

### 0.4 Bayesian model selection and averaging

In Bayesian inference, there are 2 methods to select best-fit model: Bayesian model comparison or Bayesian model averaging.

**Bayesian model comparison**

In Bayesian formula, marginal likelihood $P(D)$ can be calculated:

$$
P(D) = \int P(D | \theta) P(\theta)
$$

$P(D | \theta) P(\theta)$ is directly proportional to the posterior probability $P(\theta | D)$. Therefore, marginal likelihood can be deemed as the integral of posterior probability of all samples (or in the whole parameter space $D$). It can then measure the possibility of the background (model assumption) itself. A better model should then have a bigger marginal likelihood.

To compare two models quantatively, we calculate their Bayes factor:

$$
\text{BF}_{12} = \frac{P(D_1)}{P(D_2)}
$$

where $D_1$ and $D_2$ are under 2 models to compare. $\text{BF}_{12} > 1$ supports the former model.

In practical use, marginal likelihoods and Bayes factor are hard to be calcculated directly, but can be estimated with different methods: simple harmonic mean estimator (**integrated by MrBayes**, with big standard deviation), path sampling \[1\], thermodynamic integration \[2\] or stepping-stone sampling \[3\] (**integrated by MrBayes, can be enabled by replacing the mcmc command with ss**).

> 1. Gelman, A., & Meng, X.-L. (1998). Simulating Normalizing Constants: From Importance Sampling to Bridge Sampling to Path Sampling. Statistical Science, 13(2), 163–185.
> 2. Lartillot N, & Philippe H (2006). Computing Bayes factors using thermodynamic integration. Systematic Biology, 55(2), 195–207. 10.1080/10635150500433722
> 3. Xie W, Lewis PO, Fan Y, Kuo L, & Chen MH (2011). Improving marginal likelihood estimation for bayesian phylogenetic model selection. Systematic Biology, 60(2), 150–160. 10.1093/sysbio/syq085


> [!NOTE] Bayesian information criterion
> The **Bayesian information criterion (BIC)** is used in maximum likelihood method to evaluate a certain model. It is overall negatively correlated with the marginal likelihood:
>
> $$
> \mathrm{BIC} = -2\log{L} + k\log{n}
> $$
>
> in which $L$ stands for the maximum likelihood $P_{max}(D | \theta)$, and $n$ stands for the number of independant parameters, which makes fast model evaluation for Bayesian inference under Frequentist statistics framework viable.
>
> In practical use, a smaller BIC, or a bigger marginal likelihood, stands for a more mathematically optimal model.

**Bayesian model averaging**

By comparing Bayes factor we can choose the optimal model to use. However, in some cases there is no absolutely 'correct' model (e.g. empirical amino acids substitution models like `JTT` / `WAG`, estimated with different datasets). Under such circumstance, it is more robust to comprihensively consider and integrate each model.

Then, the model itself is also evaluated with mcmc. Then, the etimated overall posterior pribability is:

$$
P(\theta | D) = \sum_{i=1}^{N}P(\theta | M_i, D) * P(M_i | D)
$$

For each model, its overall posterior probability is:

$$
P(M_i | D) \propto P(D | M_i) * P(M_i) 
$$

P(D | M_i) is the marginal likelihood of the model. If we assume a uniform distribution of model prior, then the model posterior probability is directly proportional to the marginal likelihood under the corresponding model.

Then, you may use the mixed model, or do Bayesian model comparison and select best-fit model by its maximum posterior probability. As the samping frequency $F(M)$ of each model directly proportional to its posterior probability, Bayesiann factor $\text{BF}_{12}$ can be roughly calculated as:

$$
\text{BF}_{12} = \frac{F(M_1)}{F(M_2)}
$$



One of the popular Bayesian averaging model estimator is the plugin `bModelTest` in BEAST2.

### 0.5* Marginal likelihood (and Bayes factor) estimation with MC³ and Stepping-Stone (SS) method

> Fredrik Ronquist, Maxim Teslenko, Paul van der Mark, Daniel L. Ayres, Aaron Darling, Sebastian Höhna, Bret Larget, Liang Liu, Marc A. Suchard, John P. Huelsenbeck, MrBayes 3.2: Efficient Bayesian Phylogenetic Inference and Model Choice Across a Large Model Space, Systematic Biology, Volume 61, Issue 3, May 2012, Pages 539–542, DOI:10.1093/sysbio/sys029

In the Bayesian formula given at very beginning, 

$$P(x|D) = \frac{P(D|x) \cdot P(x)}{P(D)}$$

This is for a single sample. Our examples did not need to solve the absolute posterior probability, so we then ignored $P(D)$, the marginal probability (also known as marginal likelihood). However, in this section marginal likelihood is essential and will be discussed.

By transforming the formula, we can get the following:

$$P(D) = \frac{P(D|x) \cdot P(x)}{P(x|D)} $$

That is to say, if we need to calculate marginal likelihood directly, with a single sample, then we should know the absolute posterior probability, which is iunreal and problematic in logic.

However, if we think about the meaning of marginal likelihood, then it is the probability of our observed events, while $P(x|D)$ is the probability of our interested phenomenon under the events. For example,

> $P(x | D)$: The probability of smoking in lung cancer patients
>
> $P(D)$: The probability of lung cancer
>
> $P(D|x)$: The likelihood of smoking in lung cancer patients, or the probability of lung cancer given smoking
>
> $P(x)$: The probability of smoking

Surely we cannot investigate the overall status of lung cancer very well, with only the data from smoker patients. Instead, we need to observe all lung cancer patients.

Back to marginal likelihood. It actually can be calculated by the following integration:

$$P(D) = \int P(D|x) \cdot P(x) dx$$

where we need to integrate all possible events evenly, but not only those with high posterior probability selected by MCMC (which introduce biases), which is actually hard to operate, as the actual space is too large to be explored. Therefore approximate methods are used.

Assume we have a total of N people to investigate. If we need to use them to estimate the probability of lung cancer, then we may use random sampling to select a small part of them to statistics. This is like a prior distribution, when we did not know the probability differences and assume all potential samples equal.

However, if smoke (x) definiteluy causes lung cancer, then, for MCMC, lung cancer patients are with higher pssibility to smoke (i.e. a bigger likelihood), therefore with higher posterior probability, and it samples more of them, but not healthy people, as sampling frequancy correlates with posterior probability, illustrated in 0.2.1.

We need to sample from the prior distribution $P(x)$, but not the posterior distribution $P(D|x)$. However, it is nearly impossible to implement straightly.

MrBayes provides 2 methods to estimate marginal likelihood: 1) harmonic mean method (simple but inaccurate); 2) Stepping-Stone (SS) method (accurate).

**Simple harmonic mean estimator**

> Michael A. Newton, Adrian E. Raftery, Approximate Bayesian Inference with the Weighted Likelihood Bootstrap, Journal of the Royal Statistical Society: Series B (Methodological), Volume 56, Issue 1, January 1994, Pages 3–26, https://doi.org/10.1111/j.2517-6161.1994.tb01956.x

The marginal likelihood $P(D)$ can be simply calculated as:

$$
P(D) = \left(\frac{1}{N}\sum_{i=1}^{N}\frac{1}{P(D|\theta)}\right)^{-1}
$$

, where samples are obtained by uniformly sampling from posterior distribution (e.g. the converged chain of MCMC).

Model comparison can be performed by comparing $M_H$ of different models, or calculate Bayes factor.

Proof.

According to Bayes formula, the expected value of $\frac{1}{P(D|\theta)}$, when sampling from posterior probability, can be calculated as:

$$
\int \frac{1}{P(D | \theta)} P(\theta|D) d\theta= \int \frac{\frac{P(D|\theta)P(\theta)}{P(D)}}{P(D|\theta)} d\theta= \int \frac{1}{P(D)} P(\theta)d\theta = \frac{1}{P(D)}$$

Therefore,

$$
P(D) = \left(\int\frac{1}{P(D|\theta)}P(\theta|D)d\theta\right)^{-1}
$$

when sampling limited data from posterior distribution:

$$
P(D) = \left(\frac{1}{N}\sum_{i=1}^{N}\frac{1}{P(D|\theta)}\right)^{-1}
$$

**Stepping-Stone (SS) method**

> 

From Bayesian formula, we know:

$$P(D|x) \propto P(x|D) \cdot P(x)$$

as marginal likelihood is a fixed value.

The Stepping-Stone (SS) method do not sample straightly from $P(x)$, but introduces a temperature parameter $\beta$ to likelihood function, and defines:

$$P_\beta(x | D) = P(D|x) ^ \beta \cdot P(x), \beta \in [0,1]$$

When $\beta = 1$, this value is the posterior probability. While when $\beta = 0$, this value is the prior probability, where we should sample from, to calculate margianl likelihood. $\beta < 1$ refers to a probability 'less likely' to be affected by the likelihood. It do not represents a standard posterior probability, but can still converge in a MCMC chain.

Owing to less affected by likelihood, some points rejected in standard Metropois-Hastings sampling (with standard posterior probability) tend to be accepted more in $0 <\beta < 1$.

* * *

**Why (optional for understanding this tutorial)**

$$P(Acceptance)' = \int_0^\frac{P_\beta(x_1|D)}{P_\beta(x_0|D)}du
= \int_0^\frac{P(x_1) \cdot P(D|x_1) ^ \beta}{P_(x_0) \cdot P(D|x_0) ^ \beta}du
= \frac{P(x_1) \cdot P(D|x_1) ^ \beta}{P_(x_0) \cdot P(D|x_0) ^ \beta}

\\

P(Acceptance) = \frac{P(x_1 | D)}{P(x_0 | D)} = \frac{P(x_1) \cdot P(D|x_1)}{P(x_0) \cdot P(D|x_0)}

\\
\therefore \frac{P(Acceptance)'}{P(Acceptance)} = \frac{P(D|x_1) ^ {\beta-1}}{P(D|x_0) ^ {\beta-1}} = (\frac{P(D|x_1)}{P(D|x_0)})^{\beta-1}
$$

For a originally rejected sample, if the prior distribution is a uniform distribution, then $P(x|D) \propto P(D|x)$, and $\frac{P(D|x_1)}{P(D|x_0)} < 1$, as the posterior probability od x1 is less than x0. $\beta-1 < 0$. Therefore, $\frac{P(Acceptance)'}{P(Acceptance)} > 1$, namely $P(Acceptance)' > P(Acceptance)$.

* * *

By using multiple $\beta$ value to generate multiple MCMC runs, we can then find out the variance tendancy of $P(D|x) \cdot P(x)$. The stepping-stone method finally calculates $P(D)$ by (theoretically) taking the limit:

$$P(D) = \lim_{\beta \to 0} \int P(D | x) \ cdot P(x) dx$$

What is worth noting is that the temperature parameter $\beta$ corresponds to the hot chain temperature in MC³. Therefore, MrBayes can calculate the marginal likelihood using ss method straight for standard analyses, without complex configurations in `BEAST`.

Once the marginal likelihood is calculated, the Bayes factor for 2 MCMC chains is the ratio of their corresponding marginal likelihoods.

## 1. Data Input

The native Mrbayes needs `NEXUS` file as its data and command source. However, `YR-MPE` supports the input file format as `FASTA` or `NEXUS`. Your input file will in the end be converted to `NEXUS` and added up with a MrBayes block.

> [!NOTE]
> If you already has a `NEXUS` file with MrBayes block (`begin mrbayes; ... end;`), you may choose this file and keep `Run MrBayes data block if present` ticked. Then, once `YR-MPE` detected the data block, all following settings will be invalid and the original file will be directly sent to MrBayes.

## 2. Model Selection: Information Criteria or Bayesian inference?

The Bayes factor for Bayesian model selection can be evaluated with BIC value, or the default harmonic mean estimator of MrBayes (for more about theory, see section **0.5**).

To estimate model BICs, you should pre-run `ModelFinder` plugin. In `YR-MPEA`, it can be found as `MODEL - Find Best Substitution Model (ML)`. The default information criterion applied is **BIC**. Run without alternate it and the first model shown in `Output preview` page is the best model according to **BIC**.

> [!IMPORTANT]
> #### Resolve model incompatibility
>
> Many substitution matrices provided by IQ-Tree (Modelfinder) is not implemented with MrBayes. The table 1 listed below displays all compatible nucleotide substitution models implemented with nst and state frequencies.
>
> Amino acids substitutions (table 2) are mainly modeled by empirical rate matrices (e.g. JTT), except for Poisson (JC-like) model (equal rates, equal state frequencies), Equalin (F81-like) model (equal rates, variable state frequencies), and GTR (so-called GTR20 in ModelFinder) (variable rates and frequencies).

Table 1. Nucleotide substitution models provided by MrBayes.

|Model|$n_{st}$|state frequencies|
|:---|:---|:---|
|JC69 (JC)|1|fixed(equal)|
|F81|1|(estimated)|
|F81+F|1|fixed(empirical)|
|K80 (K2P)|2|fixed(equal)|
|HKY85 (HKY)|2|(estimated)|
|HKY85+F|2|fixed(empirical)|
|SYM|6|fixed(equal)|
|GTR|6|(estimated)|
|GTR+G|6|fixed(empirical)|
|mixed(JC / K2P / SYM)|mixed|fixed(equal)|
|mixed(all models)|mixed|(estimated)|

Table 2. Amino acids substitution models provided by MrBayes

|Model|Category|Region (for empirical models)|Remarks|
|:---|:---|:---|:---|
|Blosum62|empirical|nuclear|Not recommended by [IQ-Tree](https://iqtree.github.io/doc/Substitution-Models#protein-models)|
|Dayhoff|empirical|nuclear||
|Jones (JTT)|empirical|nuclear||
|VT|empirical|nuclear||
|LG|empirical|nuclear||
|WAG|empirical|nuclear||
|mtMAM|empirical|mitochondrial||
|mtREV|empirical|mitochondrial||
|cpREV|empirical|chloroplast||
|rtREV|empirical|viral||
|Poisson (JC-like)|fixed rates|-||
|Equalin (F81-like)|variable rates|-||
|GTR|variable rates|-|Warned by [IQ-Tree](https://iqtree.github.io/doc/Substitution-Models#protein-models) of instability|
|mixed|mixed models|-||

The marginal likelihoods and Bayes factor can be also estimated with MrBayes by harmonic mean estimator or by stepping-stone (ss) sampler. To evaluate Bayes factor by harmonic mean estimator, be aware of the likelihood summarization after mcmc run like this (from Mrbayes manual):

```
Run   Arithmetic mean    Harmonic mean
--------------------------------------
1     -5720.59           -5729.69
2     -5720.75           -5735.25
--------------------------------------
TOTAL -5720.67           -5734.56
--------------------------------------
```

The harmonic mean is the logarithmic marginal likelihood estimation. To compute logarithmic Bayes factor, just calculate the difference of 2 marginal likelihoods. This method is not only for substitution model comparison, but for complex models (like clock model).

## 2.1 use Bayesian model averaging to automatically select models and estimate Bayes factor

To use Bayesian model averaging, just set nst (for nucleotide substitution) or aamodelpr to mixed. Then, different models will have different sampling frequencies (i.e. posterior probability) in an mcmc run. Owing to that all models are with equal prior probability (uniform prior distribution), their likelihoods (marginal likelihood) are proportional to posterior probability. Therefore, sampling frequency ratio is the rough estimation of Bayes factor (see **0.4**).

## 3. MC³ Settings

These settings are for better Bayesian inference results, despite the sacrifice of time and performance.


**generations and sampling frequencies**

This decides the length of MCMC samples. More samples are required if the MCMC has tend to a specific peak but does not converge well.

**runs and chains**

These are for the robustness of MCMCMC. Parallel runs are independent so that they can diagnose and avoid random convergence to some local optimal solutions. Also, the hot chains (i.e. the chains, except for 1 cold chain) make more comprehensive exploration of parameter space so that avoid the convergence to the local optimal solutions.

**burnin**

The burnin fraction or burnin states discards an initial section of MCMC samples when the chain has not stabilize to a certain value, respectively by a ratio (e.g. the first 25%) or a number (e.g. the first 100000 generations). Enough burnin is essential for the correct evaulation of posterior distribution. 

## 4. Convergence Diagnostics

There are several methods to diagnose MCMC convergence.

### 4.1 Cross-chain convergence diagnostics

**The average standard deviation of split frequencies (ASDSF)**

In the log of Mrbayes, the ASDSF is calculated and printed every few generations:

```
6000 -- (-2593.217) (-2594.555) (-2595.840) [-2595.337] * [-2606.541] (-2596.241) (-2598.895) (-2600.595) -- 0:00:03
7000 -- (-2601.235) (-2603.992) [-2596.792] (-2597.550) * (-2603.897) (-2596.806) [-2594.414] (-2598.688) -- 0:00:02
8000 -- [-2592.062] (-2587.436) (-2592.614) (-2591.145) * (-2602.507) (-2596.233) (-2598.072) [-2604.596] -- 0:00:01
9000 -- (-2597.008) (-2599.116) [-2597.410] (-2590.762) * (-2592.980) (-2597.874) [-2590.387] (-2600.183) -- 0:00:00
10000 -- (-2593.882) (-2585.249) [-2588.240] (-2595.263) * [-2593.256] (-2597.082) (-2603.370) (-2597.397) -- 0:00:00
Average standard deviation of split frequencies: 0.093117
```

The approach of ASDSF to zero indicates the convergence of parallel runs. In empirical cases, ASDSF < 0.01 indicates good convergence and < 0.05 ensures good estimation of posterior distribition.

**The potential scale reduction factor (PSRF)**

The PSRFs are calculated by `sump`, once the MCMC run is completed: 

```
95% HPD Interval
Parameter      Mean      Variance     Lower       Upper       Median    min ESS*  avg ESS    PSRF+
TL          2.056539    0.218414    1.384096    2.894625    2.030117      4.12      6.56    0.943
r(A<->C)    0.059393    0.001037    0.008641    0.102769    0.058293      3.28      6.14    1.019
r(A<->G)    0.264712    0.004795    0.128725    0.364767    0.276378      9.00      9.00    0.948
r(A<->T)    0.128236    0.001284    0.078938    0.165647    0.129897      9.00      9.00    1.145
r(C<->G)    0.110334    0.003914    0.013969    0.220370    0.099128      9.00      9.00    1.108
r(C<->T)    0.416276    0.014432    0.211163    0.602275    0.407056      3.58      4.39    0.967
r(G<->T)    0.021048    0.000340    0.001401    0.057035    0.017507      3.55      4.85    1.070
pi(A)       0.283665    0.000212    0.257215    0.305691    0.283031      9.00      9.00    0.998
pi(C)       0.157752    0.000441    0.122453    0.179407    0.163533      5.45      7.22    0.999
pi(G)       0.161723    0.000178    0.133652    0.177333    0.164913      6.22      7.61    0.944
pi(T)       0.396860    0.000266    0.364596    0.416284    0.401401      5.26      7.13    0.963
alpha       0.299339    0.003642    0.193621    0.388076    0.290280      6.91      7.95    1.071
pinvar      0.203690    0.005519    0.079214    0.332220    0.189524      4.82      6.91    1.121

```

The PSRF is the comparison of in-chain variances and cross-chain variances. PSRF approch 1 indicated no significant differences so that good cross-chain convergence.

### 4.2 single chain convergence diagnostics

**The ESS via `sump` or `miniTracer`**

In `YR-MPE`, the traces are accessible via `miniTracer` plugin once a MrBayes run is launched. According to BEAST documentation, ESS of one item > 200 is enough to estimate posterior distribution, and > 100 indicates good convergence.

The overall ESS is also calculated by Mrbayes after MCMC run, by `sump` command.

## 5. Consensus

MrBayes provides majority-rule method to build consensus tree from mcmc sample tree sets. N% majority-rule consensus tree contracts the branches with < N% posterior probabilities. `Halfcompat` is 50% majority-rule consensus. `Allcompat` is 0% majority rule consensus (so do not collapse any branches).

## 6. Visualization

The visualization of sample tree set is via densitree or other software or packages (e.g. ggtree in R). Consensus tree can be visualized with `IcyTree` in `YR-MPE` or other phylogeny viewers like FigTree, iTOL or TVBot.