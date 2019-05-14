# Code score comparison

Here, we have run softwipe on a variety of programs, most of which are bioinformatics tools. You will find a table containing some results below.

Scores for each categories are given such that the "best" programs in each category achieve a 10/10 score, and the "worst" programs in each category achieve a 0/10 score. The overall score is the average over all categories.

| program        | compiler_and_sanitizer | assertions | cppcheck | clang_tidy | cyclomatic_complexity | lizard_warnings | unique | kwstyle | overall |
|----------------|------------------------|------------|----------|------------|-----------------------|-----------------|--------|---------|---------|
| genesis        | 7.9                    | 10         | 9        | 8.8        | 10                    | 10              | 9.1    | 9.6     | 9.3     |
| hyperphylo     | 8.8                    | 10         | 9.3      | 7.7        | 9.9                   | 10              | 8.6    | 9.5     | 9.2     |
| raxml-ng       | 10                     | 8.5        | 7.8      | 8.8        | 8.8                   | 7.9             | 4.5    | 9.9     | 8.3     |
| repeatscounter | 9.6                    | 0          | 10       | 9.6        | 10                    | 10              | 4.4    | 10      | 7.9     |
| dawg           | 6.5                    | 4.6        | 8.6      | 9.6        | 10                    | 9.6             | 2.7    | 9.7     | 7.7     |
| kahypar        | 6.2                    | 0.3        | 9.2      | 9.2        | 10                    | 10              | 5.8    | 10      | 7.6     |
| seq-gen        | 7.8                    | 0          | 8.2      | 7.3        | 7.5                   | 7.1             | 10     | 8.1     | 7       |
| sf             | 6.9                    | 2.1        | 7.1      | 7.3        | 6.5                   | 4.2             | 9.1    | 9.4     | 6.6     |
| prank          | 3.8                    | 10         | 3.3      | 6          | 8.3                   | 8.1             | 0.9    | 8.9     | 6.2     |
| tcoffee        | 4.4                    | 0          | 7.6      | 7.1        | 6.8                   | 5.8             | 4.7    | 8.3     | 5.6     |
| bpp            | 9                      | 0          | 5.5      | 6.1        | 3.6                   | 0.6             | 8.3    | 8.6     | 5.2     |
| mrbayes        | 9.8                    | 3          | 9        | 6          | 0                     | 0.1             | 3.5    | 8.6     | 5       |
| mafft          | 8.4                    | 0          | 8.1      | 6.7        | 2.3                   | 2.1             | 0      | 9.1     | 4.6     |
| ms             | 6.4                    | 0          | 0        | 3.1        | 7.8                   | 7.1             | 8.8    | 0       | 4.1     |
| indelible      | 0                      | 0          | 4.7      | 0          | 3.7                   | 3.2             | 7.6    | 0       | 2.4     |