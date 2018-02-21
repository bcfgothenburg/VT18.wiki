### Course: VT18 Bioinformatics in Genomics (SC00027)
<hr>

## Methylation extraction

The methylation calls are already stored in the ``bam`` files. To get a more readable format, we need to extract this information:

```
bismark_methylation_extractor \
   --report -s --counts --bedGraph --gzip \
   -o . \
   B03_R1_trimmed.fq.gz_bismark_bt2.deduplicated.sort.bam
```

There are several files created:

|File|Description|
|-----|------|
|CpG_OT_..., CpG_CTOT_...| Context (CpG, CHG, CHH) Strand-specific (OT, CTOT, OB, CTOB) output |
|bedgraph| methylation call with its Methylation percentage|
|cov| methylation call with methylated and unmethylated counts|

Open one of the ``CpG_OB_XXX_R1_trimmed.fq.gz_bismark_bt2.deduplicated.sort.txt`` files. [Here](https://rawgit.com/FelixKrueger/Bismark/master/Docs/Bismark_User_Guide.html#appendix-iii-bismark-methylation-extractor) you can find information about the columns.

>Q. Just by eye, which context seems to be more abundant? Does it make sense according to the type of experiment?

Now open the ``cov`` file from the same sample you chose: ``CpG_OB_XXX_R1_trimmed.fq.gz_bismark_bt2.deduplicated.sort.txt.gz.bismark.cov``

>Q. How many calls would you end up if you only counted positions covered 30X? What does an 80% methylation mean?

## Visualization 

To visualize the methylation calls load the ``bedGraph`` from your chosen sample: ``CpG_OB_XXX_R1_trimmed.fq.gz_bismark_bt2.deduplicated.sort.txt.gz.bedGraph`` into ``IGV`` and have a look.

>Q. Are the methylated sites you identified by eye, called by Bismark?

``MultiQC`` can process the output files from ``Bismark``, so open ``multiqc_report_bismark.html``.

>Q. Which cytosine context is highly methylated? What does the ``M-bias`` plot tells you?

``Bismark`` can also provide you with a report:

```
bismark2report \
   --alignment_report B03_R1_trimmed.fq.gz_bismark_bt2_SE_report.txt \
   --dedup_report B03_R1_trimmed.fq.gz_bismark_bt2.deduplication_report.txt \ 
   --splitting_report B03_R1_trimmed.fq.gz_bismark_bt2.deduplicated.sort.bam_splitting_report.txt \
   --mbias_report B03_R1_trimmed.fq.gz_bismark_bt2.deduplicated.sort.M-bias.txt 
```
B03_R1_trimmed.fq.gz_bismark_bt2_SE_report.html

Open the ``XXX_R1_trimmed.fq.gz_bismark_bt2_SE_report.html`` files and compare them to the previous report.

>Q. Do they display the same information? 


***
### Next: [BSseq IV: Differential methylation](https://github.com/bcfgothenburg/VT18/wiki/BSseq-IV:-Differential-methylation)
### Previous: [BSseq II: QC and trimming](https://github.com/bcfgothenburg/VT18/wiki/BSseq-II:-QC-and-mapping)


