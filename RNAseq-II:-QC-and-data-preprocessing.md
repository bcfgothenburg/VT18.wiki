### Course: VT18 Bioinformatics in Genomics (SC00027)
<hr>

In this section, you will follow the typical steps in the preprocessing of RNAseq data and interpret the resulting files.
 
## Sequencing QC (FastQC, samtools, MultiQC)

We will start by looking at the quality of the sequencing data. [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) is a program that generates general statistics of sequencing data. Since we have a lot of samples, it is convenient to merge all the reports and stats files. We can achieve this by using [MultiQC](http://multiqc.info/):

```
fastqc -o . Ctrl1.fastq 
fastqc -o . Ctrl2.fastq
...
multiqc .
```

Open ``multiqc_report_rawFastq.html`` in your web browser and inspect it.

>Q. What are your conclusions about the quality of the sequencing?

## QC Filtering (TrimGalore)

There are a lot of tools that can help us to trim our data based on quality, either by removing the low quality ends,
possible adapters left, etc. [Trim Galore!](http://www.bioinformatics.babraham.ac.uk/projects/trim_galore/)
offers both quality and adapter trimming as well as quality control:

```
trim_galore --paired Ctrl1_1.fastq Ctrl1_2.fastq
```

Unfortunately there is still no module in ``MultiQC`` that could help us to gather all the files from ``Trim Galore!``, so let's have a look a the original output file. Open ``Ctrl1_1.fastq_trimming_report.txt`` and ``Ctrl1_2.fastq_trimming_report.txt``

>Q. How many reads were filtered?  What would happen if after trimming the length of the read is 19 nts? If Read1 is below the quality threshold and Read2 is ok, what happens with Read2?

## Mapping (STAR, samtools, MultiQC)
	
Now that we have a good quality dataset, we need to align the reads to the reference genome. There are several short
read aligners that can handle the non-contiguous transcript structure of RNAseq experiments. Here we will be 
using [STAR](https://github.com/alexdobin/STAR):

```
STAR --genomeDir Genome_StarIndex_2.4.0f \
   --readFilesIn Ctrl1_1_val_1.fq Ctrl1_2_val_2.fq \
   --outFileNamePrefix Ctrl1 \
   --sjdbGTFfile Homo_sapiens.GRCh37.75.gtf
```

Creating statistics of the alignments will help us to assess the data. ``samtools`` is a suite of programs 
for interacting with high-throughput sequencing data, and can help us with this. First we sort the files, then
we index them and then we create the statistic files. We can then gather the info with ``MultiQC``:

```
samtools sort -T Ctrl1 -o Ctrl1.sort.bam Ctrl1Aligned.out.sam
samtools index Ctrl1.sort.bam
samtools flagstat Ctrl1.sort.bam > Ctrl1.sort.flagstat
samtools idxstats Ctrl1.sort.bam > Ctrl1.sort.idxstats
multiqc .
```

Open ``multiqc_report_alignment.html`` in your web browser.

>Q. Have all the reads been mapped to the reference genome?
	
## Alignment visualization (IGV)

Open ``IGV`` and load the following files, select a sample and a control:

| Type of file     | File name          |
|------------------|--------------------|
|Sample alignment  | VLX.sort.bam       |
|Control alignment | CtrlX.sort.bam     |
|Sample tdf        | VLX.sort.bam.tdf   |
|Control tdf       | CtrlX.sort.bam.tdf |
	
Right-click in the ``Anotation track`` to see all known/annotated splice forms.
Try the ``view-as-pairs`` option.

>Q. Are the benefits using a “splice-junction-aware” aligner such as STAR visible? How many transcript isoforms are known (in RefSeq) for the BRCA1 gene? Do all of them appear to be expressed in this sample? 

Color the alignment by ``First of pair strand``

>Q. Is this dataset “stranded” or “unstranded”? 

Right-click in the ``tdf track``. Select ``Set Data Range`` and set ``Max`` to 10000.

>Q. Are there any genes with exceptional expression level? Which ones? Are they annotated? What kind of genes are they?

Zoom in one of these genes. <br>On the tool bar, find and click the ``Define a Region of Interest`` icon. 
<br>In the data panel, click at the start of the gene and then at the end of the gene. You will see a red line. <br>``Right-click`` on the red line and select ``Copy sequence`` (now you have the sequence in the clipboard). 
<br>Try to annotate the sequence by using for instance [BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PAGE_TYPE=BlastSearch).

>Q. Could you annotate the sequence?

## Gene quantification (HTSeq)

Counting reads that map to a gene may sound trivial. [HTseq](www-huber.embl.de/users/anders/HTSeq/doc/overview.html), a python package that help us to process data from high-throughput sequencing assays, has a nice [figure](http://www-huber.embl.de/HTSeq/doc/count.html) illustrating different cases. 

>Q. Would you prefer any of the 3 modes (union, intersection_strict, intersection_nonempty) as counting strategy? Why?

This command line summarizes the data at the gene level by simply 
counting the number of reads (or read pairs) mapped to the exons of each gene:

```
htseq-count \
   -f bam \
   -r pos \
   -q \
   -s reverse \
   Ctrl1.sort.bam Homo_sapiens.GRCh37.75.gtf > Ctrl1.counts
```
>Q. Why are using ``reverse`` as strand-specific assay?

Now, we gather all the counts in a single file, ``geneCounts.txt``, where non-expressed genes (genes where all samples have 1 or less counts) were taken out. This is the 
input we will need for the DE analysis.

Have a look at the file.

>Q. Can you identify any DE gene? Is it possible to make any comparison among samples with count data?

## A note on normalization

 There are different methods to quantify genes, and there has been a lot of debate as to which is the best one.
[Here](http://www.rna-seqblog.com/rpkm-fpkm-and-tpm-clearly-explained/) you can find an attempt to clarify some terms.

>Q. What would you say is the best counting method? RPKM, FKPM, TPM? Why?


***
### Next: [RNAseq III: Differential expression analysis](https://github.com/bcfgothenburg/VT18/wiki/RNAseq-III:-Differential-expression-analysis)
### Previous: [RNAseq I: Introduction](https://github.com/bcfgothenburg/VT18/wiki/RNAseq-I:-Introduction)

