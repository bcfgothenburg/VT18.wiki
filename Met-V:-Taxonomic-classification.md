### Course: VT18 Bioinformatics in Genomics (SC00027)
<hr>

## Taxonomical classification

Here we assign taxonomy to the ASV's using a pre-trained Naive Bayes classifier that was trained on the Greengenes 13_8 99% OTUs. TEXT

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

***
### Next: [Met VI: Differential abundance](https://github.com/bcfgothenburg/VT18/wiki/Met-VI:Differential-abundance)
### Previous: [Met IV: Diversity measures](https://github.com/bcfgothenburg/VT18/wiki/Met-IV:-Diversity-measures)


