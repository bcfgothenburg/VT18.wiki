### Course: VT18 Master Medical Biometry/Biostatistics, Introduction to Bioinformatics, Medizinische Fakultät Heidelberg 
<hr>


**The purpose of these exercises is to introduce a web-based system for accessing genome information and other molecular biology data, the  UCSC Genome Browser.**

>Provide answers to questions that are marked with 'Q'
   
Here we will examine the blood coagulation Factor IX, which is associated with the bleeding disease: Hemophilia B. The same gene we explored at NCBI.

## Genome Browser

Go to the [UCSC](https://genome.ucsc.edu/). At the top of the page you see several links, choose ``Genome Browser``. 
Then make sure to set the genome assembly you want to use. Under ``Genomes`` choose ``Human hg19.``
Type ``Factor IX`` in the search box. You will get a list of matching sequences. Follow the link  ``F9 (u004fas.1)``.

Click on the ``default tracks`` box. Check that the following tracks are set as follows:

 * Base Position -> dense
 * RefSeq_Genes -> full
 * OMIM Alleles -> dense
 * Conservaton -> full
 * Hide all other tracks 

Click on ``refresh`` 

The first thing you should notice is that there are two ``F9`` records.

>Q1. Why is that? What is the difference?

If we look at the conservation track.

>Q2. What are the most conserved regions? What can you predict for regions that are strongly conserved across different organisms?

As you may remember ``OMIM`` provides us with variants that are involved in disease. 
Zoom in on the second exon.

>Q3. Which disease(s) are related to mutations in this exon?
>Q4. How many variants are annotated to be involved in this disease? You can right click
in the track and display as full

A nice feature of this browser is that we can inspect the genomic environment. Zoom out to see other genes in the screen (you may zoom out 100x).

>Q5. What human gene is located "to the right" of Factor IX, and what strand is it on (plus or minus)? 
Is it the same strand as F9? Is it the same gene you got at NCBI (Q4 of previous practical)?

## The Table Browser

UCSC also provides text-based access to the genome assemblies and annotation data stored in the Genome Browser.

Let's suppose we would like to get the sequences of all genes in chrX that are transcribed from the
 positive strand and that overlap with expression data.

Go to the ``Table Browser`` under ``Tools`` and make sure the following is selected, since we want human sequences from RefSeq:

 * clade: mammal
 * genome: human
 * assembly: Dec 2013
 * group: Genes and predictions
 * track: NCBI RefSeq
 * table: RefSeq All (ncbiRefseq)
 
Now we need to filter the data, set the following:
 
 * positon: chrX
 * filter: create, set strand to ``+``, submit 
 * intersection: create, then
    * group: ``expression``
    * track: choose ``GTEx``, submit
 
This will select genes only on the positive strand from the chrX and that has an overlap with some kind of expression data.
 
Finally set the output format as ``sequence``. Click on ``summary/statistics``. Here you can see how many records matched your criteria. 

>Q6. How many sequence items are you counting?

You can now download the data by clicking get output, for further studies/processing. 
But we will skip this, unless you want to give it a try.

## Visualization of your own data

If you have information obtained from your own experimental work you may upload it to the UCSC browser. 

If you for instance have located novel variants, or novel expressed transcripts it could be interesting to view 
their location in context of several information resources. Here is a very simple toy example of how to add a custom track to the browser.  

Go to the ``Genome Browser``. Click on ``add custom tracks`` and paste the text below in the ``Paste URLs or data`` box and ``submit``:

```
   browser position chr22:20100000-20100900
   track name=coords description="Chromosome coordinates list" visibility=2, color=255,0,0,
   chr22 20100000 20100100
   chr22 20100500 20100600
```

In the resulting page all your custom tracks will be displayed. 
In this case, only the one we have created is shown. Click on ``go to genome browser`` to see you data.
 You should now see a new track with lines corresponding to the regions listed above in red.

>Q7. In this case what is the name of the gene overlapping with your custom tracks?

>Q8. What is the information that you would submit to highlight the first exon of the human factor IX gene?

***
**Move on to: [BioInf III: Ensembl](https://github.com/bcfgothenburg/VT18/wiki/BioInf-III:-Ensembl)**

**If you have time at the end of the practical feel free to do this section**
***

## Tools: BLAT 

You can also use the browser to identify a specific sequence.
Below is a primer pair designed to amplify one exon from a human gene; 

```
 1) TCTCTCCAACTTTGCACTTTTC  Forward
 2) AAGGCTAAGGTCAGCCATGA    Reverse
```

Try ``BLAT``  under ``Tools`` in UCSC to find the location of the sequence. 
(Still use the Human assembly hg19) and answer the following questions:

>Q9. For both primers what is the start and end position in bps? 

>Q10. Are the primers unique? and what strand do they bind? 

>Q11. What is the name of the gene the primers target?

>Q12. What is the number of the exon that is supposed to be amplified? 

>Q13. On what chromosome is the gene situated?


   
***
### Next: [BioInf III: Ensembl](https://github.com/bcfgothenburg/VT18/wiki/BioInf-III:-Ensembl)
### Previous: [BioInf II: UCSC](https://github.com/bcfgothenburg/VT18/wiki/BioInf-II:-UCSC)


