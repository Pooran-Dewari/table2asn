### Generate .sqn file for GenBank submission using table2asn


 1. Install table2asn using [bioconda](https://anaconda.org/bioconda/table2asn) on local machine, doesn't need too many threads
 2. Prepare input files; needs fasta, gff3, and a template file. More info [here](https://www.ncbi.nlm.nih.gov/genbank/table2asn/)

```
/home/pdewari/miniconda3/bin/table2asn -M n -J -c w -euk -t template.sbt -locus-tag-prefix V6R79 -gaps-min 10 -l paired-ends -j "[organism=Siganus canaliculatus] [isolate=DA-2024a]" -i fSigCan1_1.ref.fa -f SIGCAN1A.fixed.gff3 -o fSigCan1.sqn -Z -V b
```

Outputs: 
Will be using one threads  
Recognized annotation format: GFF3  
Falling back on built-in data for popular organisms.  
