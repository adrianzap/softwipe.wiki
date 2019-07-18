

To generate a benchmark, we have executed softwipe on a collection of programs, most of which are bioinformatics tools from the area of evolutionary biology. Some of the below tools (genesis, raxml-ng, repeatscounter, hyperphylo) have been developed in our 
[lab](http://www.exelixis-lab.org/). You will find a table containing the code quality scores below. Note that this is subject to change as we are refining our criteria and including more tools. 

Softwipe scores for each category are assigned such that the "best" program in each category obtains a 10 out of 10 score, and the "worst" program in each category is assigned a 0 out of 10 score. All code quality categories use relative scores. For instance, we calculate the number of compiler warnings per total Lines Of Code (LOC). Hence, we can use those relative scores to compare and rank the different programs in our benchmark. The overall score that is used for our ranking is simply the average over all score categories. You can find a detailed description of the scoring categories and the tools included in our benchmark below. 

| program        | overall | compiler_and_sanitizer | assertions | cppcheck | clang_tidy | cyclomatic_complexity | lizard_warnings | unique | kwstyle |
|----------------|---------|------------------------|------------|----------|------------|-----------------------|-----------------|--------|---------|
| genesis        | 9.3     | 8.2                    | 10         | 9        | 8.8        | 10                    | 10              | 9.1    | 9.6     |
| hyperphylo     | 9.2     | 8.8                    | 10         | 9.3      | 7.7        | 9.9                   | 10              | 8.6    | 9.5     |
| raxml-ng       | 8.3     | 10                     | 8.5        | 7.8      | 8.8        | 8.8                   | 7.9             | 4.5    | 9.9     |
| repeatscounter | 7.9     | 9.6                    | 0          | 10       | 9.6        | 10                    | 10              | 4.4    | 10      |
| phyml          | 7.9     | 9.3                    | 9.8        | 7        | 10         | 6.8                   | 5.5             | 6.2    | 8.4     |
| dawg           | 7.7     | 6.5                    | 4.6        | 8.6      | 9.6        | 10                    | 9.6             | 2.7    | 9.7     |
| kahypar        | 7.6     | 6.2                    | 0.3        | 9.2      | 9.2        | 10                    | 10              | 5.8    | 10      |
| minimap        | 7.1     | 2.3                    | 5.1        | 7.4      | 10         | 7.7                   | 7.1             | 8.6    | 8.7     |
| seq-gen        | 7       | 7.8                    | 0          | 8.2      | 7.3        | 7.5                   | 7.1             | 10     | 8.1     |
| clustal        | 7       | 5.3                    | 6.1        | 8.2      | 10         | 6.5                   | 5.3             | 5.8    | 8.5     |
| samtools       | 6.7     | 7.9                    | 2.5        | 8.3      | 4.5        | 6.8                   | 5.4             | 9.1    | 9       |
| sf             | 6.6     | 6.9                    | 2.1        | 7.1      | 7.3        | 6.5                   | 4.2             | 9.1    | 9.4     |
| swarm          | 6.6     | 2.9                    | 0          | 9.4      | 10         | 8.7                   | 8.2             | 3.2    | 10      |
| prank          | 6.2     | 3.8                    | 10         | 3.3      | 6          | 8.3                   | 8.1             | 0.9    | 8.9     |
| tcoffee        | 5.6     | 4.4                    | 0          | 7.6      | 7.1        | 6.8                   | 5.8             | 4.7    | 8.3     |
| iqtree         | 5.5     | 0                      | 5.1        | 7        | 0          | 9.1                   | 8.7             | 5.2    | 9.1     |
| vsearch        | 5.3     | 3.8                    | 0          | 9        | 0          | 7.1                   | 6.2             | 6      | 10      |
| bpp            | 5.2     | 9                      | 0          | 5.5      | 6.1        | 3.6                   | 0.6             | 8.3    | 8.6     |
| mrbayes        | 5       | 9.8                    | 3          | 9        | 6          | 0                     | 0.1             | 3.5    | 8.6     |
| mafft          | 4.6     | 8.4                    | 0          | 8.1      | 6.7        | 2.3                   | 2.1             | 0      | 9.1     |
| gadget         | 4.6     | 7.5                    | 0          | 8.3      | 2.7        | 2.7                   | 0               | 5.9    | 9.8     |
| ms             | 4.1     | 6.4                    | 0          | 0        | 3.1        | 7.8                   | 7.1             | 8.8    | 0       |
| athena         | 3.9     | 3.3                    | 0.1        | 4.5      | 1.4        | 7                     | 5.2             | 0.1    | 9.6     |
| indelible      | 2.4     | 0                      | 0          | 4.7      | 0          | 3.7                   | 3.2             | 7.6    | 0       |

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
* `vsearch 2.13.4` metagenomics functions (paper)[https://www.ncbi.nlm.nih.gov/pubmed/27781170]
* `swarm 2.2.2` amplicon clustering (paper)[https://www.ncbi.nlm.nih.gov/pubmed/26713226]
* `phyml 3.3.20190321` phylogenetic inference (paper)[https://www.ncbi.nlm.nih.gov/pubmed/20525638]
* `IQ-TREE 1.6.10` phylogenetic inference (paper)[https://academic.oup.com/mbe/article/32/1/268/2925592]
* `HyperPhylo` judicious hypergraph partitioning, for creating a data distribution for phylogenetic inference [paper](https://www.biorxiv.org/content/10.1101/579318v1)

Other tools:
* `KaHyPar` hypergraph partitioning tool [website](http://kahypar.org)
* `Athena++` magnetohydrodynamics [paper](https://ui.adsabs.harvard.edu/abs/2018JCoPh.375.1365F/abstract)
* `Gadget 2` simulations of cosmological structure formations [paper](https://wwwmpa.mpa-garching.mpg.de/gadget/gadget2-paper.pdf)

## Scoring categories

* **compiler and sanitizer**: Here, we compile each benchmark tool using the clang compiler and count the number of warnings. We activate almost all warnings for this. We have weighted the warnings, such that each warning has a weight of 1, 2, or 3, where 3 is most dangerous (for instance, implicit type conversions that might result in precision loss are level 3 warnings). We calculate a weighted sum of clang warnings, where each warning that occurs in the compilation adds its level (1, 2, or 3) to the weighted sum. Additionally, we execute the tool with clang sanitizers ([ASan](https://clang.llvm.org/docs/AddressSanitizer.html) and [UBSan](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html)) and if the sanitizers find warnings, we add them to the weighted sum. Sanitizer warnings default to level 3. The compiler and sanitizer score is calculated from the weighted sum of warnings per total LOC.
* **assertions**: The count of assertions (either C-Style assert() or static_assert()) per total LOC.
* **[cppcheck](http://cppcheck.sourceforge.net)**: The count of warnings found by the static code analyzer cppcheck per total LOC. Cppcheck categorizes its warnings; we have assigned each category a weight, similarly to the compiler warnings.
* **[clang-tidy](http://clang.llvm.org/extra/clang-tidy/)**: The count of warnings found by the static code analyzer clang-tidy per total LOC. Clang-tidy categorizes its warnings; we have assigned each category a weight, similarly to the cppcheck and compiler warnings.
* **cyclomatic complexity**: The cyclomatic complexity is a software metric to quantify the complexity/modularity of a program. See full Wikipedia article [here](https://en.wikipedia.org/wiki/Cyclomatic_complexity). We use the [lizard](https://github.com/terryyin/lizard) tool to assess the cyclomatic complexity of our benchmark tools. Keep in mind that the above table does not contain the real cyclomatic complexity values, but the scores, which rate all tools relative to each other regarding their cyclomatic complexity.
* **[lizard](https://github.com/terryyin/lizard) warnings**: The number of functions that are considered too complex, relative to the total number of functions. Lizard counts a function as "too complex" if its cyclomatic complexity, its length, or its parameter count exceeds a certain treshold value.
* **unique rate**: The amount of unique code; a higher amount of code duplication decreases this value. The unique rate is obtained using [lizard](https://github.com/terryyin/lizard).
* **[kwstyle](https://kitware.github.io/KWStyle/)**: The count of warnings found by the static code style analyzer KWStyle per total LOC. We configure KWStyle using the `KWStyle.xml` file that is delivered with softwipe.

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

The script recalculates all scores from the rates, rather than parsing the scores directly. This is done so that softwipe doesn't need to be rerun for all tools if the scoring functions get changed. The script simply uses softwipe's scoring functions from `scoring.py`.