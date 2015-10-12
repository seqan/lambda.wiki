This page contains links to databases that are pre-formatted for use with Lambda (so that you don't have to index them yourself). If you have created indexes yourself and would like to share them, just send me a link. If you cannot index a database for RAM reasons, I can also index it for you and reference it here.


### for lambda-0.9.*

Database |    Date    | Link | Download size | RAM required for search
---------|------------|:-----|----------:|------------------------:
NR       | 20150914 |[ftp](http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda090/20150914/nr.tar.gz) |38.4 GiB |~92 GiB
Uniref100| 20150914 |[ftp](http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda090/20150914/uniref100.tar.gz) | 34.1 GiB | ~72 GiB
Uniref90 | 20150914 |[ftp](http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda090/20150914/uniref90.tar.gz) | 18.7 GiB | ~37 GiB
Uniref50 | 20150914 |[ftp](http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda090/20150914/uniref50.tar.gz) | 7.2 GiB | ~15 GiB
Uniprot Trembl | 20150914 |[ftp](http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda090/20150914/uniprot_trembl.tar.gz) | 24.2 GiB| ~53 GiB
Uniprot Sprot | 20150914 |[ftp](http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda090/20150914/uniprot_sprot.tar.gz) | 0.3 GiB | <1 GiB

_You need to unpack the downloaded files with `tar xzf FILENAME` and can then give the `.fasta` file as database argument to LAMBDA. Should unpacking fail, please ensure that the files' checksum are correct with the `md5sum` (Linux) or `md5` (BSD, OS X) tools; the true values for comparison are [here](http://ftp.imp.fu-berlin.de/pub/lambda/index/lambda090/20150914/md5sums)._

_Note that the RAM required was measured with a query file of 300MiB. If your query file is bigger you need to add its size to the required amount of RAM._



### for lambda-0.4.*

[NR Database (v2014-10)](ftp://ftp.imp.fu-berlin.de/pub/lambda/nr_fmindex.tar.gz) [26GiB]
