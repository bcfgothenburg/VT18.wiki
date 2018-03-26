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
   --i-data filter.qza \   --o-visualization filter.qzv


qiime tools import \
   --type 'SampleData[SequencesWithQuality]' \
   --input-path Filter \
   --source-format CasavaOneEightSingleLanePerSampleDirFmt \
   --output-path demux.qza

qiime demux summarize \
   --i-data demux.qza \
   --o-visualization demux.qzv

```



## Clustering (Deblur)

Traditionally, clustering of sequencing reads was based on the construction of molecular operational taxonomic units (OTUs): clusters of sequencing reads that differ by less than a fixed dissimilarity threshold. Today there are algorithms that  control errors sufficiently such that amplicon sequence variants (ASVs) can be resolved exactly, down to the level of single-nucleotide differences over the sequenced gene region.




## Sequence quality control and feature table construction
To filter the sequences ``QIIME 2`` has an implementation of [Deblur](http://msystems.asm.org/content/2/2/e00191-16), an algorithm that uses sequence error profiles. Its first step is to filter the reads based on quality scores and then the actual ``Deblur`` workflow is applied
 
```
qiime quality-filter q-score \
 --i-demux demux.qza \
 --o-filtered-sequences demux-filtered.qza \
 --o-filter-stats demux-filter-stats.qza

qiime metadata tabulate \
  --m-input-file demux-filter-stats.qza \
  --o-visualization demux-filter-stats.qzv

qiime deblur denoise-16S \
  --i-demultiplexed-seqs demux-filtered.qza \
  --p-trim-length 250 \
  --o-representative-sequences rep-seqs.qza \
  --o-table table.qza \
  --p-sample-stats \
  --o-stats deblur-stats.qza

qiime deblur visualize-stats \
  --i-deblur-stats deblur-stats.qza \
  --o-visualization deblur-stats.qzv

qiime feature-table summarize \
  --i-table table.qza \
  --o-visualization table.qzv \
  --m-sample-metadata-file sample-metadata.tsv

qiime feature-table tabulate-seqs \
  --i-data rep-seqs.qza \
  --o-visualization rep-seqs.qzv
```

Have a look at the ``demux-filter-stats.qzv`` and ``deblur-stats.qzv``

>Q.

The ``table.qzv`` file is a summary of how many sequences are associated with each sample and with each feature, histograms of those distributions, and some related summary statistics. While the ``rep-seqs.qzv`` file has links to easily BLAST each sequence against the NCBI nt database. 

>Q. What is the annotation of the most frequent sequence? Hint: Find the most frequent sequence from ``table.qzv`` under the ``Feature table`` table. Then find the sequence ID in the ``rep-seqs.qzv`` and follow the link



##Generate a tree for phylogenetic diversity analyses

To generate phylogenetic diversity metrics it is necessary to create a rooted phylogenetic tree of the ASV (amplicon sequence variant). In short we:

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

#Alpha and beta diversity analysis

The next step is to compute several alpha and beta diversity metrics:

* Alpha diversity
  * Shannon’s diversity index (a quantitative measure of community richness)
  * Observed OTUs (a qualitative measure of community richness)
  * Faith’s Phylogenetic Diversity (a qualitiative measure of community richness that incorporates phylogenetic relationships between the features)
  * Evenness (or Pielou’s Evenness; a measure of community evenness)
   
* Beta diversity
  * Jaccard distance (a qualitative measure of community dissimilarity)
  * Bray-Curtis distance (a quantitative measure of community dissimilarity)
  * unweighted UniFrac distance (a qualitative measure of community dissimilarity that incorporates phylogenetic relationships between the features)
  * weighted UniFrac distance (a quantitative measure of community dissimilarity that incorporates phylogenetic relationships between the features)

```
qiime diversity core-metrics-phylogenetic \
  --i-phylogeny rooted-tree.qza \
  --i-table table.qza \
  --p-sampling-depth 1109 \
  --m-metadata-file sample-metadata.tsv \
  --output-dir core-metrics-results

qiime diversity alpha-group-significance \
  --i-alpha-diversity core-metrics-results/faith_pd_vector.qza \
  --m-metadata-file sample-metadata.tsv \
  --o-visualization core-metrics-results/faith-pd-group-significance.qzv

qiime diversity alpha-group-significance \
  --i-alpha-diversity core-metrics-results/evenness_vector.qza \
  --m-metadata-file sample-metadata.tsv \
  --o-visualization core-metrics-results/evenness-group-significance.qzv

```

>Q. Which categorical sample metadata columns are most strongly associated with the differences in microbial community richness? Are these differences statistically significant?

>Q. Which categorical sample metadata columns are most strongly associated with the differences in microbial community evenness? Are these differences statistically significant?

Let's now test whether distances between samples within a group are more similar to each other than they are to samples from the other groups.

```
qiime diversity beta-group-significance \
  --i-distance-matrix core-metrics-results/unweighted_unifrac_distance_matrix.qza \
  --m-metadata-file sample-metadata.tsv \
  --m-metadata-column BodySite \
  --o-visualization core-metrics-results/unweighted-unifrac-body-site-significance.qzv \
  --p-pairwise

qiime diversity beta-group-significance \
  --i-distance-matrix core-metrics-results/unweighted_unifrac_distance_matrix.qza \
  --m-metadata-file sample-metadata.tsv \
  --m-metadata-column Subject \
  --o-visualization core-metrics-results/unweighted-unifrac-subject-group-significance.qzv \
  --p-pairwise

```

>Q. Are the associations between subjects and differences in microbial composition statistically significant? How about body sites? What specific pairs of body sites are significantly different from each other?


## Alpha rarefaction plotting

Average diversity values will be plotted for each sample at each even sampling depth, and samples can be grouped based on our metadata:

```
qiime diversity alpha-rarefaction \
  --i-table table.qza \
  --i-phylogeny rooted-tree.qza \
  --p-max-depth 4000 \
  --m-metadata-file sample-metadata.tsv \
  --o-visualization alpha-rarefaction.qzv
```

The visualization will have two plots. The top plot is an alpha rarefaction plot, and is primarily used to determine if the richness of the samples has been fully observed or sequenced. If the lines in the plot appear to “level out” (i.e., approach a slope of zero) at some sampling depth along the x-axis, that suggests that collecting additional sequences beyond that sampling depth would not be likely to result in the observation of additional features. If the lines in a plot don’t level out, this may be because the richness of the samples hasn’t been fully observed yet (because too few sequences were collected), or it could be an indicator that a lot of sequencing error remains in the data (which is being mistaken for novel diversity).

The bottom plot in this visualization is important when grouping samples by metadata. It illustrates the number of samples that remain in each group when the feature table is rarefied to each sampling depth. If a given sampling depth d is larger than the total frequency of a sample s (i.e., the number of sequences that were obtained for sample s), it is not possible to compute the diversity metric for sample s at sampling depth d. If many of the samples in a group have lower total frequencies than d, the average diversity presented for that group at d in the top plot will be unreliable because it will have been computed on relatively few samples. When grouping samples by metadata, it is therefore essential to look at the bottom plot to ensure that the data presented in the top plot is reliable.

>Q. When grouping samples by “BodySite” and viewing the alpha rarefaction plot for the “observed_otus” metric, which body sites (if any) appear to exhibit sufficient diversity coverage (i.e., their rarefaction curves level off)? How many sequence variants appear to be present in those body sites?

>Q. When grouping samples by “BodySite” and viewing the alpha rarefaction plot for the “observed_otus” metric, the line for the “right palm” samples appears to level out at about 40, but then jumps to about 140. What do you think is happening here? (Hint: be sure to look at both the top and bottom plots.)
Taxonomic analysis

# Taxonomical classification

Here we assign taxonomy to the ASV's using a pre-trained Naive Bayes classifier that was trained on the Greengenes 13_8 99% OTUs. 

```
qiime feature-classifier classify-sklearn \
  --i-classifier gg-13-8-99-515-806-nb-classifier.qza \
  --i-reads rep-seqs.qza \
  --o-classification taxonomy.qza

qiime metadata tabulate \
  --m-input-file taxonomy.qza \
  --o-visualization taxonomy.qzv

qiime taxa barplot \
  --i-table table.qza \
  --i-taxonomy taxonomy.qza \
  --m-metadata-file sample-metadata.tsv \
  --o-visualization taxa-bar-plots.qzv
```

>Q. Recall that our rep-seqs.qzv visualization allows you to easily BLAST the sequence associated with each feature against the NCBI nt database. Using that visualization and the taxonomy.qzv visualization created here, compare the taxonomic assignments with the taxonomy of the best BLAST hit for a few features. How similar are the assignments? If they’re dissimilar, at what taxonomic level do they begin to differ (e.g., species, genus, family, ...)?

>Q. Visualize the samples at Level 2 (which corresponds to the phylum level in this analysis), and then sort the samples by BodySite, then by Subject, and then by DaysSinceExperimentStart. What are the dominant phyla in each in BodySite? Do you observe any consistent change across the two subjects between DaysSinceExperimentStart 0 and the later timepoints?

## Differential abundance testing with ANCOM

Differential abundance testing in microbiome analysis is an active area of research. ANCOM can be applied to identify features that are differentially abundant (i.e. present in different abundances) across sample groups. ANCOM is implemented in the q2-composition plugin. ANCOM assumes that few (less than about 25%) of the features are changing between groups. 

```
qiime feature-table filter-samples \
  --i-table table.qza \
  --m-metadata-file sample-metadata.tsv \
  --p-where "BodySite='gut'" \
  --o-filtered-table gut-table.qza

qiime composition add-pseudocount \
  --i-table gut-table.qza \
  --o-composition-table comp-gut-table.qza

qiime composition ancom \
  --i-table comp-gut-table.qza \
  --m-metadata-file sample-metadata.tsv \
  --m-metadata-column Subject \
  --o-visualization ancom-Subject.qzv
```

>Q. Which sequence variants differ in abundance across Subject? In which subject is each sequence variant more abundant? What are the taxonomies of some of these sequence variants? (To answer the last question you’ll need to refer to another visualization that was generated in this tutorial.)

We can also performing a differential abundance test at a specific taxonomic level. 

```
qiime taxa collapse \
  --i-table gut-table.qza \
  --i-taxonomy taxonomy.qza \
  --p-level 6 \
  --o-collapsed-table gut-table-l6.qza

qiime composition add-pseudocount \
  --i-table gut-table-l6.qza \
  --o-composition-table comp-gut-table-l6.qza

qiime composition ancom \
  --i-table comp-gut-table-l6.qza \
  --m-metadata-file sample-metadata.tsv \
  --m-metadata-column Subject \
  --o-visualization l6-ancom-Subject.qzv
```

>Q. Which genera differ in abundance across Subject? In which subject is each genus more abundant?





 1929  time qiime deblur denoise-16S   --i-demultiplexed-seqs filter.qza   --p-trim-length 250   --o-representative-sequences rep-seqs.qza   --o-table table.qza   --p-sample-stats   --o-stats deblur-stats.qza &
 1952  qiime metadata tabulate   --m-input-file demux-filter-stats.qza   --o-visualization demux-filter-stats.qzv
 1956  time qiime deblur visualize-stats   --i-deblur-stats deblur-stats.qza   --o-visualization deblur-stats.qzv
 1957  qiime feature-table summarize   --i-table table.qza   --o-visualization table.qzv --m-sample-metadata-file sample_data_2.txt
 1961  qiime feature-table tabulate-seqs   --i-data rep-seqs.qza   --o-visualization rep-seqs.qzv
 1962  qiime alignment mafft   --i-sequences rep-seqs.qza   --o-alignment aligned-rep-seqs.qza
 1963  qiime alignment mask   --i-alignment aligned-rep-seqs.qza   --o-masked-alignment masked-aligned-rep-seqs.qza
 1964  qiime phylogeny fasttree   --i-alignment masked-aligned-rep-seqs.qza   --o-tree unrooted-tree.qza
 1965  qiime phylogeny midpoint-root   --i-tree unrooted-tree.qza   --o-rooted-tree rooted-tree.qza
 1967  qiime tools export rooted-tree.qza --output-dir  tree
 1969  qiime diversity core-metrics-phylogenetic   --i-phylogeny rooted-tree.qza   --i-table table.qza   --p-sampling-depth 29000   --m-metadata-file sample_data_2.txt   --output-dir core-metrics-results
 1973  qiime diversity alpha-group-significance   --i-alpha-diversity core-metrics-results/faith_pd_vector.qza   --m-metadata-file sample_data_2.txt   --o-visualization core-metrics-results/faith-pd-group-significance.qzv
 1979  qiime diversity beta-group-significance   --i-distance-matrix core-metrics-results/unweighted_unifrac_distance_matrix.qza   --m-metadata-file sample_data_2.txt  --m-metadata-column Group   --o-visualization core-metrics-results/unweighted-unifrac-group-significance.qzv   --p-pairwise
 1981  qiime diversity beta-group-significance   --i-distance-matrix core-metrics-results/unweighted_unifrac_distance_matrix.qza   --m-metadata-file sample_data_2.txt  --m-metadata-column Gender  --o-visualization core-metrics-results/unweighted-unifrac-gender-significance.qzv   --p-pairwise&
 1983  qiime diversity beta-group-significance   --i-distance-matrix core-metrics-results/unweighted_unifrac_distance_matrix.qza   --m-metadata-file sample_data_2.txt  --m-metadata-column DiabStatus  --o-visualization core-metrics-results/unweighted-unifrac-diabetes-significance.qzv   --p-pairwise&
 1985  qiime diversity alpha-rarefaction   --i-table table.qza   --i-phylogeny rooted-tree.qza   --p-max-depth 29000   --m-metadata-file sample_data_2.txt   --o-visualization alpha-rarefaction.qzv
 1987  qiime feature-classifier classify-sklearn   --i-classifier gg-13-8-99-515-806-nb-classifier.qza   --i-reads rep-seqs.qza   --o-classification taxonomy.qza
 1988  qiime metadata tabulate   --m-input-file taxonomy.qza   --o-visualization taxonomy.qzv
 1990  qiime taxa barplot   --i-table table.qza   --i-taxonomy taxonomy.qza   --m-metadata-file sample_data_2.txt   --o-visualization taxa-bar-plots.qzv


real	0m28.823s
user	0m18.464s
sys	0m6.156s

[1]+  Done                    time qiime tools import --type 'SampleData[SequencesWithQuality]' --input-path Pear --source-format CasavaOneEightSingleLanePerSampleDirFmt --output-path demux-single-end.qza



real	26m10.483s
user	26m1.576s
sys	0m3.704s

[1]-  Done                    time qiime quality-filter q-score --i-demux demux-single-end.qza --o-filtered-sequences demux-single-end-filtered.qza --o-filter-stats demux-single-end-filter-stats.qza


real	33m6.741s
user	32m42.924s
sys	0m7.776s

[2]-  Done                    time qiime deblur denoise-16S --i-demultiplexed-seqs hard-demux-single-end-filtered.qza --p-trim-length 254 --o-representative-sequences hard-rep-seqs-deblur.qza --o-table hard-table-deblur.qza --p-sample-stats --o-stats hard-deblur.stats.qza

real	57m36.961s
user	56m57.884s
sys	0m13.404s

[3]+  Done                    time qiime deblur denoise-16S --i-demultiplexed-seqs demux-single-end-filtered.qza --p-trim-length 254 --o-representative-sequences rep-seqs-deblur.qza --o-table table-deblur.qza --p-sample-stats --o-stats deblur.stats.qza


real	0m16.138s
user	0m15.516s
sys	0m0.452s

[1]+  Done                    time qiime alignment mafft --i-sequences rep-seqs.qza --o-alignment aligned-rep-seqs.qza



operational taxonomic units (OTUs): clusters of sequencing reads that differ by less than a fixed dissimilarity threshold. New methods control errors sufficiently such that amplicon sequence variants (ASVs)
