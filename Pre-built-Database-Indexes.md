This page contains links to databases that are pre-formatted for use with Lambda (so that you don't have to index them yourself). If you have created indexes yourself and would like to share them, just send me a link. If you cannot index a database for RAM reasons, I can also index it for you and reference it here.

## lambda3 branch

### Protein databases with taxonomy

Database       |    Date    | Tax | Download Size |
---------------|------------|:---:|--------------:|
[⇩ Uniref90](      http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda3/gen_0/uniref90_20230713.lba.gz)       | 20230713   | ☑ | 145GB |
[⇩ Uniref50](      http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda3/gen_0/uniref50_20230713.lba.gz)       | 20230713   | ☑ |  44GB |
[⇩ Uniprot Sprot]( http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda3/gen_0/uniprot_sprot_20230713.lba.gz)  | 20230713   | ☑ | 0.4GB |

### Databases used to test lambda3

Database       |    Date    | Tax | Download Size | Domain |
---------------|------------|:---:|--------------:|--------|
[⇩ Uniref50](      http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda3/gen_0/publication/uniref50_20220525.lba.gz)       | 20220525   | ☐ |  38GB | Protein |
[⇩ Human microbiome project]( http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda3/gen_0/publication/human_microbiome_project_20220607_nucl.lba.gz)  | 20220607   | ☐ | 12GB | Nucleotide |
[⇩ Human microbiome project]( http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda3/gen_0/publication/human_microbiome_project_20220607_bisulfite.lba.gz)  | 20220607   | ☐ | 20GB | Bisulfite |
[⇩ Human microbiome project (+ mm10 + hg19)]( http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda3/gen_0/publication/hg19_mm10_human_microbiome_project_20220607_bisulfite.lba.gz)  | 20220607   | ☐ | 39GB | Bisulfite |
[⇩ Fungi genomes]( http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda3/gen_0/publication/genbank_complete_fungi_genomes_20220607_bisulfite.lba.gz)  | 20220607   | ☐ | 15GB | Bisulfite |

* **Unpacking** the file after download is **not required**; you can use it as-is. However, unzipped files load slightly faster during search.
* **Tax**onomy information is included in some of the indexes, see [[Taxonomic Workflows]] for more information.
* **Memory usage** during search is usually `Unpacked Size + size-of-query-file ± 10%`. The memory usage during the creation of the indexes was higher, around `2.5 * Unpacked Size`.

## lambda2 branch (1.9.3 - 2.0.1)

Database       |    Date    | Tax | Download Size | Unpacked Size  |
---------------|------------|:---:|--------------:|---------------:|
[⇩ NR](            http://ftp.imp.fu-berlin.de/pub/lambda/index/generation/1/20171205/nr.lambda.tar.gz)             | 20171205   | ☑ |  79GB |  151GB |
[⇩ Uniref100](     http://ftp.imp.fu-berlin.de/pub/lambda/index/generation/1/20171205/uniref100.lambda.tar.gz)      | 20171205   | ☐ |  75GB |  137GB |
[⇩ Uniref90](      http://ftp.imp.fu-berlin.de/pub/lambda/index/generation/1/20171205/uniref90.lambda.tar.gz)       | 20171205   | ☐ |  40GB |   64GB |
[⇩ Uniref50](      http://ftp.imp.fu-berlin.de/pub/lambda/index/generation/1/20171205/uniref50.lambda.tar.gz)       | 20171205   | ☐ |  16GB |   25GB |
[⇩ Uniprot Trembl](http://ftp.imp.fu-berlin.de/pub/lambda/index/generation/1/20171205/uniprot_trembl.lambda.tar.gz) | 20171205   | ☐ |  54GB |   98GB |
[⇩ Uniprot Sprot]( http://ftp.imp.fu-berlin.de/pub/lambda/index/generation/1/20171205/uniprot_sprot.lambda.tar.gz)  | 20171205   | ☑ | 0.3GB |  0.7GB |

* **Unpack** the file after download with `tar xf FILE.lambda.tar.gz`. The resulting `.lambda` directory is the index.
* **Tax**onomy information is included in some of the indexes, see [[Taxonomic Workflows]] for more information.
* **Memory usage** during search is usually `Unpacked Size + size-of-query-file ± 10%`. The memory usage during the creation of the indexes was higher, around `2.5 * Unpacked Size`.

## lambda1 branch (lambda-0.9.* and lambda-1.0.*)

Database |    Date    | Link | Download size | RAM required for search
---------|------------|:-----|----------:|------------------------:
NR       | 20150914 |[http](http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda090/20150914/nr.tar.gz) [ftp](ftp://ftp.imp.fu-berlin.de/pub/lambda/index/lambda090/20150914/nr.tar.gz) |38.4 GiB |~92 GiB
Uniref100| 20151211 |[http](http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda090/20151211/uniref100.tar.gz) [ftp](ftp://ftp.imp.fu-berlin.de/pub/lambda/index/lambda090/20151211/uniref100.tar.gz) | 37 GiB | ~75 GiB
Uniref90 | 20151211 |[http](http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda090/20151211/uniref90.tar.gz) [ftp](ftp://ftp.imp.fu-berlin.de/pub/lambda/index/lambda090/20151211/uniref90.tar.gz) | 20 GiB | ~39 GiB
Uniref50 | 20151211 |[http](http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda090/20151211/uniref50.tar.gz) [ftp](ftp://ftp.imp.fu-berlin.de/pub/lambda/index/lambda090/20151211/uniref50.tar.gz) | 7.8 GiB | ~16 GiB
Uniprot Trembl | 20151211 |[http](http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda090/20151211/uniprot_trembl.tar.gz) [ftp](ftp://ftp.imp.fu-berlin.de/pub/lambda/index/lambda090/20151211/uniprot_trembl.tar.gz) | 26 GiB| ~55 GiB
Uniprot Sprot | 20151211 |[http](http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda090/20151211/uniprot_sprot.tar.gz) [ftp](ftp://ftp.imp.fu-berlin.de/pub/lambda/index/lambda090/20151211/uniprot_sprot.tar.gz) | 0.3 GiB | <1 GiB

_You need to unpack the downloaded files with `tar xzf FILENAME` and can then give the `.fasta` or `.fasta.gz` file as database argument to LAMBDA. Should unpacking fail, please ensure that the files' checksum are correct with the `md5sum` (Linux) or `md5` (BSD, OS X) tools; the true values for comparison are [here](http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda090/20151211/md5sums)._

_Note that the RAM required was measured with a query file of 300MiB. If your query file is bigger you need to add its size to the required amount of RAM._
