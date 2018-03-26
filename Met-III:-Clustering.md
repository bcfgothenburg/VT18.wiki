### Course: VT18 Bioinformatics in Genomics (SC00027)
<hr>

## Data import in QIIME

Now that we have our dataset it is time to analyze it.  [QIIME 2](https://docs.qiime2.org/2018.2/) is a decentralized microbiome analysis package that covers the analysis from raw DNA sequence data to generation of quality figures and statistical results.

It is important to know that ``QIIME 2`` handles the data in a different format, called ``artifacts``. A QIIME 2 artifact contains data and metadata and typically has the ``.qza`` file extension. The metadata describes things about the data, such as its type, format, and how it was generated (provenance). Visualizations typically have the ``.qzv`` file extension. Both files can be inspected at  https://view.qiime2.org

First, let's import the data:

```
qiime tools import \
  --type 'SampleData[SequencesWithQuality]' \
  --input-path Filter \
  --source-format CasavaOneEightSingleLanePerSampleDirFmt \
  --output-path filter.qza 

qiime demux summarize \
   --i-data filter.qza \
   --o-visualization filter.qzv
```

Load ``filter.qzv``at https://view.qiime2.org

>Q. 

## Clustering (Deblur)

Traditionally, clustering of sequencing reads was based on the construction of molecular operational taxonomic units (OTUs): clusters of sequencing reads that differ by less than a fixed dissimilarity threshold. Today there are algorithms that  control errors sufficiently such that amplicon sequence variants (ASVs) can be resolved exactly, down to the level of single-nucleotide differences over the sequenced gene region.

For this step we will be using an implementation of [Deblur](http://msystems.asm.org/content/2/2/e00191-16), an algorithm that uses sequence error profiles.
 
```
qiime deblur denoise-16S \
  --i-demultiplexed-seqs demux-filtered.qza \
  --p-trim-length 254 \
  --o-representative-sequences rep-seqs.qza \
  --o-table table.qza \
  --p-sample-stats \
  --o-stats deblur-stats.qza

qiime deblur visualize-stats \
  --i-deblur-stats deblur-stats.qza \
  --o-visualization deblur-stats.qzv

qiime feature-table summarize \
  --i-table table.qza \
  --m-sample-metadata-file sample-metadata.tsv \
  --o-visualization table.qzv 

qiime feature-table tabulate-seqs \
  --i-data rep-seqs.qza \
  --o-visualization rep-seqs.qzv
```
Have a look at the and ``deblur-stats.qzv`` and ``rep-seqs.qzv``


The ``table.qzv`` file is a summary of how many sequences are associated with each sample and with each feature, histograms of those distributions, and some related summary statistics. While the ``rep-seqs.qzv`` file has links to easily BLAST each sequence against the NCBI nt database. 

>Q. What is the annotation of the most frequent sequence? Hint: Find the most frequent sequence from ``table.qzv`` under the ``Feature table`` table. Then find the sequence ID in the ``rep-seqs.qzv`` and follow the link

## Phylogenetic tree for diversity analyses (MAFFT, FastTree)

To generate phylogenetic diversity metrics (alpha and beta diversity) it is necessary to create a rooted phylogenetic tree of the ASV (amplicon sequence variant). In short we:

* make a multiple sequence alignment with [MAFFT](https://mafft.cbrc.jp/alignment/software/)
* mask the highly variable regions
* create a phylogenetic tree with [FastTree](http://www.microbesonline.org/fasttree/)
* root the tree applying midpoint rooting

```
qiime alignment mafft \
  --i-sequences rep-seqs.qza \
  --o-alignment aligned-rep-seqs.qza

qiime alignment mask \
  --i-alignment aligned-rep-seqs.qza \
  --o-masked-alignment masked-aligned-rep-seqs.qza


qiime phylogeny midpoint-root \
  --i-tree unrooted-tree.qza \
  --o-rooted-tree rooted-tree.qza

qiime tools export rooted-tree.qza --output-dir  tree

```

If you want to display the tree go to [NCBI's Tree View](https://www.ncbi.nlm.nih.gov/projects/treeview/index.html) and upload the ``.nwk``. Remember that you are looking at how the ASV's are related to each other, since we haven't done any taxonomic annotation so far.

***
### Next: [Met IV: Diversity measures](https://github.com/bcfgothenburg/VT18/wiki/Met-IV:-Diversity-measures)
### Previous: [Met II: QC and filtering](https://github.com/bcfgothenburg/VT18/wiki/Met-II:-QC-and-filtering)

