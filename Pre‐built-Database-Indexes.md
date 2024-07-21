This page contains links to databases that are pre-formatted for use with Lambda (so that you don't have to index them yourself). If you have created indexes yourself and would like to share them, you can send us a link.

# lambda3 branch

* **Unpacking** the file after download is **not required**; you can use it as-is. However, unzipped files may load slightly faster during search (this depends on disk vs CPU speed).
* **Tax**onomy information is included in some indexes, see [[Taxonomic Workflows]] for more information.
* **Memory usage** during search is usually `Unpacked Size + size-of-query-file ± 10%`. The memory usage during the creation of the indexes was higher, around `10x input size`.

## Protein databases

Database       | Log |    Date    | Tax | Download Size |
---------------|-----|------------|:---:|--------------:|
[⇩ Uniref90](      http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda3/gen_0/uniref90_20230713.lba.gz)       | [📄 Log](http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda3/gen_0/uniref90_20230713.log)       | 20230713   | ☑ | 145GB |
[⇩ Uniref50](      http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda3/gen_0/uniref50_20230713.lba.gz)       | [📄 Log](http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda3/gen_0/uniref50_20230713.log)       | 20230713   | ☑ |  44GB |
[⇩ Uniprot Sprot]( http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda3/gen_0/uniprot_sprot_20230713.lba.gz)  | [📄 Log](http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda3/gen_0/uniprot_sprot_20230713.log)  | 20230713   | ☑ | 0.4GB |


## Databases used in the paper

Database       |    Date    | Tax | Download Size | Domain |
---------------|------------|:---:|--------------:|--------|
[⇩ Uniref50](      http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda3/gen_0/publication/uniref50_20220525.lba.gz)       | 20220525   | ☐ |  38GB | Protein |
[⇩ Human microbiome project]( http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda3/gen_0/publication/human_microbiome_project_20220607_nucl.lba.gz)  | 20220607   | ☐ | 12GB | Nucleotide |
[⇩ Human microbiome project]( http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda3/gen_0/publication/human_microbiome_project_20220607_bisulfite.lba.gz)  | 20220607   | ☐ | 20GB | Bisulfite |
[⇩ Human microbiome project (+ mm10 + hg19)]( http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda3/gen_0/publication/hg19_mm10_human_microbiome_project_20220607_bisulfite.lba.gz)  | 20220607   | ☐ | 39GB | Bisulfite |
[⇩ Fungi genomes]( http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda3/gen_0/publication/genbank_complete_fungi_genomes_20220607_bisulfite.lba.gz)  | 20220607   | ☐ | 15GB | Bisulfite |



# lambda2 branch (1.9.3 - 2.0.1)

* **Unpack** the file after download with `tar xf FILE.lambda.tar.gz`. The resulting `.lambda` directory is the index.
* **Tax**onomy information is included in some of the indexes, see [[Taxonomic Workflows]] for more information.
* **Memory usage** during search is usually `Unpacked Size + size-of-query-file ± 10%`. The memory usage during the creation of the indexes was higher, around `2.5 * Unpacked Size`.

Database       |    Date    | Tax | Download Size | Unpacked Size  |
---------------|------------|:---:|--------------:|---------------:|
[⇩ NR](            http://ftp.imp.fu-berlin.de/pub/lambda/index/generation/1/20171205/nr.lambda.tar.gz)             | 20171205   | ☑ |  79GB |  151GB |
[⇩ Uniref100](     http://ftp.imp.fu-berlin.de/pub/lambda/index/generation/1/20171205/uniref100.lambda.tar.gz)      | 20171205   | ☐ |  75GB |  137GB |
[⇩ Uniref90](      http://ftp.imp.fu-berlin.de/pub/lambda/index/generation/1/20171205/uniref90.lambda.tar.gz)       | 20171205   | ☐ |  40GB |   64GB |
[⇩ Uniref50](      http://ftp.imp.fu-berlin.de/pub/lambda/index/generation/1/20171205/uniref50.lambda.tar.gz)       | 20171205   | ☐ |  16GB |   25GB |
[⇩ Uniprot Trembl](http://ftp.imp.fu-berlin.de/pub/lambda/index/generation/1/20171205/uniprot_trembl.lambda.tar.gz) | 20171205   | ☐ |  54GB |   98GB |
[⇩ Uniprot Sprot]( http://ftp.imp.fu-berlin.de/pub/lambda/index/generation/1/20171205/uniprot_sprot.lambda.tar.gz)  | 20171205   | ☑ | 0.3GB |  0.7GB |

