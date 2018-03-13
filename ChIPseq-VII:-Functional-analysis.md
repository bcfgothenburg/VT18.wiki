### Course: VT18 Bioinformatics in Genomics (SC00027)
<hr>

As with any other sequencing application, whenever we end up with lists of genes, we would like to investigate 
what are their functions and/or to which pathways they belong to. 

The first thing to do is to annotate our peaks, in other words, associate our genomic regions with nearby genes. [GREAT](http://bejerano.stanford.edu/great/public/html/index.php) assigns biological meaning to non-coding genomic regions by analyzing nearby genes annotation.

* Go to the ``GREAT`` webpage
* Select ``Mouse: NCBI build 38`` and copy the list of peaks you filtered during the motif analysis (``1000`` top peaks) under ``Test regions``
* Select ``Whole gneome`` as background regions
* Select ``Single nearest gene`` within ``2500`` kb
* ``Submit``

As you can see ``GREAT`` annotates the regions with GO terms, different Phenotypes, etc. To get the gene annotation for our peaks, under ``Job Description`` click on ``View all genomic region-gene associations``. Save teh ``Gene -> genomics regions association table``.

Now that you have the targeted genes. Perform a functional analysis using any of the tools we have used during the course ([GOrilla](http://cbl-gorilla.cs.technion.ac.il/), [David](https://david.ncifcrf.gov/) or [IPA](https://www.qiagenbioinformatics.com/product-login/)).


>Q. What are your conclusions from this analysis? What kind of pathways are significant? Do these correspond to the function of CTCF?

### Well done! now you have the general workflow to identify protein binding sites!

***
Feel free to test the motif analysis if you have time or are curious
### [ChIPseq VI: Motif analysis](https://github.com/bcfgothenburg/VT18/wiki/ChIPseq-VI:-Motif-analysis)
***
### Home: [Bioinformatics in Genomics](https://github.com/bcfgothenburg/VT18/wiki/Bioinformatics-in-Genomics)

