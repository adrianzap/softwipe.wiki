To generate a benchmark, we have executed softwipe on a collection of programs, most of which are bioinformatics tools from the area of evolutionary biology. Some of the below tools (genesis, raxml-ng, repeatscounter, hyperphylo) have been developed in our 
[lab](http://www.exelixis-lab.org/). You will find a table containing the code quality scores below. Note that this is subject to change as we are refining our scoring criteria and including more tools.

Softwipe scores for each category are assigned such that the "best" program in each category that is not an outlier obtains a 10 out of 10 score, and the "worst" program in each category that is not an outlier is assigned a 0 out of 10 score. An outlier is defined to be a value that lies outside of [Tukey's fences](https://en.wikipedia.org/wiki/Outlier#Tukey's_fences).

All code quality categories use relative scores. For instance, we calculate the number of compiler warnings per total Lines Of Code (LOC). Hence, we can use those relative scores to compare and rank the different programs in our benchmark. The overall score that is used for our ranking is simply the average over all score categories. You can find a detailed description of the scoring categories and the tools included in our benchmark below. 

| program             | overall | relative score | compiler_and_sanitizer | assertions | cppcheck | clang_tidy | cyclomatic_complexity | lizard_warnings | unique | kwstyle | infer |
|---------------------|---------|----------------|------------------------|------------|----------|------------|-----------------------|-----------------|--------|---------|-------|
| genesis             | 8.6     | 8.8            | 8.0                    | 9.2        | 8.0      | 8.9        | 9.0                   | 9.4             | 8.3    | 8.3     | N/A   |
| hyperphylo          | 8.6     | 8.6            | 8.5                    | 10.0       | 8.6      | 7.8        | 8.9                   | 9.2             | 8.0    | 7.9     | N/A   |
| kahypar             | 8.4     | 8.5            | 6.7                    | 10.0       | 8.3      | 9.0        | 9.0                   | 9.2             | 5.3    | 9.8     | N/A   |
| candy-kingdom       | 8.2     | 8.2            | 10.0                   | 5.5        | 7.2      | 8.6        | 9.2                   | 9.9             | 6.8    | 8.3     | N/A   |
| fastspar            | 8.0     | 7.9            | 9.2                    | 2.0        | 9.9      | 9.6        | 8.8                   | 7.9             | 8.8    | 6.4     | 9.2   |
| bindash-1.0         | 7.9     | 7.9            | 8.3                    | 5.0        | 6.8      | 6.8        | 8.7                   | 9.5             | 7.5    | 9.0     | 9.7   |
| repeatscounter      | 7.6     | 7.7            | 9.2                    | 0.0        | 9.8      | 9.6        | 9.0                   | 10.0            | 3.8    | 9.7     | N/A   |
| naf-1.1.0/unnaf     | 7.6     | 7.5            | 9.9                    | 4.0        | 9.9      | 10.0       | 6.9                   | 7.5             | 7.2    | 3.3     | 9.5   |
| naf-1.1.0/ennaf     | 7.5     | 7.4            | 9.9                    | 10.0       | 9.7      | 10.0       | 7.2                   | 6.7             | 0.0    | 5.2     | 9.0   |
| virulign-1.0.1      | 7.5     | 7.4            | 9.0                    | 1.5        | 9.3      | 9.5        | 7.5                   | 6.2             | 5.9    | 9.5     | 9.1   |
| axe-0.3.3           | 7.5     | 7.5            | 9.1                    | 1.0        | 8.5      | 9.2        | 6.3                   | 7.7             | 8.4    | 9.8     | N/A   |
| ExpansionHunter     | 7.4     | 7.5            | 9.0                    | 2.2        | 9.4      | 8.7        | 9.2                   | 9.7             | 1.5    | 9.5     | N/A   |
| glucose-3-drup      | 7.1     | 7.0            | 8.7                    | 10.0       | 7.2      | 9.6        | 9.0                   | 9.1             | 0.0    | 1.8     | 8.5   |
| raxml-ng            | 7.0     | 7.0            | 9.5                    | 4.3        | 5.8      | 8.8        | 7.8                   | 6.3             | 3.9    | 9.3     | N/A   |
| dawg                | 6.8     | 6.9            | 6.6                    | 2.3        | 7.4      | 9.6        | 9.0                   | 8.6             | 2.2    | 8.7     | N/A   |
| SCIPhI-0.1.7        | 6.5     | 6.5            | 5.2                    | 0.5        | 7.6      | 9.1        | 8.8                   | 9.4             | 7.4    | 3.9     | N/A   |
| ntEdit-1.2.3        | 6.4     | 6.2            | 6.8                    | 0.0        | 7.2      | 9.8        | 7.9                   | 6.7             | 3.8    | 7.7     | 8.1   |
| defor               | 6.4     | 6.4            | 0.0                    | 0.0        | 5.8      | 10.0       | 6.9                   | 6.4             | 9.0    | 9.4     | 10.0  |
| swarm               | 6.2     | 6.2            | 10.0                   | 0.3        | 9.4      | 0.3        | 8.0                   | 7.7             | 4.3    | 10.0    | N/A   |
| lemon               | 6.1     | 6.0            | 10.0                   | 2.6        | 5.2      | 8.3        | 8.3                   | 8.3             | 0.0    | 4.0     | 8.4   |
| treerecs            | 6.1     | 6.1            | 7.5                    | 1.8        | 6.4      | 5.6        | 9.0                   | 9.0             | 1.6    | 7.5     | N/A   |
| BGSA_CPU-1.0        | 6.0     | 5.4            | 5.2                    | 0.0        | 2.1      | 10.0       | 7.5                   | 6.8             | 8.2    | 9.4     | 5.1   |
| IQ-TREE-2.0-rc1     | 6.0     | 5.7            | 3.2                    | 2.1        | 6.3      | 7.9        | 8.4                   | 8.0             | 4.8    | 6.3     | 7.2   |
| dr_sasa_n           | 5.9     | 6.0            | 0.0                    | 0.0        | 9.8      | 9.8        | 2.9                   | 2.2             | 9.2    | 9.9     | 9.2   |
| emeraLD             | 5.8     | 5.5            | 0.1                    | 0.0        | 8.7      | 6.9        | 6.3                   | 5.3             | 9.0    | 8.6     | 7.2   |
| copmem-0.2          | 5.6     | 5.7            | 10.0                   | 0.2        | 7.9      | 7.5        | 8.5                   | 7.8             | 4.2    | 4.5     | 0.0   |
| samtools            | 5.6     | 5.6            | 10.0                   | 1.3        | 6.8      | 5.0        | 4.4                   | 2.7             | 8.3    | 6.1     | N/A   |
| seq-gen             | 5.5     | 5.6            | 7.7                    | 0.0        | 6.7      | 7.5        | 5.7                   | 5.2             | 8.9    | 2.5     | N/A   |
| dna-nn-0.1          | 5.3     | 5.2            | 5.2                    | 4.1        | 7.5      | 5.2        | 6.7                   | 5.0             | 6.1    | 7.8     | 0.0   |
| sf                  | 5.2     | 5.2            | 6.9                    | 1.1        | 4.5      | 7.5        | 3.9                   | 1.4             | 8.3    | 7.7     | N/A   |
| cryfa-18.06         | 5.1     | 5.1            | 8.0                    | 0.9        | 3.3      | 8.0        | 6.3                   | 6.0             | 2.7    | 0.8     | 10.0  |
| ngsLD               | 5.1     | 5.0            | 8.2                    | 0.0        | 7.6      | 4.2        | 5.0                   | 3.9             | 8.3    | 7.9     | 0.8   |
| HLA-LA              | 4.9     | 4.5            | 5.5                    | 10.0       | 4.7      | 4.8        | 5.0                   | 4.1             | 2.9    | 3.1     | 4.4   |
| iqtree1.6.10        | 4.9     | 4.9            | 0.1                    | 4.3        | 3.7      | 1.9        | 8.3                   | 7.8             | 6.2    | 7.0     | N/A   |
| prequal             | 4.6     | 4.4            | 0.0                    | 5.9        | 3.0      | 9.9        | 6.0                   | 4.0             | 1.0    | 2.8     | 8.8   |
| vsearch             | 4.6     | 4.6            | 4.2                    | 0.0        | 8.1      | 0.2        | 5.0                   | 3.9             | 5.5    | 9.6     | N/A   |
| prank               | 4.6     | 4.5            | 4.2                    | 5.1        | 0.3      | 6.4        | 7.0                   | 6.6             | 1.1    | 5.8     | N/A   |
| minimap             | 4.5     | 4.4            | 2.8                    | 2.6        | 5.1      | 0.8        | 6.1                   | 5.2             | 8.0    | 5.1     | N/A   |
| phyml               | 4.4     | 4.4            | 8.9                    | 4.9        | 4.4      | 0.4        | 4.4                   | 2.8             | 5.7    | 3.5     | N/A   |
| clustal             | 4.2     | 4.3            | 5.6                    | 3.1        | 6.6      | 2.6        | 3.9                   | 2.5             | 5.3    | 3.9     | N/A   |
| mrbayes             | 4.1     | 4.1            | 9.3                    | 1.5        | 8.0      | 6.3        | 0.0                   | 0.1             | 2.9    | 4.4     | N/A   |
| tcoffee             | 4.1     | 4.2            | 4.8                    | 0.0        | 5.5      | 7.4        | 4.4                   | 3.3             | 4.1    | 3.2     | N/A   |
| crisflash           | 4.1     | 4.0            | 0.9                    | 0.0        | 5.0      | 10.0       | 5.4                   | 4.1             | 6.2    | 4.9     | 0.0   |
| gadget              | 4.0     | 4.0            | 7.4                    | 0.0        | 6.7      | 3.0        | 0.4                   | 0.1             | 5.4    | 9.1     | N/A   |
| PopLDdecay          | 3.9     | 3.8            | 7.9                    | 0.0        | 8.9      | 10.0       | 0.1                   | 0.0             | 0.0    | 0.0     | 8.6   |
| cellcoal            | 3.8     | 3.6            | 9.2                    | 0.0        | 6.0      | 0.0        | 0.8                   | 0.1             | 7.2    | 6.9     | N/A   |
| bpp                 | 3.8     | 3.6            | 8.7                    | 0.0        | 1.7      | 6.4        | 0.7                   | 0.1             | 7.8    | 4.7     | N/A   |
| ms                  | 3.7     | 3.7            | 6.5                    | 0.0        | 0.0      | 3.4        | 6.2                   | 5.3             | 8.1    | 0.0     | N/A   |
| mafft               | 3.2     | 3.1            | 8.2                    | 0.0        | 6.3      | 3.3        | 0.3                   | 0.4             | 0.8    | 6.5     | N/A   |
| athena              | 2.9     | 2.8            | 3.7                    | 0.0        | 0.8      | 2.0        | 4.8                   | 2.4             | 1.0    | 8.2     | N/A   |
| covid-sim-0.13.0    | 2.5     | 2.4            | 6.7                    | 0.0        | 5.7      | 0.0        | 0.0                   | 0.0             | 7.3    | 0.3     | N/A   |
| indelible           | 1.4     | 1.0            | 0.8                    | 0.0        | 0.9      | 1.1        | 0.7                   | 0.8             | 7.2    | 0.0     | N/A   |

## Tools included 

Bioinformatics-related tools:
* `indelible 1.03` simulates sequence data on phylogenetic trees [paper](https://academic.oup.com/mbe/article/26/8/1879/980884)
* `ms` population genetics simulations [paper](https://academic.oup.com/bioinformatics/article/18/2/337/225783)
* `mafft 7.429` multiple sequence alignment [paper](https://academic.oup.com/mbe/article/30/4/772/1073398)
* `mrbayes 3.2.6` Bayesian phylogenetic inference [paper](https://academic.oup.com/sysbio/article/61/3/539/1674894)
* `bpp 3.4` multispecies coalescent analyses [paper](https://academic.oup.com/mbe/article/35/10/2585/5057515)
* `tcoffee` multiple sequence alignment [paper](https://www.sciencedirect.com/science/article/pii/S0022283600940427)
* `prank 0.170427` multiple sequence alignment [paper](https://science.sciencemag.org/content/320/5883/1632)
* `sf (SweepFinder)` population genetics [paper](https://genome.cshlp.org/content/15/11/1566.long)
* `seq-gen 1.3.4` phylogenetic sequence evolution simulation [paper](https://www.ncbi.nlm.nih.gov/pubmed/9183526)
* `dawg 1.2` phylogenetic sequence evolution simulation [github](https://github.com/reedacartwright/dawg)
* `repeatscounter` evaluates quality of a data distribution for phylogenetic inference [github](https://github.com/BenoitMorel/RepeatsCounter/)
* `raxml-ng 0.8.1` phylogenetic inference [paper](https://academic.oup.com/bioinformatics/advance-article/doi/10.1093/bioinformatics/btz305/5487384)
* `genesis 0.22.1` phylogeny library [github](https://github.com/lczech/genesis)
* `minimap 2.17-r943` pairwise sequence alignment [paper](https://academic.oup.com/bioinformatics/article-abstract/34/18/3094/4994778?redirectedFrom=fulltext)
* `Clustal Omega 1.2.4` multiple sequence alignment [paper](https://www.embopress.org/cgi/doi/10.1038/msb.2011.75)
* `samtools 1.9` utilities for processing SAM (Sequence Alignment/Map) files [paper](https://academic.oup.com/bioinformatics/article/25/16/2078/204688?searchresult=1)
* `vsearch 2.13.4` metagenomics functions [paper](https://www.ncbi.nlm.nih.gov/pubmed/27781170) [github](https://github.com/torognes/vsearch)
* `swarm 3.0.0` amplicon clustering [paper](https://www.ncbi.nlm.nih.gov/pubmed/26713226) [github](https://github.com/torognes/swarm)
* `phyml 3.3.20190321` phylogenetic inference [paper](https://www.ncbi.nlm.nih.gov/pubmed/20525638)
* `IQ-TREE 1.6.10` phylogenetic inference [paper](https://academic.oup.com/mbe/article/32/1/268/2925592)
* `cellcoal 1.0.0` coalescent simulation of single-cell NGS genotypes [github](https://github.com/dapogon/cellcoal)
* `treerecs 1.0` species- and gene-tree reconciliation [gitlab](https://gitlab.inria.fr/Phylophile/Treerecs)
* `HyperPhylo` judicious hypergraph partitioning, for creating a data distribution for phylogenetic inference [paper](https://www.biorxiv.org/content/10.1101/579318v1)
* `HLA*LA` - HLA (human leukocyte antigen) typing from linearly projected graph alignments [paper](https://academic.oup.com/bioinformatics/article/35/21/4394/5426702)
* `Dna-nn 0.1` implements a proof-of-concept deep-learning model to learn relatively simple features on DNA sequences [paper](https://academic.oup.com/bioinformatics/article-abstract/35/21/4408/5466455?redirectedFrom=fulltext)
* `ntEdit 1.2.3` scalable genome sequence polishing [paper](https://academic.oup.com/bioinformatics/article/35/21/4430/5490204)
* `lemon` framework for rapidly mining structural information from Protein Data Bank [paper](https://academic.oup.com/bioinformatics/article/35/20/4165/5380765)
* `DEFOR` depth- and frequency-based somatic copy number alteration detector [paper](https://academic.oup.com/bioinformatics/article/35/19/3824/5376513)
* `naf 1.1.0` Nucleotide Archival Format for lossless reference-free compression of DNA sequences [paper](https://academic.oup.com/bioinformatics/article/35/19/3826/5364265)
* `ngsLD` - Evaluating linkage disequilibrium using genotype likelihoods [paper](https://academic.oup.com/bioinformatics/article/35/19/3855/5418793)
* `dr_sasa 0.4b` - Calculation of accurate interatomic contact surface areas for quantitative analysis of non-bonded molecular interactions [paper](https://academic.oup.com/bioinformatics/article/35/18/3499/5304363)
* `Crisflash` software to generate CRISPR guide RNAs against genomes annotated with individual variation [paper](https://academic.oup.com/bioinformatics/article/35/17/3146/5288510)
* `BGSA 1.0` global sequence alignment toolkit [paper](https://academic.oup.com/bioinformatics/article/35/13/2306/5184957)
* `virulign 1.0.1` codon-correct alignment and annotation of viral genomes [paper](https://academic.oup.com/bioinformatics/article/35/10/1763/5123354)
* `PopLDdecay 3.40` tool for linkage disequilibrium decay analysis [paper](https://academic.oup.com/bioinformatics/article-abstract/35/10/1786/5132693?redirectedFrom=fulltext)
* `fastspar 0.0.10` rapid and scalable correlation estimation for compositional data [paper](https://academic.oup.com/bioinformatics/article/35/6/1064/5086389)
* `ExpansionHunter 3.1.2` tool to analyze variation in short tandem repeat regions [paper](https://academic.oup.com/bioinformatics/article/35/22/4754/5499079)
* `bindash 1.0` fast genome distance estimation [paper](https://academic.oup.com/bioinformatics/article/35/4/671/5058094)
* `copMEM 0.2` finding maximal exact matches via sampling both genomes [paper](https://academic.oup.com/bioinformatics/article/35/4/677/5061159)
* `cryfa 18.06` secure encryption tool for genomic data [paper](https://academic.oup.com/bioinformatics/article/35/1/146/5055587)
* `emeraLD` rapid linkage disequilibrium estimation with massive datasets [paper](https://academic.oup.com/bioinformatics/article-abstract/35/1/164/5047763?redirectedFrom=fulltext)
* `axe 0.3.3` rapid sequence read demultiplexing [paper](https://academic.oup.com/bioinformatics/article/34/22/3924/5026649)
* `prequal` detecting non-homologous characters in sets of unaligned homologous sequences [paper](https://academic.oup.com/bioinformatics/article/34/22/3929/5026659)
* `SCIPhI-0.1.7` mutation detection in tumor cells [github](https://github.com/cbg-ethz/SCIPhI)

Other tools:
* `KaHyPar` hypergraph partitioning tool [website](http://kahypar.org)
* `Athena++` magnetohydrodynamics [paper](https://ui.adsabs.harvard.edu/abs/2018JCoPh.375.1365F/abstract)
* `Gadget 2` simulations of cosmological structure formations [paper](https://wwwmpa.mpa-garching.mpg.de/gadget/gadget2-paper.pdf)
* `Candy Kingdom` modular collection of SAT solvers and tools for structure analysis in SAT problems [github](https://github.com/Udopia/candy-kingdom)
* `glucose-3-drup` Glucose 3.0 (a SAT solver) with online DRUP proofs and proof traversal [github](https://github.com/agurfinkel/glucose-3-drup)
* `CovidSim 0.13.0` COVID-19 microsimulation model developed by the MRC Centre for Global Infectious Disease Analysis hosted at Imperial College, London. [github](https://github.com/mrc-ide/covid-sim)

## Scoring categories

* **compiler and sanitizer**: Here, we compile each benchmark tool using the clang compiler and count the number of warnings. We activate almost all warnings for this. We have weighted the warnings, such that each warning has a weight of 1, 2, or 3, where 3 is most dangerous (for instance, implicit type conversions that might result in precision loss are level 3 warnings). We calculate a weighted sum of clang warnings, where each warning that occurs in the compilation adds its level (1, 2, or 3) to the weighted sum. Additionally, we execute the tool with clang sanitizers ([ASan](https://clang.llvm.org/docs/AddressSanitizer.html) and [UBSan](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html)) and if the sanitizers find warnings, we add them to the weighted sum. Sanitizer warnings default to level 3. The compiler and sanitizer score is calculated from the weighted sum of warnings per total LOC.
* **assertions**: The count of assertions (C-Style assert(), static_assert(), or custom assert macros, if defined) per total LOC.
* **[cppcheck](http://cppcheck.sourceforge.net)**: The count of warnings found by the static code analyzer cppcheck per total LOC. Cppcheck categorizes its warnings; we have assigned each category a weight, similarly to the compiler warnings.
* **[clang-tidy](http://clang.llvm.org/extra/clang-tidy/)**: The count of warnings found by the static code analyzer clang-tidy per total LOC. Clang-tidy categorizes its warnings; we have assigned each category a weight, similarly to the cppcheck and compiler warnings.
* **cyclomatic complexity**: The cyclomatic complexity is a software metric to quantify the complexity/modularity of a program. See full Wikipedia article [here](https://en.wikipedia.org/wiki/Cyclomatic_complexity). We use the [lizard](https://github.com/terryyin/lizard) tool to assess the cyclomatic complexity of our benchmark tools. Keep in mind that the above table does not contain the real cyclomatic complexity values, but the scores, which rate all tools relative to each other regarding their cyclomatic complexity.
* **[lizard](https://github.com/terryyin/lizard) warnings**: The number of functions that are considered too complex, relative to the total number of functions. Lizard counts a function as "too complex" if its cyclomatic complexity, its length, or its parameter count exceeds a certain treshold value.
* **unique rate**: The amount of unique code; a higher amount of code duplication decreases this value. The unique rate is obtained using [lizard](https://github.com/terryyin/lizard).
* **[kwstyle](https://kitware.github.io/KWStyle/)**: The count of warnings found by the static code style analyzer KWStyle per total LOC. We configure KWStyle using the `KWStyle.xml` file that is delivered with softwipe.
* **[infer](https://github.com/facebook/infer)**: We weight the warnings found by the static analyzer Infer and use the weighted warnings per LOC rate to calculate a score.

## Absolute values

For comparability reasons, we provide the absolute values for all results from which the above table is derived. The following table contains each programs total lines of pure code (by which it is sorted), total number of functions, and the absolute results for each scoring category. Note that these are already weighted results, that is, for example, level 3 compiler warnings are counted as 3 warnings here.

| program         | loc    | functions | compiler | sanitizer | assertions | cppcheck | clang_tidy | cyclomatic_complexity | lizard_warnings | unique             | kwstyle | infer |
|-----------------|--------|-----------|----------|-----------|------------|----------|------------|-----------------------|-----------------|--------------------|---------|-------|
| lemon           | 402886 | 11850     | 42       | 2         | 1627       | 10595    | 19502      | 4.0                   | 431             | 0.6571             | 18028   | 832   |
| IQ-TREE-2.0-rc1 | 184354 | 9741      | 68712    | 3         | 587        | 3786     | 10851      | 3.9                   | 411             | 0.9025             | 5236    | 669   |
| treerecs        | 171049 | 10187     | 24297    | 0         | 483        | 3436     | 21343      | 2.4                   | 210             | 0.845              | 3314    | N/A   |
| iqtree1.6.10    | 151954 | 8481      | 120388   | 0         | 1009       | 5107     | 34298      | 4.1                   | 395             | 0.9233             | 3461    | N/A   |
| dr_sasa_n       | 148367 | 95        | 290617   | 11        | 0          | 142      | 763        | 10.6                  | 15              | 0.9966             | 97      | 156   |
| tcoffee         | 114570 | 2989      | 33449    | 0         | 2          | 2832     | 8620       | 8.9                   | 403             | 0.8918             | 5783    | N/A   |
| ExpansionHunter | 106942 | 9211      | 6211     | 0         | 362        | 353      | 4074       | 1.8                   | 62              | 0.8426             | 431     | N/A   |
| mrbayes         | 91385  | 939       | 3432     | 0         | 214        | 1016     | 9631       | 22.2                  | 278             | 0.8733             | 3867    | N/A   |
| raxml-ng        | 84043  | 2259      | 2334     | 0         | 554        | 1942     | 2769       | 4.9                   | 173             | 0.8898             | 468     | N/A   |
| mafft           | 75281  | 905       | 7647     | 0         | 0          | 1526     | 13806      | 17.7                  | 220             | 0.8147             | 2046    | N/A   |
| phyml           | 68405  | 1549      | 4226     | 0         | 521        | 2080     | 22891      | 8.9                   | 224             | 0.9166             | 3274    | N/A   |
| samtools        | 64243  | 1950      | 0        | 0         | 127        | 1128     | 9175       | 8.9                   | 286             | 0.9648             | 1944    | N/A   |
| genesis         | 50232  | 3241      | 5603     | 1         | 779        | 553      | 1580       | 2.4                   | 43              | 0.9649             | 658     | N/A   |
| athena          | 48217  | 1125      | 16478    | 31        | 3          | 2665     | 10743      | 8.5                   | 173             | 0.8249             | 682     | N/A   |
| clustal         | 34148  | 883       | 8499     | 0         | 162        | 642      | 6897       | 9.4                   | 133             | 0.9106             | 1557    | N/A   |
| kahypar         | 30853  | 1780      | 5684     | 0         | 783        | 285      | 850        | 2.6                   | 31              | 0.91               | 54      | N/A   |
| prank           | 24023  | 756       | 7725     | 5         | 188        | 1606     | 2498       | 6.0                   | 54              | 0.8297             | 773     | N/A   |
| HLA-LA          | 23811  | 462       | 6101     | 0         | 1653       | 694      | 3520       | 8.3                   | 55              | 0.872              | 1217    | 170   |
| vsearch         | 23765  | 486       | 7615     | 0         | 0          | 253      | 8557       | 8.3                   | 60              | 0.9135             | 64      | N/A   |
| bpp             | 19762  | 464       | 1498     | 1         | 0          | 906      | 2005       | 15.1                  | 131             | 0.9527             | 798     | N/A   |
| candy-kingdom   | 15995  | 1496      | 31       | 0         | 134        | 244      | 659        | 1.9                   | 4               | 0.933              | 208     | N/A   |
| covid-sim-0.13.0| 13200  | 124       | 2439     | 0         | 0          | 316      | 10360      | 32.5                  | 42              | 0.9434             | 1255    | N/A   |
| gadget          | 12589  | 148       | 1866     | 0         | 0          | 228      | 2401       | 16.9                  | 47              | 0.9117             | 83      | N/A   |
| fastspar        | 11346  | 90        | 540      | 0         | 35         | 9        | 117        | 3.1                   | 4               | 0.9779             | 310     | 12    |
| cellcoal        | 11000  | 66        | 471      | 0         | 0          | 246      | 6377       | 14.7                  | 21              | 0.9406             | 264     | N/A   |
| indelible       | 9697   | 216       | 5493     | 0         | 0          | 521      | 2583       | 14.9                  | 45              | 0.9406             | 4252    | N/A   |
| minimap         | 8841   | 339       | 3469     | 0         | 35         | 237      | 2520       | 7.1                   | 34              | 0.9569             | 334     | N/A   |
| glucose-3-drup  | 7981   | 868       | 586      | 0         | 197        | 123      | 91         | 2.5                   | 16              | 0.6929             | 495     | 16    |
| swarm           | 7092   | 212       | 0        | 0         | 3          | 25       | 2500       | 4.6                   | 10              | 0.8945             | 0       | N/A   |
| PopLDdecay      | 6557   | 57        | 790      | 0         | 0          | 39       | 3          | 19.5                  | 20              | 0.4369             | 1418    | 12    |
| dawg            | 6106   | 414       | 1170     | 0         | 22         | 89       | 73         | 2.6                   | 12              | 0.8594             | 63      | N/A   |
| SCIPhI-0.1.7    | 5607   | 298       | 1534     | 2         | 4          | 75       | 137        | 3.0                   | 4               | 0.9448             | 256     | N/A   |
| cryfa-18.06     | 4924   | 84        | 564      | 5         | 7          | 175      | 277        | 6.8                   | 7               | 0.8682             | 378     | 0     |
| dna-nn-0.1      | 4768   | 210       | 1307     | 0         | 30         | 65       | 649        | 6.4                   | 22              | 0.923              | 82      | 142   |
| ngsLD           | 4373   | 113       | 434      | 0         | 0          | 58       | 709        | 8.3                   | 14              | 0.9643             | 69      | 57    |
| sf              | 4237   | 99        | 742      | 0         | 7          | 127      | 300        | 9.4                   | 18              | 0.9654             | 75      | N/A   |
| seq-gen         | 3980   | 120       | 528      | 0         | 0          | 73       | 280        | 7.5                   | 12              | 0.9839             | 222     | N/A   |
| axe-0.3.3       | 3283   | 63        | 161      | 0         | 5          | 28       | 79         | 6.8                   | 3               | 0.9676             | 6       | N/A   |
| crisflash       | 3279   | 84        | 1789     | 0         | 0          | 90       | 0          | 7.8                   | 10              | 0.9238             | 128     | 135   |
| copmem-0.2      | 3026   | 133       | 4        | 0         | 1          | 35       | 215        | 3.7                   | 6               | 0.8939             | 125     | 84    |
| bindash-1.0     | 2976   | 93        | 290      | 0         | 23         | 53       | 274        | 3.2                   | 1               | 0.9464             | 22      | 1     |
| prequal         | 2600   | 99        | 2411     | 0         | 23         | 97       | 10         | 7.2                   | 12              | 0.8228             | 139     | 4     |
| virulign-1.0.1  | 2503   | 51        | 137      | 0         | 6          | 9        | 36         | 5.4                   | 4               | 0.9199             | 9       | 3     |
| ntEdit-1.2.3    | 2365   | 87        | 429      | 0         | 0          | 36       | 11         | 4.8                   | 6               | 0.8867             | 42      | 6     |
| ms              | 2156   | 71        | 431      | 0         | 0          | 222      | 390        | 7.0                   | 7               | 0.9597             | 641     | N/A   |
| emeraLD         | 1642   | 51        | 1373     | 0         | 0          | 12       | 144        | 6.8                   | 5               | 0.988              | 18      | 6     |
| repeatscounter  | 1631   | 25        | 76       | 0         | 0          | 2        | 19         | 2.6                   | 0               | 0.887              | 4       | N/A   |
| naf-1.1.0/unnaf | 1620   | 77        | 7        | 1         | 10         | 1        | 0          | 6.1                   | 4               | 0.9415             | 80      | 1     |
| naf-1.1.0/ennaf | 1615   | 73        | 13       | 0         | 78         | 3        | 0          | 5.7                   | 5               | 0.6041             | 60      | 2     |
| hyperphylo      | 1409   | 114       | 121      | 0         | 49         | 11       | 87         | 2.8                   | 2               | 0.9576             | 23      | N/A   |
| BGSA_CPU-1.0    | 1405   | 30        | 380      | 0         | 0          | 60       | 2          | 5.3                   | 2               | 0.9621             | 7       | 9     |
| defor           | 695    | 27        | 1242     | 0         | 0          | 16       | 0          | 6.2                   | 2               | 0.9876             | 3       | 0     |

## How to create the benchmark

To calculate this benchmark, the results of all softwipe runs must be saved into a results directory that has one subdirectory for each tool that should be included in the benchmark. Most importantly, for each tool, the output of softwipe must be saved into a file called "softwipe_output.txt", which has to lie in the according subdirectory for that tool. For example, the directory structure has to look like this:
```
results/
results/tool1/
results/tool1/softwipe_output.txt
results/tool2/
results/tool2/softwipe_output.txt
...
```
Then, the script `calculate_score_table.py` can be used to parse all the softwipe output files and generate a csv that contains all scores. The script requires the path to the results directory (`results/` in our example). The script contains a list called `FOLDERS` that contains the names of all subdirectories that will be included in the benchmark (`tool1`, `tool2`, etc. in out example). To add or remove a tool to/from the benchmark, edit this list.

The script recalculates all scores from the rates, rather than parsing the scores directly. This is done so that softwipe doesn't need to be rerun for all tools if the scoring functions get changed. The script simply uses softwipe's scoring functions from `scoring.py`. These scoring functions use the values calculated by the `compare_results.py` script, which are the best/worst values that are not outliers, as mentioned above.