### Course: VT18 Bioinformatics in Genomics (SC00027)
<hr>

In this section, you will evaluate the quality of the raw sequencing data in comparison
to the trimmed data.


## Data quality check (FastQC) 


The first thing to do when you receive data is to check its quality. ``FastQC`` is a program
that generates general statistics from high throughput data (and pipelines). It creates an HTML 
report. Since we have a lot of samples, it is convenient to 
merge all the reports and stats files. We can achieve this by using [``MultiQC``](http://multiqc.info/):

    fastqc -o . AS_1_R1_001.fastq.gz
    fastqc -o . AS_2_R1_001.fastq.gz
    multiqc .
	
Open ``multiqc_report_raw.html`` in your web browser.

>Q. How does the sequencing quality looks like? Inspect the different statistics. Is the data worth
working with? Would you do any trimming on this data?

## QC trimming (FastX) 


There are several protocols to follow in order to leave only good quality reads. And it is recommended
to perform this step even when the data looks fine. [``FastX``](http://hannonlab.cshl.edu/fastx_toolkit/) 
is a collection of command line tools that pre-process FASTA/FASTQ files. We can generate graphs, remove adapters,
trim based on quality, etc. In the following command, we will first 
filter the reads based on quality scores and then we will trim bad 
quality nucleotides from the end of the read. After this trimming, sequences 
that are shorter than the minimum length will be discarded:

    gunzip -c AS_1_R1_001.fastq.gz |                              \
    fastq_quality_filter -q20 -p80 -Q33 -v |                      \
    fastq_quality_trimmer -t3 -l40 -Q33 -v                        \
    -o AS_1_R1_001.fastq.trim 

    gunzip -c AS_1_R2_001.fastq.gz |                              \
    fastq_quality_filter -q20 -p80 -Q33 -v |                      \
    fastq_quality_trimmer -t3 -l40 -Q33 -v                        \
    -o AS_1_R2_001.fastq.trim 

Try to understand the command line, the following information can help you:

```	
     -Q 33 indicates that the quality is as in the Sanger FASTQ format
     -q is the minimum quality score to keep
     -p is the minimum percent of bases that must have -q
     -t quality threshold, nts with lower quality will be trimmed from the end of the seq
     -l minimum length of the read
```
After any kind of trimming it is important to generate QC plots for comparison 
purposes:

    fastqc -o . AS_1_R1_001.fastq.trim
    fastqc -o . AS_2_R1_001.fastq.trim
    multiqc .

Open the report file from the trimmed data ``multiqc_report_trim.html``.


>Q. Is there any improvement on the data quality after filtering?. How many sequences were removed?
What other trimming strategies would be suitable for any sequencing data? 

***
### Next: [Exome III: Mapping to a reference genome](https://github.com/bcfgothenburg/VT18/wiki/Exome-III:-Mapping-to-a-reference-genome)
### Previous: [Exome I: Introduction](https://github.com/bcfgothenburg/VT18/wiki/Exome-I:-Introduction)
***
_Created by Marcela Dávila_