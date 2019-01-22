### Course: VT18 Bioinformatics in Genomics (SC00027)
<hr>

The workflow as with other NGS applications starts with quality check and quality filter. 

## QC (FastQC, TrimGalore!)

Check the quality of all the samples with [FastQC](www.bioinformatics.babraham.ac.uk/projects/fastqc/):

```
fastqc -o .B03_R1.fastq.gz
multiqc .
```
Open ``multiqc_report_raw.html`` in your web browser and inspect it.

>Q. What are your conclusions about the quality of the sequencing? What would be your strategy to filter your samples?

Although this dataset looks ok, let's filter the reads based on quality and 
remove any adapter contamination, just to improve the mapping efficiency and improve the methylation call. 
A common software to do this is [TrimGalore!](http://www.bioinformatics.babraham.ac.uk/projects/trim_galore/), which uses ``cutadapt`` and ``FastQC`` on the fly:

```
trim_galore -o . --fastqc B03_R1.fastq.gz 
multiqc .
```

Open ``multiqc_report_trim.html``.

>Q. Did the quality of the samples improve? How many reads where trimmed? You may want to open the ``XXX_trimming_report.txt`` files to accurately answer this.

## Genome preparation (Bismark)

[Bismark](http://www.bioinformatics.babraham.ac.uk/projects/bismark/) is a tool to map bisulfite converted sequence reads and determine cytosine methylation states. It uses ``bowtie`` for the mapping.

One of the first steps is to prepare our genome. Here two individual genomes will be created, one for a C -> T converted genome and a second one for the G -> A converted genome:

```
bismark_genome_preparation --bowtie2 Genome/
```

>Q. If this is your reference genome<br> ``aaccctaaccctaaccctcgcggtaccctcagccggcccgcccgcccggg`` <br> What would be the 2 converted genomes after using ``bismark_genome_preparation``?

## Mapping and calling (Bismark)

For our samples, the library constructed for sequencing was directional, and the original bottom (OB) was the one sequenced. So the alignment is only done to the original top and original bottom, ignoring alignments from the complementary strands, since they should not be present:

```
bismark --bowtie2 --bam Genome/ B03_R1_trimmed.fq.gz 
```
Open the ``XXX_trimmed.fq.gz_bismark_SE.alignment_overview.png`` files that are created by ``Bismark``.

>Q. How many sequences were mapped in the different samples?

An important step is the removal of PCR artifacts to avoid any biases. You could've used the ``picard`` tools for this step, but let's use the 
deduplication tool from ``Bismark``:

```
deduplicate_bismark -s --bam B03_R1_trimmed.fq.gz_bismark_bt2.bam
samtools sort -o B03_R1_trimmed.fq.gz_bismark_bt2.sort.bam B03_R1_trimmed.fq.gz_bismark_bt2.bam
samtools index B03_R1_trimmed.fq.gz_bismark_bt2.sort.bam
samtools flagstat B03_R1_trimmed.fq.gz_bismark_bt2.sort.bam > B03_R1_trimmed.fq.gz_bismark_bt2.sort.bam.flagstat
samtools idxstats B03_R1_trimmed.fq.gz_bismark_bt2.sort.bam > B03_R1_trimmed.fq.gz_bismark_bt2.sort.bam.idxstats
multiqc .
```

Open ``multiqc_report_alignment.html``.

>Q. Are there any duplicates? What does it mean that the alignment is stranded?

Open ``IGV`` and load one of the ``deduplicated bam`` files. Inspect the alignment. 

>Q. What are the differences with respect to alignments to exome or RNAseq? 

Now try coloring the alignment with the bisulfite mode. [Here](https://software.broadinstitute.org/software/igv/interpreting_bisulfite_mode) you can find some information on how to interpret the coloring.

Look for regions with coverage and make a note since this could be probable methylated sites.

***
### Next: [BSseq III: Extraction and filtering](https://github.com/bcfgothenburg/VT18/wiki/BSseq-III:-Extraction-and-filtering)
### Previous: [BSseq I: Introduction](https://github.com/bcfgothenburg/VT18/wiki/BSseq-I:-Introduction)
***
_Created by Marcela Dávila and Martina Olsson_

