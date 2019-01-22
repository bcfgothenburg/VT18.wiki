### Course: VT18 Bioinformatics in Genomics (SC00027)
<hr>

In this section, you will assess the quality of the ChIP-seq data using different QC methods

## Sequencing QC (FastQC, samtools, MultiQC)

We will start by looking at the quality of the data. Remember that even though we don't have the raw data (``fastq`` files), 
we can still use the [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) program to generate the QC report. It is also useful to create some statistics from the ``bam`` files, using [samtools](http://samtools.sourceforge.net/). 
Since we have a lot of samples, it is convenient to 
merge all the reports and stats files with [MultiQC](http://multiqc.info/):

```
for i in *bam; do fastqc -o . $i; done
for i in *bam; do samtools flagstats $i > $i.flagstat; done
for i in *bam; do samtools idxstats $i > $i.idxstats; done
multiqc .
```

Open ``multiqc_report_raw_bam.html`` in your web browser.

>Q. What are your conclusions about the sequencing quality?
	
## ChIP QC - cross correlation (phantompeakqualtools)

High-quality ChIP-seq experiments produce significant clustering of enriched DNA sequence tags at locations bound by the protein of interest, 
and the sequence tag density accumulates on forward and reverse strands centered around the binding site. 
Having this in mind we can compute the correlation between the strands and assess the quality of the ChIP-seq experiment.

[phantompeakqualtools](https://code.google.com/archive/p/phantompeakqualtools/) is a package that computes enrichment and quality measures
for ChIP-seq/DNase-seq/FAIRE-seq/MNase-seq data:

``` 
Rscript run_spp.R -c=Forebrain_ctrl.bam \
-savp=Forebrain_ctrl.xcor.pdf \
-out=Forebrain_ctrl.xcor_metrics.txt
```

Have a look at ``all_samples_xcor.txt``, this file contain different metrics. Columns 9, 10 and 11, are the important metrics:

| COL | Name | Description |
|------|----------|-------|
| COL1 | Filename| |
| COL2 | numReads | effective sequencing depth i.e. total number of mapped reads in input file |
| COL3 | estFragLen | comma separated strand cross-correlation peak(s) in decreasing order of correlation. In almost all cases, the top (first) value in the list represents the predominant fragment length |
| COL4 | corr_estFragLen | comma separated strand (Pearson) cross-correlation value(s)in decreasing order (col3 follows the same order) |
| COL5 | phantomPeak | Read length/phantom peak strand shift |
| COL6 | corr_phantomPeak | Correlation value at phantom peak |
| COL7| argmin_corr | strand shift at which cross-correlation is lowest |
| COL8  | min_corr | minimum value of cross-correlation |
| **COL9** | **Normalized strand cross-correlation coefficient** | **NSC = COL4 / COL8** |
| **COL10** | **Relative strand cross-correlation coefficient** | **RSC = (COL4 - COL8) / (COL6 - COL8)** |
| **COL11** | **Quality tag based on thresholded RSC** | **codes: -2:veryLow; -1:Low; 0:Medium; 1:High; 2:veryHigh** |

Open the cross-correlation plots (``XXX.xcor.pdf``). These are generated with the information in the ``all_samples_xcor.txt`` file. Somehow easier to look at.

>Q. With this data at hand, what are your conclusions on the ChIP-seq experiment? Did it work for all samples?.


***
### Next: [ChIPseq III: Alignment postprocessing](https://github.com/bcfgothenburg/VT18/wiki/ChIPseq-III:-Alignment-postprocessing)
### Previous: [ChIPseq I: Introduction](https://github.com/bcfgothenburg/VT18/wiki/ChIPseq-I:-Introduction)
***
_Created by Marcela Dávila and Santhilal Subash_
