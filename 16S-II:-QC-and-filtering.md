### Course: VT18 Bioinformatics in Genomics (SC00027)
<hr>

Let's check the quality of the sequencing data

## QC (FastQC)

As always, the first step is to look at the quality of all the sequencing data with [FastQC](www.bioinformatics.babraham.ac.uk/projects/fastqc/):

```
fastqc -o . gen-OB-1_R1_001.fastq.gz  
...
multiqc .
```
Open ``multiqc_raw.html`` in your web browser and inspect it.

>Q. What are your conclusions about the quality of the sequencing? 

One important step is to merge your reads, this will give you longer and better quality reads. For this we can use [PEAR](https://sco.h-its.org/exelixis/web/software/pear/), a memory-efficient and highly accurate pair-end read merger. 

```
pear -f gen-OB-1_R1_001.fastq.gz \
   -r gen-OB-1_R2_001.fastq.gz \
   -o gen-OB-1.pear

fastqc -o . *.fastq
multiqc .
```

>Q. How many overlapping nts are necessary to merge the reads? Hint: Look at the Documentation page of PEAR

Have a quick look at ``multiqc_pear.html`` and note the length of the read, does it make sense?

Now, we will filter the data with [PRINSEQ](http://prinseq.sourceforge.net/) to assure our data set is of high quality:

```
prinseq-lite.pl -verbose \
   -fastq gen-OB-1.pear.assembled.fastq  
   -out_bad null \
   -out_good gen-OB-1.filter \
   -ns_max_p 0 \
   -min_qual_score 19 \
   -no_qual_header

multiqc .
```

Have a look at ``multiqc_pear_filter.html``

>Q. What do you think about the filter strategy?


***
### Next: [16S III: Clustering](https://github.com/bcfgothenburg/VT18/wiki/16S-III:-Clustering)
### Previous: [16S I: Introduction](https://github.com/bcfgothenburg/VT18/wiki/16S-I:-Introduction)
***
_Created by Marcela Dávila and Lisa Olsson_



