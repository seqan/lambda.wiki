```diff
- THIS PAGE IS STILL UNDER CONSTRUCTION AS lambda2 IS NOT YET RELEASED
```

This guide covers the most important differences between LAMBDA (all versions `< 1.9.0`) and lambda2 (all versions `>= 1.9.0`).

## Databases and Indexes

  1. Lambda now stores it's index files in a separate folder instead of cluttering the directory where your original `.fasta` file was. These folders have a `.lambda` extensions, but are regular folders that just contain the different data files needed. This means it is also easy to create different index folders from the same original `.fasta` file.

  2. The option has been renamed from `-d` to `-i`! This is because `-d` is still the option for the **input** of the lambda_indexer.

  3. Support for **Masking has been removed**. It didn't improve the results; for BlastN there is variable length seeding to handle repetitive regions.


TODO double indexing

## Taxonomic workflows

Lambda now supports multiple options that assist you when working with (or searching for) taxonomies. Please see the [[extra article|Taxonomic Workflows]].

## Output-Formats

New optional tags where added to SAM/BAM, but also some old tags were renamed, see [[SAMTOOLS Output Formats]].