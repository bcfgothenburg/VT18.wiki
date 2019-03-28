### Course: VT18 Bioinformatics in Genomics (SC00027)
<hr>

Now we can inspect the enrichment in the libraries (cumulative enrichment) 
and assess the overall signal similarities between libraries (correlation).

## Library enrichment (deepTools)

[deepTools](https://deeptools.readthedocs.io/en/develop/) is yet another suite of tools for the visualization, 
quality control and normalization of data from deep-sequencing DNA sequencing experiments. To compute the enrichment, we use ``plotFingerprint``:

```
python plotFingerprint \
   --bamfiles Forebrain_ctrl.rmdup.wo_black.sort.bam Forebrain_1.rmdup.wo_black.sort.bam Forebrain_2.rmdup.wo_black.sort.bam \
   --extendReads 110 \
   --binSize=10000 \
   --plotFile Forebrain.fingerprint.pdf \
   --labels Forebrain_ctrl Forebrain_1 Forebrain_2 \
   --plotTitle Forebrain.rmdup.wo_black
```

Inspect the enrichment plot (``XXX.fingerprint.pdf``). [Here](https://github.com/fidelram/deepTools/wiki/QC#bamFingerprint) you can find some help to interpret the graphs.

>Q. Can you tell which samples are ChIP and which are input? Are the cumulative enrichment plots in agreement with the cross-correlation metrics computed earlier?

## Coverage distribution (deepTools)

We can also inspect the distribution of the reads within specific regions, such as over a set of genes (``scale-regions``), where all regions are scaled to the same size around genes or relative to a point (``referece-point``), like around specific transcription start sites (TSS). 
First we use ``bamCompare`` to calculate the normalized coverage of our samples, and then we use ``computeMatrix`` followed by ``plotHeatmap`` to visualize the coverage distribution:

```
bamCompare 
   -b1 Forebrain_1.rmdup.wo_black.bam \
   -b2 Forebrain_ctrl.rmdup.wo_black.bam \ 
   -o Forebrain_1.rmdup.wo_black.bw \
   --normalizeTo1x

computeMatrix scale-regions \
   -S Forebrain_1.rmdup.wo_black.bw  \
   -R genes_mm10.bed \
   -b 2000 \
   -a 2000 \
   --outFileName Forebrain_1.rmdup.wo_black.gene.dat \
   --sortRegions=descend \
   --sortUsing=mean 

computeMatrix reference-point \
   -S Forebrain_1.rmdup.wo_black.bw \
   -R TSS_mm10_refseq.bed \
   -b 2000 \
   -a 2000 \
   --outFileName Forebrain_1.rmdup.wo_black.TSS.dat \
   --referencePoint=TSS \
   --sortRegions=descend \
   --sortUsing=mean

plotHeatmap \
   --matrixFile Forebrain_1.rmdup.wo_black.TSS.dat \
   --outFileName Forebrain_1.rmdup.wo_black.TSS.pdf \
   --sortRegions descend \
   --sortUsing mean \
   --regionsLabel gene \
   --startLabel "Start" \
   --endLabel "End"

plotHeatmap \
   --matrixFile Forebrain_ctrl.rmdup.wo_black.gene.dat \
   --outFileName Forebrain_ctrl.rmdup.wo_black.gene.pdf \
   --sortRegions descend \
   --sortUsing mean \
   --regionsLabel promoter

```

Open ``XXX.rmdup.wo_black.gene.pdf`` and ``XXX.rmdup.wo_black.TSS.pdf``. [Here](http://deeptools.readthedocs.io/en/latest/content/tools/computeMatrix.html#details) you can read on how to interpret the graphs.

>Q. Where are our enriched regions located? What are the difference between the ``scale-regions`` and ``reference-point`` graphs? 
	
***
### Next: [ChIPseq V: Peak calling](https://github.com/bcfgothenburg/VT18/wiki/ChIPseq-V:-Peak-calling)
### Previous: [ChPseq II: Alignment postprocessing](https://github.com/bcfgothenburg/VT18/wiki/ChIPseq-III:-Alignment-postprocessing)
***
_Created by Marcela Dávila and Santhilal Subash_

