### Usage

**Decona works on all fastq files in your working directory.** It is a good idea to have an empty directory with just the files you want to run. A results folder will appear in your working directory after a successful run.
Example 
```sh 
$ decona -d -l 800 -m 1200 -q 10 -c 0.80 -n 100 -M 
```
Will: Demultiplex, filter for read length 800-1200 bp and quality score 10, cluster reads at 80% ID, make consensuses of clusters larger than 100 sequences, polish with Medaka.
| Command | Function | 
| ------ | ------ |
| -h | help | 
| -v | version | 
| -p | plot read length distribution histogram. Not sure what your average read length is? Try this: $ decona -p |
| -d | demultiplex samples |
| -q | quality score (default 10) |
| -l | minimum length (default 300) |
| -m | maximum length |
| -c | clustering percentage, 0.8 = 80% identity (default 0.8) |
| -w | clustering word length (default 5 )   [ -n 7 for thresholds 0.88 ~ 0.9 / -n 6 for thresholds 0.85 ~ 0.88 / -n 5 for thresholds 0.80 ~ 0.85 ] |
| -n | cluster size: minimum amount of reads in a cluster to continue to consensus step (default 100) |
| -M | polish consensus with Medaka |
| -v | variant calling with Medaka |
| -B | yourblastdatabase.fasta, fasta file can be used as blast database. ([NCBI BLAST+](https://www.ncbi.nlm.nih.gov/books/NBK52640/) tool needs to be installed! |
| -b | /path/to/existing/blast/database Use this option if you already have a BLAST+ database on your system | 
| -i | gives an overview of the percentage of sequences assigned to the clusters |
| -r | re-cluster consensus sequences. It may happen that multiple clusters will arise containing one species. Reclustering will cluster the original fasta's based on the polished result at 99%. This may be especially important if you would like to do variant calling. |
| -f | folder structure: your fastq files are already demultiplexed and stored in barcode folders such as data already demultiplexed by MinION Mk1C. |