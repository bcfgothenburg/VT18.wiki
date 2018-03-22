### Course: VT18 Bioinformatics in Genomics (SC00027)
<hr>

As with any other sequencing application, whenever we end up with lists of genes, we would like to investigate 
what are their functions and/or to which pathways they belong to. 

The first thing to do is to annotate our peaks, in other words, associate our genomic regions with nearby genes. 

From the peak file, ``XXX.macs2_peaks.narrowPeak``, filter the peaks so you have the 1000 most significant protein binding regions. Select the chr,start and end columns and create a new file. 
https://github.com/bcfgothenburg/VT18/wiki/ChIPseq-II:-Experiment-and-sequencing-QC
[GREAT](http://bejerano.stanford.edu/great/public/html/index.php) assigns biological meaning to non-coding genomic regions by analyzing nearby genes annotation.

* Go to the ``GREAT`` webpage
* Select ``Mouse: NCBI build 38`` and upload the list of peaks you just filtered under ``Test regions``
* Select ``Whole genome`` as background regions
* Select ``Single nearest gene`` within ``2500`` kb
* ``Submit``

As you can see ``GREAT`` annotates the regions with GO terms, different Phenotypes, etc. To get the gene annotation for our peaks, under ``Job Description`` click on ``View all genomic region-gene associations``. Save the ``Gene -> genomics regions association table``.

Now that you have the targeted genes. Perform a functional analysis using any of the tools we have used during the course ([GOrilla](http://cbl-gorilla.cs.technion.ac.il/), [David](https://david.ncifcrf.gov/), [IPA](https://www.qiagenbioinformatics.com/product-login/) or [Enrichr](http://amp.pharm.mssm.edu/Enrichr/)).


>Q. What are your conclusions from this analysis? What kind of pathways are significant? Do these correspond to the function of CTCF?

### Well done! now you have the general workflow to identify protein binding sites!

***
### Home: [Bioinformatics in Genomics](https://github.com/bcfgothenburg/VT18/wiki/Bioinformatics-in-Genomics)
### Previous: [ChIPseq V: Peak calling](https://github.com/bcfgothenburg/VT18/wiki/ChIPseq-V:-Peak-calling)
