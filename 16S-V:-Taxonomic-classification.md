### Course: VT18 Bioinformatics in Genomics (SC00027)
<hr>

## Taxonomical classification

Here we assign taxonomy to the ASV's using a pre-trained Naive Bayes classifier that was trained on the Greengenes 13_8 99% OTUs, a 16S reference database, with clustered sequences at 99% sequence similarity.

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

The ``taxonomy.qzv`` file contains the taxonomy on each of our ASVs. Look for the sequences you blasted before and see if they have the same taxonomy assignment.


Open ``taxa-bar-plots.qzv``

>Q. What do the different taxonomic levels refer to?

Test the different sorting and taxonomic levels

>Q. What can you conclude from this?

***
### Next: [16S VI: Differential abundance](https://github.com/bcfgothenburg/VT18/wiki/16S-VI:-Differential-abundance)
### Previous: [16S IV: Diversity measures](https://github.com/bcfgothenburg/VT18/wiki/16S-IV:-Diversity-measures)
***
_Created by Marcela Dávila and Lisa Olsson_


