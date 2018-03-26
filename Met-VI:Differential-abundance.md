### Course: VT18 Bioinformatics in Genomics (SC00027)
<hr>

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



***
### Previous: [Met VI: Taxonomical classification](https://github.com/bcfgothenburg/VT18/wiki/Met-VI:Taxonomical-classification)
### Home: [Bioinformatics in Genomics](https://github.com/bcfgothenburg/VT18/wiki/Bioinformatics-in-Genomics)





