

To generate a benchmark, we have executde softwipe on a collection of programs, most of which are bioinformatics tools. Some of the below tools (genesis, raxml-ng, repeatscounter) have been developed in our [lab] (http://www.exelixis-lab.org/). You will find a table containing their scores below. Note that this is still subject to change.

Softwipes scores for each category are given such that the "best" programs in each category achieve a 10/10 score, and the "worst" programs in each category achieve a 0/10 score. All categories use relative rates, e.g. number of compiler warnings / total LOC. Hence, it is possible to convert them to such scores, and compare the results of different programs. The overall score is the average over all categories.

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