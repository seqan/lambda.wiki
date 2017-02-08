This page contains links to databases that are pre-formatted for use with Lambda (so that you don't have to index them yourself). If you have created indexes yourself and would like to share them, just send me a link. If you cannot index a database for RAM reasons, I can also index it for you and reference it here.

## for lambda-1.9.2
Database       |    Date    | Tax | Download Size | Unpacked Size  | RAM during build |
---------------|------------|:---:|--------------:|---------------:|-----------------:|
[⇩ NR](http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda192/20170126/nr.lambda.tar.gz) | 20170126   | 72% |            70GB | 164GB          |  400GB           |
Uniref100      | 20170208   |      |               |                |                  |
Uniref90       | 20170208   |      |               |                |                  |
Uniref50       | 20170208   |      |               |                |                  |
Uniprot Trembl | 20170208   |      |               |                |                  |
Uniprot Sprot  | 20170208   |      |               |                |                  |

* **Unpack** the file after download with `tar xf FILE.lambda.tar.gz`. The resulting `.lambda` directory is the index.

* **Tax**onomy information is included in some of the indexes (% of identified sequences given], see [[Taxonomic Workflows]] for more information.

* **Memory usage** during search is usually `Unpacked Size + size of your query file + 10%`. The "RAM during build" information is just for comparison with other indexes and not relevant to you if you don't index yourself.

## for lambda-0.9.* and lambda-1.0.*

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



## for lambda-0.4.*

[NR Database (v2014-10)](ftp://ftp.imp.fu-berlin.de/pub/lambda/nr_fmindex.tar.gz) [26GiB]
