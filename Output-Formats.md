## BLAST output formats

Currently three of the native BLAST output formats are supported:

| Description                                  | legacy  BLAST    | BLAST+      | lambda extension |
|----------------------------------------------|:----------------:|:-----------:|:----------------:|
| pairwise                                     | `-m 0`           | `-outfmt 0` | `.m0` |
| tabular                                      | `-m 8`           | `-outfmt 6` | `.m8` |
| tabular with comment lines                   | `-m 9`           | `-outfmt 7` | `.m9` |

As you can see, Lambda also supports on-the-fly encryption for all formats

TODO add documentation for output columns

## SAM and BAM

Since version 0.9.2 Lambda also supports SAM and BAM. Since SAM and BAM are originally not designed for local alignments, especially of protein sequences, this document describes Lambda's implementation of the standard.

| Column  | Use in Lambda                                                   |
|---------|-----------------------------------------------------------------|
|**QNAME**| name of the query sequence, truncated at first whitespace       |
|**FLAG** | bit 16 and bit 256 implemented in a standard conform way        |
|**RNAME**| name of the reference sequence, truncated at first whitespace   |
|**POS**  |                                                                 |
|**MAPQ** |                                                                 |
|**CIGAR**|                                                                 |
|**MRNM** |                                                                 |
|**MPOS** |                                                                 |
|**LEN**  |                                                                 |
|**SEQ**  |                                                                 |
|**QUAL** |                                                                 |
|**OPT**  |                                                                 |

## Compression

Lambda supports on-the-fly transparent compression of of all formats (other than BAM which already is compressed). Just add `.gz` or `.bz2` to the end of the output filename, e.g. `output.m9.gz` or `output.sam.bz2`. Depending on processor speed in relation to disk-speed it might even be faster to add `.gz` than to not using compression.