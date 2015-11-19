## BLAST output formats

Currently three of the native BLAST output formats are supported:

| Description                                  | legacy  BLAST    | BLAST+      | lambda extension |
|----------------------------------------------|:----------------:|:-----------:|:----------------:|
| pairwise                                     | `-m 0`           | `-outfmt 0` | `.m0` |
| tabular                                      | `-m 8`           | `-outfmt 6` | `.m8` |
| tabular with comment lines                   | `-m 9`           | `-outfmt 7` | `.m9` |


TODO add documentation for output columns

## SAM and BAM

Since version 0.9.2 Lambda also supports the SAM and BAM formats (`.sam` and `.bam`). Since SAM and BAM are originally not designed for local alignments, especially of protein sequences, this document describes Lambda's implementation of the standard.

Please see the [official specification](https://samtools.github.io/hts-specs/SAMv1.pdf) if some of the terms used here are not clear to you.

| column  | use in Lambda                                                   |
|---------|-----------------------------------------------------------------|
|**QNAME**| name of the query sequence, truncated at first whitespace       |
|**FLAG** | bit 16 and bit 256 implemented in a standard conform way        |
|**RNAME**| name of the subject sequence, truncated at first whitespace     |
|**POS**  | begin position of alignment on subject sequence; position on original untranslated DNA sequence for TBlastN, TBlastX; position on protein sequence for BlastP, BlastX|
|**MAPQ** | `255`                                                           |
|**CIGAR**| query DNA cigar (untranslated DNA sequence for BlastX, TBlastX); `*` for BlastP, TBlastN; reversed if negative strand/frame |
|**RNEXT**| `*`                                                             |
|**PNEXT**| `0`                                                             |
|**TLEN** | `0`                                                             |
|**SEQ**  | clipped query DNA sequence (untranslated DNA sequence for BlastX, TBlastX); `*` for BlastP, TBlastN; reverse-complemented if negative strand/frame |
|**QUAL** | `*`                                                             |
|**OPT**  | *see below*                                                     |

Following the recommendations of the specification the **SEQ** field is only written, if it is different from the previous line's **SEQ** field. This can be changed via Lambda's command line parameter ``--sam-bam-seq`` which can be set to ``always`` or ``never`` (the latter saves more space). This behaviour also applies to the `ZQ` tag defined below.

### Optional tags

| tag  | description                                   |
|------|-----------------------------------------------|
| `AS` | bit score                                     |
| `OC` | query protein cigar (`*` for BLASTN)          |
| `NM` | edit distance (in protein space unless BLASTN)|
| `IH` | number of matches this query has              |
| `ZS` | query start (in DNA if original was DNA)      |
| `ZE` | expect value                                  |
| `ZR` | raw score                                     |
| `ZI` | % identity (in protein space unless BLASTN)   |
| `ZP` | % positive (in protein space unless BLASTN)   |
| `ZF` | query frame                                   |
| `YF` | subject frame                                 |
| `ZQ` | query protein sequence (`*` for BLASTN)       |

These tags can be specified with the command line argument `--sam-bam-tags`.

### Header

BAM files require all subject names to be written to the header. For SAM this is not required, so Lambda does
not automatically do it to save space (especially for protein database this is a lot!). If you still want
them with SAM, e.g. for better BAM compatibility, use the `--sam-with-refheader` option.


## Compression

Lambda supports on-the-fly transparent compression of of all formats (other than BAM which already is compressed). Just add `.gz` or `.bz2` to the end of the output filename, e.g. `output.m9.gz` or `output.sam.bz2`. Depending on processor speed in relation to disk-speed it might even be faster to add `.gz` than to not using compression.