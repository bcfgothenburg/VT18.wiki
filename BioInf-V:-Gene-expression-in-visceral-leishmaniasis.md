### Course: VT18 Master Medical Biometry/Biostatistics, Introduction to Bioinformatics, Medizinische Fakultät Heidelberg 
<hr>

**The purpose of these exercises is to introduce you to the post-processing of RNA-seq data, in this case the differential expression analysis and pathway analysis.**

>Provide answers to questions that are marked with 'Q'.

## The Data

Leishmaniasis, is a disease caused by protozoan parasites of the genus Leishmania and spread by the bite of certain types of sandflies. Samples from infected and healthy individuals were sequenced. You can find the article of this study [here](https://academic.oup.com/jid/article-lookup/doi/10.1093/infdis/jiw446). The raw data (``fastq`` files) can be dowloaded from the [ENA](http://www.ebi.ac.uk/ena) (European Nucleotide Archive) database, under the project ``E-MTAB-4902``. 

These are the samples used:
	
| Run Accession | Type                   | ID    |
|---------------|------------------------|-------|
| ERR1523942    | Normal                 | Ctrl1 |
| ERR1523943    | Normal                 | Ctrl2 |
| ERR1523944    | Normal                 | Ctrl3 |
| ERR1523945    | Normal                 | Ctrl4 |
| ERR1523946    | Normal                 | Ctrl5 |
| ERR1523947    | Visceral Leishmaniasis | VL1   |
| ERR1523948    | Visceral Leishmaniasis | VL2   |
| ERR1523949    | Visceral Leishmaniasis | VL3   |

After processing the raw data (QC, alignment and counting), we can do a differential expression analysis. There are many software packages for this, such as ``DESeq2`` and ``edgeR``. We use the read counts per gene as input.

## DE analysis (DESeq2)

Here you will use ``DESeq2``, an R package that estimates variance-mean dependence in count data from high-throughput sequencing assays and tests for differential expression based on a model using the negative binomial distribution.

Start ``R`` in your local computer.

Select your working directory (where you have the ``geneCounts.txt`` file) by clicking: 

```Session -> Set Working Directory -> Choose directory```

> Copy/paste the following code but try to understand what each line is doing

Load the following libraries:

```r
library(DESeq2)
library(pheatmap)
```
Let's define the metadata for our samples, this will set the colors to be displayed in our graphs and define the grouping for the analysis:

```r
# Defining the sample names 
sampleNames <- c("Ctrl1", "Ctrl2", "Ctrl3", "Ctrl4", "Ctrl5", "VL1", "VL2", "VL3")

# Defining the sample grouping
conditionNames <- data.frame(condition = c("Ctrl", "Ctrl", "Ctrl", "Ctrl", "Ctrl", "VL", "VL", "VL"))

# Defining the Control and the Visceral Leishmaniasis group for plotting
annotation_col <- data.frame(
  Type = c("Ctrl", "Ctrl", "Ctrl", "Ctrl", "Ctrl", "VL", "VL", "VL")
)

# Defining the colors by group for plotting 
annotation_colors <- list(
  Type = c(Ctrl="cadetblue2", VL="deeppink3")
)

rownames(annotation_col) = sampleNames
```

Now we load the gene counts:

```r
# Reading the sample information 
counts <- read.table("geneCounts.txt", header=TRUE, row.names=1, sep="\t", as.is=TRUE)
colnames(counts) <- sampleNames
head(counts)
```

And construct the main data object. The ``DESeqDataSetFromMatrix`` function constructs a DESeq2 data set object integrating, the counts, the samples description and the experimental design:
 
```r
# Creating the DESeqDataSet
dds <- DESeqDataSetFromMatrix(countData=counts, colData=conditionNames, design =~condition)
head(dds)
```

One of the first things that we need to is to assess the overall similarity between the samples. We can create a PCA plot:

```r
# Data transformation
rld <- rlogTransformation(dds)

# Ploting PCA
plotPCA(rld)
```

Or we can look at the Euclidean distance:

```r
# Calculating distance among samples
sampleDist <- dist(t(assay(rld)))
sampleDistMtx <- as.matrix(sampleDist)
rownames(sampleDistMtx) <- sampleNames
colnames(sampleDistMtx) <- sampleNames

# Plotting the distances
pheatmap(sampleDistMtx, cluster_rows=sampleDist, cluster_cols=sampleDist, main="Sample distances", fontsize_row=12, annotation_col=annotation_col, annotation_colors=annotation_colors)
```

>Q1. Is the clustering consistent with our different groups? 

Now we can proceed with the differential expression testing. The ``DESeq`` function does all the hard work, it basically performs three steps:

* Compute a scaling factor for each sample to account for differences in read depth and complexity between samples
* Estimate the variance among samples
* Test for differences in expression among groups


```r
# DE test
dds <- DESeq(dds)
colnames(dds) <- sampleNames
head(dds)

# Extracting the results
res <- results(dds)
head(res)
```
>Q2. How many genes have you tested? use ``nrow(res)``

You can create a histogram of the padjusted and an MA-plot to inspect if there is any enrichment of DE genes:

```r
# Padjusted histogram
hist(res$padj, breaks=100, col="skyblue", border="slateblue", main="VL_vs_Ctrl", xlab="padj")

# MA-plot
plotMA(res, main="VL_vs_Ctrl", ylim=c(-5,5))
```

>Q3. What does the histogram tells you? What are the highest and lowest fold changes (approx) found in our dataset?

There are genes that have very low counts across all the samples, these can't be tested for DE so they end up with an ``NA`` p-adj. Let's remove them:

```r
# checking how many genes have 
sum(is.na(res$padj))

# removing the NA padj
res <- res[ ! is.na(res$padj), ]
```

>Q4. How many genes were removed?

Now let's save our results to a text file. This file will used later on for the the GO/pathway analyses:

```r
write.table(res, file="VL_vs_Ctrl_DE.txt", col.names=TRUE, row.names=TRUE, sep="\t", quote=FALSE, na="NA")
```

We can now explore our data a little bit more. We can focus on genes that are significant according to some criteria: false discovery rate (FDR) or log fold change. For example, we can filter the results so that 1% are expected to be false positives (genes with no actual difference in expression):

```
res_sig <- res[ which(res$padj < 0.01), ]
res_sig
```

>Q5. How many significant genes do you have?

To see the top 20 most upregulated genes:

```r
top=20
print(as.matrix(res_sig[ order(res_sig$log2FoldChange, decreasing=TRUE),][1:top,]))
```

>Q6. Make a note of the genes. Change the ``decreasing ``argument to ``FALSE``, what type of genes do you get? Make also a note of these genes.

It is also important to have a graphical representation of these results. A heat map of the significantly DE genes can be generated as follows:

```r
# Selecting the rlog-transformed counts of the DE genes
sig2heatmap <- assay(rld)[rownames(assay(rld))%in%rownames(res_sig),]

# Calculating the difference of the counts to the mean value
sig2heatmap_Mean <- sig2heatmap - rowMeans(sig2heatmap)
colnames(sig2heatmap_Mean) <- sampleNames

# Plotting
pheatmap(sig2heatmap_Mean, main="VL_vs_Ctrl Significant DE genes (0.01)", annotation_col=annotation_col, annotation_colors=annotation_colors, show_rownames=FALSE)
```

>Q7. What can you conclude from the heatmap?

You can of course plot the top 20 most significant genes:

```
# Selecting the top 20 genes based on adjusted pvalue
res_top <-res_sig[order(res_sig$padj),][1:top,]

# Selecting the rlog-transformed counts of the DE genes
top2heatmap <- assay(rld)[rownames(assay(rld))%in%rownames(res_top),]
colnames(top2heatmap) <- sampleNames

# Calculating the difference of the counts to the mean value
top2heatmap_Mean <- top2heatmap - rowMeans(top2heatmap)
colnames(top2heatmap_Mean) <- sampleNames

# Plotting
pheatmap(top2heatmap_Mean, main="VL_vs_Ctrl Significant DE genes (0.01)", annotation_col=annotation_col, annotation_colors=annotation_colors)
```

>Q8. What can you conclude from this heatmap?  Are the plotted genes in your top 20 most up/down regulated present in this list? 

It is also possible to plot the counts for individual genes:

```r
plotCounts(dds, gene="ENSG00000178752", intgroup="condition")
```

Try to plot some other genes

## GO analysis assignment with GOrilla

As with any other sequencing application, whenever we end up with lists of genes, we would like to investigate 
what are their functions and/or to which pathways they belong to. 

[GOrilla](http://cbl-gorilla.cs.technion.ac.il) is one of many tools for identifying and visualizing enriched GO terms in ranked lists of genes. It can be used in two ways: a) upload two lists, your chosen significant set and a background or b) 
one single ranked list (ranked by p-value).

Select the ``Two unranked list of genes`` approach extract the genes from ``VL_vs_Ctrl_DE.txt`` that are significant using the threshold ``padj < 0.01``. If you wish you can set a cut off for fold-change. It is common to set it to ``-1 > log2 foldchange > 1``. Paste your extracted `Ensembl IDs` directly into the tool ``GOrilla``. 

As for the ``background`` set, you can use the full set of genes in your ``VL_vs_Ctrl_DE.txt``.

Select ``All`` in Step 4. 

>Q9. Does the GO terms relate to the type of disease we are analyzing?

## Pathway analysis with REACTOME

Besides the function of the genes, it is also important to place the important genes in a more biological context (aka. pathways). [REACTOME](https://reactome.org) is a curated open source pathway database, that shows us a visualization of how molecules interact with each other.

Go to the ``Analyze Data`` page and paste the genes from ``VL_vs_Ctrl_DE.txt`` that are significant using the threshold ``padj < 0.01``. Run with default values.

A list of pathways will be listed, along with some statistics.

Select the ``O2/CO2 exchange in erythrocytes`` pathway, this will highlight it in the graphic representation. Click on the corresponding circle, this will give you the graphical representation of the reactions that take place this pathway.

>Q10. Do the pathways relate to the type of disease we are analyzing?


***
### Previous: [Introduction to Bioinformatics](https://github.com/bcfgothenburg/VT18/wiki/Introduction-to-Bioinformatics)
