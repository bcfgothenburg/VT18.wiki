### Course: VT18 Bioinformatics in Genomics (SC00027)
<hr>

Now that we know we have a good ChIP-Seq experiment. The next step is to identify binding sites.

## Peak calling (MACS2, bedops)

[MACS](https://github.com/taoliu/MACS) is one of many algorithms that identifies transcript binding sites. It manages regular peak calling 
(transcript signals for example) as well as broad peak calling (like histone modifications).

There are two trends on peak calling, one pools the different replicates and calls the peaks; and the second calls the peaks in each replicate and then
the focus is on common called peaks. Here we will focus on the pooled approach:

```
macs2 callpeak \
   -c Forebrain_ctrl.rmdup.wo_black.bam \
   -t Forebrain_1.rmdup.wo_black.bam Forebrain_2.rmdup.wo_black.bam \
   -f BAM \
   -g hs \
   -n Forebrain.pooled.macs2 \
   -q 0.01
```

There are different files generated, among them an excel table. Open ``XXX.macs2_peaks.xls`` and familiarize with the information displayed.

Make a note of the number of peaks called.

## Visualization (IGV)

Load the following alignment and peak files

| Type of file | File Name|
|-----------------------|--------------------------------|
| replicate 1 alignment | XXX_1.rmdup.wo_black.bam |
| replicate 2 alignment | XXX_2.rmdup.wo_black.bam |
| control alignment | XXX_ctrl.rmdup.wo_black.bam |
| replicate 1 tdf | XXX_1.rmdup.wo_black.tdf |
| replicate 2 tdf | XXX_2.rmdup.wo_black.tdf |
| control tdf | XXX_ctrl.rmdup.wo_black.tdf |
| pooled peaks | XXX.macs2_peaks.narrowPeak |

Inspect a couple of peaks

>Q. How does the read distribution look like? How does the control differ from the replicates? 

## Peak correlation (deepTools)

It is important to assess similarity of binding profiles between samples, but now based on the regions identified as binding sites. First we identify all the peak positions across tissues:

```
bedops --merge \
   Forebrain.macs2_peaks.narrowPeak.bed Intestine.macs2_peaks.narrowPeak.bed Lung.macs2_peaks.narrowPeak.bed Heart.macs2_peaks.narrowPeak.bed Kidney.macs2_peaks.narrowPeak.bed Midbrain.macs2_peaks.narrowPeak.bed Hindbrain.macs2_peaks.narrowPeak.bed Liver.macs2_peaks.narrowPeak.bed Stomach.macs2_peaks.narrowPeak.bed \
   > CTCF_pool.peaks.bed 
```

Then, using ``deepTools`` we extract the coverage of the peaks per sample and plot their correlation:

```
multiBamSummary BED-file \
   --BED CTCF_pool.peaks.bed \
   --bamfiles Forebrain_1.rmdup.wo_black.bam \
   Forebrain_2.rmdup.wo_black.bam Forebrain_ctrl.rmdup.wo_black.bam Heart_1.rmdup.wo_black.bam Heart_2.rmdup.wo_black.bam Heart_ctrl.rmdup.wo_black.bam Hindbrain_1.rmdup.wo_black.bam Hindbrain_2.rmdup.wo_black.bam Hindbrain_ctrl.rmdup.wo_black.bam Intestine_1.rmdup.wo_black.bam Intestine_2.rmdup.wo_black.bam Intestine_ctrl.rmdup.wo_black.bam Kidney_1.rmdup.wo_black.bam Kidney_2.rmdup.wo_black.bam Kidney_ctrl.rmdup.wo_black.bam Liver_1.rmdup.wo_black.bam Liver_2.rmdup.wo_black.bam Liver_ctrl.rmdup.wo_black.bam Lung_1.rmdup.wo_black.bam Lung_2.rmdup.wo_black.bam Lung_ctrl.rmdup.wo_black.bam Midbrain_1.rmdup.wo_black.bam Midbrain_2.rmdup.wo_black.bam Midbrain_ctrl.rmdup.wo_black.bam Stomach_1.rmdup.wo_black.bam 	Stomach_2.rmdup.wo_black.bam Stomach_ctrl.rmdup.wo_black.bam \
   --outFileName CTCF_pool.npz \
   --extendReads=110 \
   --labels Forebrain_1 Forebrain_2 Forebrain_ctrl Heart_1 Heart_2 Heart_ctrl Hindbrain_1 Hindbrain_2 Hindbrain_ctrl Intestine_1 Intestine_2 Intestine_ctrl Kidney_1 Kidney_2 Kidney_ctrl Liver_1 Liver_2 Liver_ctrl Lung_1 Lung_2 Lung_ctrl Midbrain_1 Midbrain_2 Midbrain_ctrl Stomach_1 Stomach_2 Stomach_ctrl 

plotCorrelation \
   --corData CTCF_pool.npz \
   --plotFile CTCF_pool.correlation.pdf \
   --outFileCorMatrix CTCF_pool.correlation_matrix.txt \
   --whatToPlot heatmap \
   --corMethod spearman  \
   --plotTitle  CTCF_pool
```

Open the ``CTCF_ind.correlation.pdf`` plot.

>Q. Is the pattern of library clustering consistent with biological differences between the samples?


## Peak coverage distribution (deepTools)

Now we can inspect the coverage distribution focusing only on the peaks: 

```
computeMatrix scale-regions \
   -S Forebrain_1.rmdup.wo_black.bw Forebrain_2.rmdup.wo_black.bw\
   -b 2000 \
   -a 2000 \
   --outFileName Forebrain.rmdup.wo_black.peak.dat \
   --sortRegions=descend \
   --sortUsing=mean \
   -R Forebrain.macs2_peaks.narrowPeak.bed 

plotHeatmap \
   --matrixFile Forebrain.rmdup.wo_black.peak.dat \
   --outFileName Forebrain.rmdup.wo_black.peak.pdf \
   --sortRegions descend \
   --sortUsing mean \
   --regionsLabel peak \
   --startLabel "Start" \
   --endLabel "End"
```

Open the ``XXX.rmdup.wo_black.peak.pdf`` files.

>Q. What differences can you see in comparison to the previous plots
	
***
### Next: [ChIPseq VI: Functional analysis](https://github.com/bcfgothenburg/VT18/wiki/ChIPseq-VI:-Functional-analysis)
### Previous: [ChIPseq IV: Library enrichment](https://github.com/bcfgothenburg/VT18/wiki/ChIPseq-IV:-Library-enrichment)
***
_Created by Marcela Dávila and Santhilal Subash_
