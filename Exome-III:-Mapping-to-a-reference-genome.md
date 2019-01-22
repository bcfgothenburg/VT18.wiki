### Course: VT18 Bioinformatics in Genomics (SC00027)
<hr>

Now that we have a good dataset, we will map the reads to our reference genome.
Remember that there are several aligners and depending on which one you use
you may have slightly different results.

## Mapping to a reference genome (BWA,Picard) 

Here we will use [BWA](http://bio-bwa.sourceforge.net/), an aligner based on the Burrows-Wheeler transform that has been optimized for 
aligning short reads. ``BWA mem`` is one of the algorithms that can be used:

```
bwa mem genome_Hg19_mtrCRS.fa AS_1_R1_001.fastq.trim AS_1_R2_001.fastq.trim \
   > AS_1.sam
```

The alignment we get is in [SAM](https://samtools.github.io/hts-specs/SAMv1.pdf) format. For further handling we need to compress it, so we need to generate an alignment in ``BAM`` format 
(the binary format of ``SAM``). For this, we can use tools like [samtools](http://samtools.sourceforge.net/)
and [Picard](https://broadinstitute.github.io/picard/). Both are a set of command line tools for manipulating high throughput sequencing data:

```
java -Xmx16g -jar picard.jar SamFormatConverter \
   I=AS_1.sam \
   O=AS_1.bam
```

Now we will fix some values in the alignment that are necessary for downstream analysis. 
Since several samples can be analyzed at the same time, we need to specify platform, sample and library used:

```
java -Xmx16g -jar picard.jar AddOrReplaceReadGroups \
   I=AS_1.bam \
   O=AS_1.sort.bam \
   SO=coordinate \
   RGID=AS_1 \
   RGLB=AS_1 \
   RGPL=Illumina \
   RGPU=AS_1 \
   RGSM=AS_1
```

>Q. Here we are assigning values at random. 
What would be more suitable values for the different flags? 
You can learn what every flag means [here](https://broadinstitute.github.io/picard/command-line-overview.html#AddOrReplaceReadGroups)

Finally we index the ``BAM`` file, so other tools have quick access to it:

```
java -Xmx16g -jar picard.jar BuildBamIndex \ 
   I=AS_1.sort.bam
```

## PCR duplicates (Picard)

When dealing with variant calling, an important step is to identify possible PCR duplicates, 
this to remove any bias when we are doing the actual calling, for this we can also use ``Picard`` tools:

```
java -Xmx16g -jar picard.jar MarkDuplicates \
   I=AS_1.sort.bam \
   O=AS_1.sort.mkdup.bam \
   M=AS_1.metrics 
```

Every time that we create a bam file, it is necessary to index it, so once more:
	
	java -Xmx16g -jar picard.jar BuildBamIndex \
	   I=AS_1.sort.mkdup.bam

## Mapping statistics (samtools)

Now that we have our alignment with marked duplicates, we are going to calculate 
some general 
statistics. We can produce similar stats with ``Picard`` and ``samtools``.
We then can gather all the reports in one HTML file using ``MultiQC``:

```
samtools flagstat AS_1.sort.mkdup.bam > AS_1.sort.mkdup.flagstat
samtools idxstats AS_1.sort.mkdup.bam > AS_1.sort.mkdup.idxstats
multiqc .
```
	
Open ``multiqc_report_bam.html`` and inspect the stats. 


>Q. Have all the reads been mapped to our reference genome? Which chromosome has more coverage? How many duplicates
are there in each sample?

***
### Next: [Exome IV: Alignment visualization](https://github.com/bcfgothenburg/VT18/wiki/Exome-IV:-Alignment-visualization)
### Previous: [Exome II: QC and trimming](https://github.com/bcfgothenburg/VT18/wiki/Exome-II:-QC-and-trimming)
***
_Created by Marcela Dávila_
