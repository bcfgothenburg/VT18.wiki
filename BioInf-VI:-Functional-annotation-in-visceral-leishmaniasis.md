### Course: VT18 Master Medical Biometry/Biostatistics, Introduction to Bioinformatics, Medizinische Fakultät Heidelberg 
<hr>

**The purpose of these exercises is to introduce you to the post-processing of RNA-seq data, in this case the differential  pathway analysis.**

>Provide answers to questions that are marked with 'Q'.


## GO analysis assignment with GOrilla

As with any other sequencing application, whenever we end up with lists of genes, we would like to investigate 
what are their functions and/or to which pathways they belong to. 

[GOrilla](http://cbl-gorilla.cs.technion.ac.il) is one of many tools for identifying and visualizing enriched GO terms in ranked lists of genes. It can be used in two ways: a) upload two lists, your chosen significant set and a background or b) 
one single ranked list (ranked by p-value).

Select the ``Two unranked list of genes`` approach extract the genes from ``VL_vs_Ctrl_DE.txt`` that are significant using the threshold ``padj < 0.01``. If you wish you can set a cut off for fold-change. It is common to set it to ``-1 > log2 foldchange > 1``. Paste your extracted `Ensembl IDs` directly into the tool ``GOrilla``. 

As for the ``background`` set, you can use the full set of genes in your ``VL_vs_Ctrl_DE.txt``.

Select ``All`` in Step 4. 

>Q1. Does the GO terms relate to the type of disease we are analyzing?

## Pathway analysis with REACTOME

Besides the function of the genes, it is also important to place the important genes in a more biological context (aka. pathways). [REACTOME](https://reactome.org) is a curated open source pathway database, that shows us a visualization of how molecules interact with each other.

Go to the ``Analyze Data`` page and paste the genes from ``VL_vs_Ctrl_DE.txt`` that are significant using the threshold ``padj < 0.01``. Run with default values.

A list of pathways will be listed, along with some statistics.

Select the ``O2/CO2 exchange in erythrocytes`` pathway, this will highlight it in the graphic representation. Click on the corresponding circle, this will give you the graphical representation of the reactions that take place this pathway.

>Q2. Do the pathways relate to the type of disease we are analyzing?

## Functional analysis with Enrichr

[Enrichr](http://amp.pharm.mssm.edu/Enrichr/) is an interactive gene list enrichment analysis tool. It compiles
the information from different sources (transcription, pathways, ontologies, etc ) and compared them to the list of genes we want to analyze using Fisher's exact test and correcting with the Benjamini-Hochberg procedure. The advantage of this tool is that you can have a general idea from different databases, a disadvantage is that you don't have all the capabilities from the original source. 

Use the same list you have been using from ``VL_vs_Ctrl_DE.txt``, those that are significant using the threshold ``padj < 0.01``. In this case, you would need to convert the Ensemble identifiers into gene names. Use BioMart for this.
Once you have the list, ran Enrichr. Look under ``Pathways`` and ``Ontologies``. Explore the output formats (bargraphs, tables, grids, networks and clustergrams).

>Q3. Do these results resemble the ones you got using ``GOrilla`` and ``REACTOME``?

>Q4. Which tool do you prefer? Why?
 
***

### Previous: [Introduction to Bioinformatics](https://github.com/bcfgothenburg/VT18/wiki/Introduction-to-Bioinformatics)
***
_Created by Marcela Dávila and Katarina Truvé_
