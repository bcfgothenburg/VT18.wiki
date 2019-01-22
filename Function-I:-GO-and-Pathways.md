### Course: VT18 Bioinformatics in Genomics (SC00027)
<hr>

**As with any other sequencing application, whenever we end up with lists of genes, we would like to investigate 
what are their functions and/or to which pathways they belong to, in other words do a functional analysis.**

>Your task is to try different tools for functional annotation using the DE genes you obtained from the analysis of individuals infected with visceral leishmaniasis (VL).<br><br>Write a report where you shortly describe your results. Incorporate relevant graphical representations and describe what tools you used to get the results. The immune system is complex and it is a difficult task to interpret the results even for an expert. But we encourage you to come up with hypothesis (ok with wild guesses here) that could explain the results from your analysis taking into account the gene ontology and pathways you identified. If you want, you are welcome to use article references, that could give support to your ideas. You might consider that gene expression seen can be due to both host defence and the parasite utilising and affecting the gene expression of the host to its advantage. (In this [paper](https://ac.els-cdn.com/S1995764512600844/1-s2.0-S1995764512600844-main.pdf?_tid=2b7bca94-92e5-4f06-a714-f69f3436d344&acdnat=1521107598_84ffde917a95671d245d0f19a7cc328f) you will find some information about how the host might be utilized by parasite).<br><br> Option: If you prefer you can instead write a report that describes some of the tools and make a comparison highlighting your view of advantages and disadvantages with respective tool.

>>Answers to marked questions with a 'Q', are for you to explore different tools, you do not need to include them in the report, but we encourage you to try all tools listed. For your report you are welcome to try other options.

## Investigate Protein Interaction
First take your genelist and sort it according to adjusted p-value.
> Q. What is the name of the most significant gene?

> Q. What is the name of the most upregulated gene that is also significant? (padj < 0.01)

> Q. Find out something about the function of these genes. Use e.g. NCBI gene.

Go to [HPRD ](http://www.hprd.org) - Query and enter the protein names.

> Q. How many interactions do these genes have in HPRD?

Now go to [BioGRID](https://thebiogrid.org) and check the two genes again.

> Q. How many interactions do you find for the two genes in BioGRID? 

> Q. Why do you think there is a difference? Make network graphs and download.

Now look at [String](https://string-db.org). Note that here edges do not necessarily mean that proteins physically bind to each other. Note also that all interactions may not be shown. Go to settings and change max number of interactors to show to 20.

>Q. Can you find the interactor TP53 for your most significant gene? If so click on legend and check what type of edges you have for this interaction?

In String you can upload more than one protein at once. Try to up-load the 20 most significant genes.

>Q. Do any of the proteins physically interact?

***
<p  align="center">
<img src="https://github.com/bcfgothenburg/VT18/blob/master/gorilla.PNG" width="30%"></p>

***
## GO analysis assignment with GOrilla

[GOrilla](http://cbl-gorilla.cs.technion.ac.il) is one of many tools for identifying and visualizing enriched GO terms in ranked lists of genes. It can be used in two ways: a) upload two lists, your chosen significant set and a background or b) 
one single ranked list (ranked by adjusted p-value).

First start to upload a single list, that is your list with DE genes sorted by adjusted p-value.
You should only have the Gene symbols or Ensembl IDs in the list when you submit to Gorilla.
> Q. What are the most enriched GO terms?

Then try the ``two lists`` approach. First extract the genes from your list that are significant using the threshold padj < 0.01. I you prefer you may also chose e.g. the 500 most significant genes.
If you wish you can set a cut off for fold-change. It is common to set it to ``-1 > log2 foldchange > 1``. Now divide the list in up-regulated and down-regulated genes. 
Paste your extracted `Ensemble IDs or GeneSymbols directly into the tool ``GOrilla`` as your target set.

You are free to choose to look at all ontologies or choose a main GO class (process, function, or component) to focus on. 
Tick the option to display results with ``REViGO``.

As for the _background_ set, you can use the full set of genes in your ``VL_vs_Ctrl_DE.txt``.
> Q. What are the most enriched GO terms now for up-regulated and down-regulated genes separately?

[REViGO](http://revigo.irb.hr/) is a tool that clusters and removes redundant GO-terms. From ``GOrilla`` follow the link ``Visualize output in REViGO`` and ``Start Revigo``.  Explore the table of clustered GO terms and different graph options. Note that you can also download R-scripts to plot your data using R locally.  This makes it possible for you to modify the figures if you like. 

***
<p  align="center">
<img src="https://github.com/bcfgothenburg/VT18/blob/master/panther.PNG" width="30%"></p>

***
## GO enrichment analysis with PANTHER

To find which GO terms are over-represented (or under-represented) in a gene set, it is necessary to perform an enrichment analysis. This can be done with [PANTHER](http://pantherdb.org/).
Note that in Panther you only upload a target set, which can be ranked or not ranked. The background is incorporated in the program. 
Use your preferred set of significant genes to explore:

* Functional classification viewed in pie chart
* Statistical overrepresentation test
  * Explore different Annotation Data Sets
  * Make sure to have a look at the different visualizations when you use a PANTHER Annotation Data Set
> Q. Compare with your results from Gorilla
***
<p  align="center">
<img src="https://github.com/bcfgothenburg/VT18/blob/master/reactome.PNG" width="30%"></p>

***

## Pathway analysis with REACTOME

Besides the function of the genes, it is also important to place the important genes in a more biological context (aka. pathways). [REACTOME](https://reactome.org) is a curated open source pathway database, that shows us a visualization of how molecules interact with each other.

Go to the ``Analyze Data`` page and paste your list of significant genes. 
In the detail panel you will se a sorted list with the most enriched pathways at top. Click on one of them and see to the left how this pathway is placed in the hierarchy of pathways. Now click at the node representating the most enriched pathway in the pathway panel to get a more detailed picture. 

> Q. Zoom in to check what genes were in your submitted set? (in most enriched pathway) 

> Q. Take picture for download that shows some of your submitted genes. 

> Q. Look in the hierarchy panel. Click at the closest blue icon to get a higher level overview. Download picture. 



***

<p  align="center">
<img src="https://github.com/bcfgothenburg/VT18/blob/master/david.PNG" width="30%"></p>

***
## Functional annotation with DAVID

[DAVID](https://david.ncifcrf.gov) is a Database for annotation, Visualization and Integrated Discovery. It provides a comprehensive set of functional annotation tools for any given gene list. you can identify enriched biological GO terms, visualize genes on BioCarta & KEGG pathway maps and convert gene identifiers from one type to another, among others.

Use your significant genes (Ensembl_Gene IDs) and try the ``Functional Annotation``. Explore the different Annotation Summary Results.

Use DAVID default values and look at the ``Functional Annotation Clustering``.<br>
Click at Help and Manual.
> Q. Can you find what information was used to make clusters?<br>
> Q. Do you find similar enriched GO terms as with other tools?<br>
> Q. Do you find any enriched KEGG pathway for disease?<br>
> Q. If so click on link to KEGG pathway. What is the disease and what genes were in your list? (blinking red) <br>

***
<p  align="center">
<img src="https://github.com/bcfgothenburg/VT18/blob/master/ipa.PNG" width="10%"></p>

***
## Pathway Analysis with Ingenuity

The ``Pathway Analysis`` from [Ingenuity](https://www.qiagenbioinformatics.com/product-login/) is another
alternative for functional analysis.

Upload your data, indicating which columns to upload: ``Gene Name`` as ``ID``, ``log2FoldChange`` as ``Expr Log ratio`` (Observation 1) and ``padj`` as ``Expr False Discovery Rate`` (Observation 1). Click ``Save``.

>Q. How many ``Unmapped IDs`` do you have? Select a couple and look for their annotation. Hint: you can use Ensembl

Run a new ``Core Analysis``, select ``Expression Analysis`` and ``Expr Log Ratio``. Remember that for running a ``Core Analysis`` you should have around 2000 genes, so feel free to filter the data as you see fit. Once the analysis is done inspect the ``Canonical Pathways``.

A positive z-score (orange) indicates that the pathway is predicted to be upregulated, while the negative z-score (blue) indicates a downregulated pathway. Select ``Stacked Bar Chart``, this view will show you the upregulated (red) and downregulated (green) proteins that are part of that specific pathway. Select one of the pathways and click on "open pathway". This will open the graphical representation of your selected pathway. 

Let's add upstream/downstream effects. Click on ``Overlay`` and select ``MAP (Molecule Activity Predictor)`` and click on ``Start prediction``. You will notice that predictions on activation(orange) and inhibition(blue) are now highlighted.

>Q. Can you find any inconsistent findings (yellow)? What is an inconsistent finding?

Now inspect the ``Diseases & Functions`` tab. 

>Q. Is this information in line with the type of disease we are investigating?

***

### Well done! 

***
### Home: [Bioinformatics in Genomics](https://github.com/bcfgothenburg/VT18/wiki/Bioinformatics-in-Genomics)
***
_Created by Katarina Truvé and Marcela Dávila_