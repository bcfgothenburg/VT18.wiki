### Course: VT18 Bioinformatics in Genomics (SC00027)
<hr>

There are many software packages for differential expression analysis of RNA-seq data. Several tools, such as ``DESeq2`` and ``edgeR``, start from read counts per gene and use the discrete nature of the data to do statistical tests appropriate for this kind of data.

## DE analysis (DESeq2)

Here you will use ``DESeq2``, an R package that estimates variance-mean dependence in count data from high-throughput sequencing assays and tests for differential expression based on a model using the negative binomial distribution.

Start ``R`` in your local computer.

Select your working directory (where you have the ``geneCounts.txt`` file) by clicking: ``Session -> Set Working Directory -> Choose directory``

> Copy/paste the following code but try to understand what each line is doing

Load the following libraries:

```r
library(DESeq2)
library(pheatmap)
library(biomaRt)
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

And construct the main data object. The ``DESeqDataSetFromMatrix`` function constructs a DESeq2 data set object. This  integrates the counts, the samples description and the experimental design:
 
```r
# Creating the DESeqDataSet
dds <- DESeqDataSetFromMatrix(countData=counts, colData=conditionNames, design =~condition)
head(dds)
```

One of the first things that we need to do is to assess the overall similarity between the samples. We can create a PCA plot:

```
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

>Q. Is the clustering consistent with our different groups? 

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
>Q. How many genes have you tested? use ``nrow(res)``

Remember that since we are doing a lot of tests, as many as genes in our experiment, we need to correct our pvalues. ``DESeq`` already did this while testing for differences among our groups, so let's create a histogram of these adjusted pvalues and an MA-plot to inspect if there is any enrichment of DE genes:

```r
# Padjusted histogram
hist(res$padj, breaks=100, col="skyblue", border="slateblue", main="VL_vs_Ctrl", xlab="padj")

# MA-plot
plotMA(res, main="VL_vs_Ctrl", ylim=c(-8,8))
```

>Q. What does the histogram tell you? What are the highest and lowest fold changes (approx) found in our dataset?

There are genes that have very low counts across all the samples, these can't be tested for DE so they end up with an ``NA`` p-adj. Let's remove them:

```r
# checking how many genes have 
sum(is.na(res$padj))

# removing the NA padj
res <- res[ ! is.na(res$padj), ]
```

>Q. How many genes were removed?

We can now explore our data a little bit more. We can focus on genes that are significant according to some criteria: false discovery rate (FDR) or log fold change. For example, we can filter the results so that 1% are expected to be false positives (genes with no actual difference in expression):

```
res_sig <- res[ which(res$padj < 0.01), ]
res_sig
```

>Q. How many significant genes do you have?

To see the top 20 most upregulated genes:

```r
top=20
print(as.matrix(res_sig[ order(res_sig$log2FoldChange, decreasing=TRUE),][1:top,]))
```

>Q. Make a note of the genes. Change the ``decreasing ``argument to ``FALSE``, what type of genes do you get? Make also a note of these genes.

It is also important to have a graphical representation of these results. A heatmap of the significantly DE genes can be generated as follows:

```r
# Selecting the rlog-transformed counts of the DE genes
sig2heatmap <- assay(rld)[rownames(assay(rld))%in%rownames(res_sig),]

# Calculating the difference of the counts to the mean value
sig2heatmap_Mean <- sig2heatmap - rowMeans(sig2heatmap)
colnames(sig2heatmap_Mean) <- sampleNames

# Plotting
pheatmap(sig2heatmap_Mean, main="VL_vs_Ctrl Significant DE genes (0.01)", annotation_col=annotation_col, annotation_colors=annotation_colors, show_rownames=FALSE)
```

>Q.  What does the heatmap tell you?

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

>Q. What can you conclude from this heatmap?  Are the plotted genes in your top 20 most up/down regulated list? 

It is also possible to plot the counts for individual genes:

```r
plotCounts(dds, gene="ENSG00000178752", intgroup="condition")
```

>Q. Try to plot some other genes

Adding different types of identifiers to our significant genes help us to use web-based tools, especially when they require a specific identifier (different to the ones we have for instance). You could do this directly at ``BioMart``'s webpage, but let's use ``R`` this time! 

```r
# specifying which BioMart database and dataset we want to use
ensembl = useMart(biomart="ensembl",dataset="hsapiens_gene_ensembl")

# acquiring the corresponding gene names
getBM(attributes=c("ensembl_gene_id", "external_gene_name"), filters="ensembl_gene_id", values=rownames(res_sig), mart=ensembl) -> symbol
rownames(symbol) <- symbol$ensembl_gene_id
symbol <- symbol[-1]
head(symbol)

# adding the identifiers to our original data
merge(as.data.frame(res_sig), symbol, by="row.names", all.x=TRUE) -> res_sig_ann
head(res_sig_ann)
```
 
[Here](https://bioconductor.org/packages/release/bioc/vignettes/biomaRt/inst/doc/biomaRt.html) you can find more information on how to use the ``biomaRt`` package.


Now let's save our results to a text file. This file will used later on for the the GO and pathway analyses:

```r
write.table(res_sig_ann, file="VL_vs_Ctrl_DE.txt", col.names=TRUE, row.names=TRUE, sep="\t", quote=FALSE, na="NA")
```

### Well done! now you have the general workflow to identify deferentially expressed genes!

***
### Next: [RNAseq IV: Functional analysis](https://github.com/bcfgothenburg/VT18/wiki/RNAseq-IV:-Functional-analysis)
### Home: [Bioinformatics in Genomics](https://github.com/bcfgothenburg/VT18/wiki/Bioinformatics-in-Genomics)


