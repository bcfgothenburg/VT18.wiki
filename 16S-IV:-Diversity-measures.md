### Course: VT18 Bioinformatics in Genomics (SC00027)
<hr>

Diversity measurements help you describe ecological properties in your community. You can find more information [here](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4517945/).

``QIIME`` calculates the following diversity metrics as default:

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

## Alpha diversity

This measurement is often estimated as the number of species in a community (species richness).

```
qiime diversity core-metrics-phylogenetic \
  --i-phylogeny rooted-tree.qza \
  --i-table table.qza \
  --p-sampling-depth 29000 \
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

qiime diversity alpha-rarefaction \
  --i-table table.qza \
  --i-phylogeny rooted-tree.qza \
  --p-max-depth 29000 \
  --m-metadata-file sample_data.tsv \
  --o-visualization alpha-rarefaction.qzv
```
There are a lot of visualizations, so let's focus on the ``unweighted_unifrac_emperor.qzv`` file. Select different colors/shapes to visualize the Gender and Group. 

>Q. Do you see any obvious clustering?

>Q. Which categorical sample metadata columns are most strongly associated with the differences in microbial community richness? Are these differences statistically significant? Hint: Look at ``faith-pd-group-significance.qzv``

>Q. Which categorical sample metadata columns are most strongly associated with the differences in microbial community evenness? Are these differences statistically significant? Hint: Look at ``evenness-group-significance.qzv
``

Have a look at the ``alpha-rarefation.qzv`` file. Select the ``observer_otus`` Metric.

The ``top plot`` is an alpha rarefaction plot, and is primarily used to determine if the richness of the samples has been fully observed or sequenced. If the lines in the plot appear to “level out” (i.e., approach a slope of zero) at some sampling depth along the x-axis, that suggests that collecting additional sequences beyond that sampling depth would not be likely to result in the observation of additional features. If the lines in a plot don’t level out, this may be because the richness of the samples hasn’t been fully observed yet (because too few sequences were collected), or it could be an indicator that a lot of sequencing error remains in the data (which is being mistaken for novel diversity).

>Q. Do the samples had enough sequences, so that richness was fully observed?

The ``bottom plot`` illustrates the number of samples that remain in each group when the feature table is rarefied to each sampling depth. When grouping samples by metadata, it is therefore essential to look at the bottom plot to ensure that the data presented in the top plot is reliable.

## Beta diversity

This measures the diversity among communities.

```
qiime diversity beta-group-significance \
  --i-distance-matrix core-metrics-results/unweighted_unifrac_distance_matrix.qza \
  --m-metadata-file sample-metadata.tsv \
  --m-metadata-column Group \
  --p-pairwise \
  --o-visualization core-metrics-results/unweighted-unifrac-group-significance.qzv 

qiime diversity beta-group-significance \
  --i-distance-matrix core-metrics-results/unweighted_unifrac_distance_matrix.qza \
  --m-metadata-file sample-metadata.tsv \
  --m-metadata-column Gender \
  --p-pairwise \
  --o-visualization core-metrics-results/unweighted-unifrac-gender-significance.qzv 
```


>Q. Are the associations between ``gender`` and differences in microbial composition statistically significant? How about ``group``? Hint: Inspect the ``unweighted-unifrac-group-significance.qzv`` and ``unweighted-unifrac-gender-significance.qzv`` files.


***
### Next: [16S V: Taxonomic classification](https://github.com/bcfgothenburg/VT18/wiki/16S-V:-Taxonomic-classification)
### Previous: [16S III: Clustering](https://github.com/bcfgothenburg/VT18/wiki/16S-III:-Clustering)
***
_Created by Marcela Dávila and Lisa Olsson_

