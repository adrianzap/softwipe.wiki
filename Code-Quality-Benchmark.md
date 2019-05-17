

To generate a benchmark, we have executde softwipe on a collection of programs, most of which are bioinformatics tools from the area of evolutionary biology. Some of the below tools (genesis, raxml-ng, repeatscounter, hyperphylo) have been developed in our 
[lab](http://www.exelixis-lab.org/). You will find a table containing the code quality scores below. Note that this is subject to change as we are refining our criteria and including more tools. 

Softwipe scores for each category are assigned such that the "best" program in each category obtains a 10 out of 10 score, and the "worst" program in each category is assigned a 0 out of 10 score. All code quality categories use relative scores. For instance, we calculate the number of compiler warnings per total Lines Of Code (LOC). Hence, we can use those relative scores to compare and rank the different programs in our benchmark. The overall score that is used for our ranking is simply then average over all score categories. You can find a detailed description of the scoring categories and the tools included in our benchmark below. 

| program        | overall | compiler_and_sanitizer | assertions | cppcheck | clang_tidy | cyclomatic_complexity | lizard_warnings | unique | kwstyle |
|----------------|---------|------------------------|------------|----------|------------|-----------------------|-----------------|--------|---------|
| genesis        | 9.6     | 10                     | 10         | 9        | 8.8        | 10                    | 10              | 9.1    | 9.6     |
| hyperphylo     | 9.2     | 8.8                    | 10         | 9.3      | 7.7        | 9.9                   | 10              | 8.6    | 9.5     |
| raxml-ng       | 8.3     | 10                     | 8.5        | 7.8      | 8.8        | 8.8                   | 7.9             | 4.5    | 9.9     |
| repeatscounter | 7.9     | 9.6                    | 0          | 10       | 9.6        | 10                    | 10              | 4.4    | 10      |
| dawg           | 7.7     | 6.5                    | 4.6        | 8.6      | 9.6        | 10                    | 9.6             | 2.7    | 9.7     |
| kahypar        | 7.6     | 6.2                    | 0.3        | 9.2      | 9.2        | 10                    | 10              | 5.8    | 10      |
| seq-gen        | 7       | 7.8                    | 0          | 8.2      | 7.3        | 7.5                   | 7.1             | 10     | 8.1     |
| sf             | 6.6     | 6.9                    | 2.1        | 7.1      | 7.3        | 6.5                   | 4.2             | 9.1    | 9.4     |
| prank          | 6.2     | 3.8                    | 10         | 3.3      | 6          | 8.3                   | 8.1             | 0.9    | 8.9     |
| tcoffee        | 5.6     | 4.4                    | 0          | 7.6      | 7.1        | 6.8                   | 5.8             | 4.7    | 8.3     |
| bpp            | 5.2     | 9                      | 0          | 5.5      | 6.1        | 3.6                   | 0.6             | 8.3    | 8.6     |
| mrbayes        | 5       | 9.8                    | 3          | 9        | 6          | 0                     | 0.1             | 3.5    | 8.6     |
| mafft          | 4.6     | 8.4                    | 0          | 8.1      | 6.7        | 2.3                   | 2.1             | 0      | 9.1     |
| ms             | 4.1     | 6.4                    | 0          | 0        | 3.1        | 7.8                   | 7.1             | 8.8    | 0       |
| indelible      | 2.4     | 0                      | 0          | 4.7      | 0          | 3.7                   | 3.2             | 7.6    | 0       |

## Tools included 

* `indelible` simulates sequence data on phylogenetic trees [paper](https://academic.oup.com/mbe/article/26/8/1879/980884)
* `ms` population genetics simulations [paper](https://academic.oup.com/bioinformatics/article/18/2/337/225783)
* `mafft` multiple sequence alignment [paper](https://academic.oup.com/mbe/article/30/4/772/1073398)
* `mrbayes` Bayesian phylogenetic inference [paper](https://academic.oup.com/sysbio/article/61/3/539/1674894)
* `bpp` multispecies coalescent analyses [paper](https://academic.oup.com/mbe/article/35/10/2585/5057515) **TODO Adrian: have you used the latest version of bpp, i.e., the one described in the paper I link to?** 
* `tcoffee` multiple sequence alignment [paper](https://www.sciencedirect.com/science/article/pii/S0022283600940427)
* `prank` multiple sequence alignment [paper](https://science.sciencemag.org/content/320/5883/1632)

## Scoring categories  
**TODO Adrian, briefly explain  every scoring category**
* **cyclomatic complexity**: The cyclomatic complexity is a software metric to quantify the complexity/modularity of a program. See full Wikipedia article [here](https://en.wikipedia.org/wiki/Cyclomatic_complexity). We use the **TODO ADRIAN XY** tool to assess the cyclomatic complexity of our benchmark tools. Keep in mind that the tools are rated relative to each other regarding their cyclomatic complexity, that is, we do not use any explicit cyclomatic complexity cutoffs (typically 10 or 15) to determine if a program is badly or well structured. 
