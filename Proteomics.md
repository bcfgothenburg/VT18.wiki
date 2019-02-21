### Course: VT18 Proteomics (SC00003)
<hr>

**The aim of this practical is to get familiar with some statistical and bioinformatics methods to analyze QMS data, such as clustering, statistical significance among two groups, graphical representation and pathway analysis.**

## The Data

Your input data should look similar to: 

![proteomics.png](http://bio.biomedicine.gu.se/~marcela/courses/2016/proteomics/_images/proteomics.png)

Save it as a tab delimited file (txt).

>Make a note of the number of columns and rows (excluding the header)

## Data preprocessing

Let's read the data into ``R`` so we can process it.

Start ``R``. 

Select the directory where you have stored your data: ``File -> Change dir``  and point where you have your text file stored.

The next command, will read the data into a variable that we can then manipulate and analyze.``header`` tells R that you have headers in your input data, ``sep`` indicates how the columns are identified, in our case with tabs; and ``dec`` indicates the character that is used as decimal point. Check which decimal point you have in your file and use ``dec="."`` if it's a dot, otherwise use:


```r
myData <- read.delim("Test_set.txt", header=TRUE, sep="\t", dec=",")
```

The ``head`` command above will let you see the first columns of your variables, quite handy if you want to know what is stored in the different variables:
	

```r
head(myData)
```

The  ``tail`` command will show you the last lines of your variables:


```r
tail(myData)
```
	
In some cases there would be columns and/or rows annotated as ``NA``. These are tricky columns/rows so let's remove them. For instance if you have ``695`` rows and ``10`` columns with data (excluding the header), use:
	

```r
myData <- myData[1:695, 1:10]
```

Check the data with:


```r
head(myData)
tail(myData)
```
	
Now let's select data columns that have the protein expression:


```r
expr <- myData[,3:10] 	
head(expr)
```

Let's add the name of the proteins to each row. We can access them with the ``row.names`` function:


```r
head(myData[,1])
row.names(expr) <- myData[,1]
head(expr)
```
  
To check how many values (or proteins we have):
 

```r
nrow(expr)
```

It is common that in some experiments, we would have proteins without expression values, it is then necessary to remove those ``NA`` values. We can remove them with
the ``na.omit`` function:


```r
expr <- na.omit(expr)
```
 
>Q. Did you have any NA values? Hint: use ``nrow(expr)``

We need to check that the data is normally distributed. Sometimes the data is skewed to the right. Check if the distribution skewed to the right

```r
hist(unlist(expr),30)
```
If the data is skewed to the right it is a good idea to log-transform to get closer to a normal distribution. The histogram below is an example of rightly skewed data:

![](http://bolt.mph.ufl.edu/files/2012/07/images-mod1-histogram5.gif)

Save the plots by clicking on ``File -> Save as -> PDF`` in R.

>Q. Do you need to log-transform?

If you need to log-transform use the function ``log2``:

```r
expr.log <- log2(expr)
hist(unlist(expr.log),30)
```


## Principal Component Analysis (PCA)

Now that the data is pre-processed, let's calculate the principal component among the samples. 
PCA is a mathematical procedure which reveals the internal structure of the data, in other words, it explains the variance in the data. 

Since we have the data per protein, and we want to check the difference per sample and not per gene (at least not yet), we need to transpose the data (changing the columns to rows):


```r
expr.t <- t(expr.log)
head(expr.t[,1:5])
```
 
We then save the PCA calculation:


```r
expr.t.pc <- prcomp(expr.t, center=TRUE, scale=TRUE)
```
``center`` indicates whether the variables should be shifted to be zero centered and ``scale`` indicates whether the variables should be scaled to have unit variance.

By plotting it, we can identify which PC's are the ones that explain the variability of most of the data:


```r
plot(expr.t.pc)
```
 
>Q. Which PC's would be important to have a look at?

Now, let's visualize the PCA for the samples:


```r
pc <- expr.t.pc$x
plot(pc[1:8,1], pc[1:8,2], col="white", xlab="PC1", ylab="PC2")
text(pc[1:4,1], pc[1:4,2], colnames(expr.log)[1:4])
text(pc[5:8,1], pc[5:8,2], colnames(expr.log)[5:8], col="red")
```

``col`` sets the color, while ``xlab`` and ``ylab`` sets the labels for the *x* and *y* axis.
 	
>Q. What can you conclude from this plot?


## Fold change

Fold changes are commonly used in the biological sciences as a mechanism for comparing the relative size of two measurements. 

As a first step, we need to merge our biological replicates, so let's calculate the mean, for both the "plus-oxygen" and the "minus-oxygen", using the ``mean`` function:


```r
mean(as.numeric(expr[1,1:4])) 
```

In principal we would need to do this for every row!, however, R helps us to analyze all the data in one single step. The ``apply`` function tells R to do the same calculation over the entire data (How to use ``apply`` is out of the scope for this practical, but feel free to ask if you are curious):


```r
head(apply(expr[,1:4], 1, mean))
```

Now, we will use ``cbind`` to add the results (in this case the calculated means) as 2 extra columns at the end of our data matrix:
	

```r
expr.mn <- cbind(expr, mean_plus = apply(expr[,1:4], 1, mean), mean_minus = apply(expr[,5:8], 1, mean))
head(expr.mn)
```
  
Now, let's use the ``foldchange`` function:


```r
install.packages("gtools")
library(gtools) 
foldchange(expr.mn$mean_plus[1], expr.mn$mean_minus[1])
```
	
Let's calculate the foldchanges for all the data and add them as a separate columns:


```r
expr.mn.fc <- cbind(expr.mn, Fold_change = foldchange(expr.mn$mean_plus, expr.mn$mean_minus))
head(expr.mn.fc)
```
	
For this example we are going to filter the data with fold changes of ``+/-2``, but in principal you can use any threshold:


```r
expr.mn.fc[ which(expr.mn.fc$`Fold_change` > 2), ]
expr.mn.fc[ which(expr.mn.fc$`Fold_change` < -2), ]
```

Make a note of these proteins. 


## Calculating statistical significance

Now that we have identified differentially expressed candidates, it is necessary to determine if these changes are statistically significant, or not.
Let's use the ``t.test`` function:


```r
t.test(log2(expr[1,1:4]), log2(expr[1,5:8]))
```

>Q. What is the p-value of this test? Is it significant?

``apply`` and ``cbind`` will help us again, to calculate the p-values for every protein:
	

```r
res <- cbind(expr.mn.fc, pvalue = apply(expr.mn.fc, 1, function(x) {t.test(log2(x[1:4]), log2(x[5:8]))$p.value}))
head(res)
```

When we are testing for potential differences between datasets, the incidence of false positives (in this case, peptides that are falsely called differentially expressed when they are not) will increase when we increase the amount of tests performed. It is therefore necessary to perform a multiple testing correction, which will adjust the individual p-value for each peptide while keeping the overall error rate (or false positive rate).

The ``p.adjust`` function harbours several methods to correct our pvalues. In this case we will use the Benjamini and Hochberg test, which deals with the false discover rate (FDR): the expected proportion of false discoveries amongst the rejected null hypotheses:


```r
res <- cbind(res, fdr = p.adjust(res$pvalue, method="BH"))
head(res)
```

>Q. Are the protein candidates you identified before, statistically significant? Hint: use ``res[res$fdr < 0.05, ]`` to display the significant proteins based on FDR.

To count the number of statistically significant changes, we can:


```r
sum(res$pvalue < 0.05)
sum(res$fdr < 0.05)
```

>Q. Why are there less statistically significant changes when we filter our data based on FDR?

Save the results as a tab separated file:

```r
write.table(res, file="results.txt", col.names=NA, row.names=TRUE, sep="\t", quote=FALSE)
```
	
## Graphical representation of the data

It is always nice to have a graphical representation of the data. In this case we will create heatmaps, where the individual values will be represented as colors.

First, we need to create a matrix with the data:
 

```r
heatdata <- as.matrix(res[,1:8])
```

And then the heatmap:


```r
heatmap(heatdata, Colv=NA, margins=c(10,5))
```

``Colv`` sets if we want to create a column dendrogram while ``margins`` sets a space between the text and the outer margin.

>Q. What can you say from this plot?
	
Now let's create another heatmap where we use only those peptides with a ``p-value <= 0.05``:
	

```r
set <- na.omit(res[res$fdr <= 0.05, 1:8])
heatdata2 <- as.matrix(set[,1:8])
heatmap(heatdata2, Colv=NA, margins=c(10,5))
```

You can save the plots by clicking on ``File -> Save as -> PDF``.

## Pathway analysis

A pathway analysis of our statistically significant proteins would help us to identify relationships, mechanisms, functions and pathways of relevance. To do this we will use IPA (Ingenuity Pathway Analysis). 

Go to IPA's login page (http://www.ingenuity.com/products/login), load the data (the excel sheet where you have calculated the p-values and ratios) and run the ``Core analysis``. Feel free to explore all you want.
***
_Modified by Malin Östensson and Jari Martikainen, 2018._
_Developed by Arvid Sondén and Marcela Dávila, 2016_