### Course: VT18 Master Medical Biometry/Biostatistics, Introduction to Bioinformatics, Medizinische Fakultät Heidelberg 
<hr>

**The aim of these exercises is to introduce you to the frequently used NCBI system for accessing molecular biology information.**

>Provide answers to questions that are marked with 'Q'.
   
Here we will examine the blood coagulation Factor IX, which is associated with the bleeding disease: Hemophilia B.

## Global search

Go to  [NCBI](http://www.ncbi.nlm.nih.gov/) . You will see all the different databases listed on your left.

Enter ``Factor IX`` and see how many hits you get in the different datasets.

>Q1. What would happen if instead of searching for Factor IX you search F9, which is the name of the gene for this coagulation factor?

## Gene database

Select ``Gene`` and locate the gene that codes for the human ``Factor IX``.
 Click on it and scroll down. Answer the following: 

Under ``Genomic context``:

>Q2. In which chromosome is it located? 

>Q3. How many exons does it have? 

>Q4. Which genes are upstream and downstream of F9?

Under ``Expression``:

>Q5. In what tissue is this gene the most expressed? Select 
``RNA from 20 human tissues``

Under ``General gene information``:

>Q6. How many orthologues genes can you find? Mention 5 organisms

>Q7. What do you think this gene do? 

Under ``NCBI Reference Sequences (RefSeq)``

>Q8. How many different isoforms are there of this gene?

## Protein database

Right click on the isoform 1 (``NP_000124.1``) and open in a new window::

>Q9. How many amino acids are there in this isoform?

Click on ``Graphics``. 
Now you will see the features of the protein and not the gene!

Under the ``Mature Peptide AA features`` you will see 3 Mature peptides.

>Q10. Why do you think one is called ``heavy chain`` 
and the other ``light chain``?

## 3D structure database (Uniprot and PDB)

Go back to the ``Gene`` window. Under ``NCBI Reference Sequences (RefSeq)``.
Follow the link to UniProtKB/Swiss-Prot ID ``P00740``, opening it in a new window. 

Under ``Function``:
>Q11. Does the function you mentioned in Q7 agree with the function 
described here?

Under ``Names & Taxonomy``:

>Q12. Which other names does the protein have?

Go to the header ``Structure``. 
You can see here for what parts of the protein that there are known 
3D structures.

Right click in the entry ID ``1RFN`` and open in a new window. 

>Q13. What are the weights of the two different chains?

Click on the Menu (top-right), right click on the ``3D Visualisation`` link
and open in a new window. Play 
around with different views of the structure.

>Q14. For this structure you can find three bound ligands, 
which are they and to what chain do they bind?


## OMIM database

Information about diseases associated with this gene can be found at the 
OMIM (Mendelian Inheritance in Man (OMIM) database. 

Go back to the the ``Gene`` window.
Right click in ``OMIM`` under ``Related information`` and open in a 
new window.

>Q15. Which diseases are related to this gene?

Click on the entry ``300746 - Coagulation factor IX; F9``.

There is a lot of information related to this specific gene. 
Under ``Allelic Variants`` there is a list of mutations that are 
linked to disease. One of the allelic variants is called 
``SEATTLE-2`` and causes severe hemophilia B.

>Q16. What is the difference between this variant and 
the normal gene? What is the effect on the protein with this change in
 the gene?

***
**Move on to: [BioInf II: UCSC](https://github.com/bcfgothenburg/VT18/wiki/BioInf-II:-UCSC)**

**If you have time at the end of the practical feel free to do this section**
***

## Query retrieval

In this section you will try some queries with the NCBI search tool to understand the 
difference in the syntax as well as learn how to perform advanced searches to retrieve 
specific data. 

To begin with we will use the ``human MLH1 gene``, implicated in colon cancer, to illustrate some principles.

### Boolean operators and adjacency searching

Go to the ``Nucleotide Database``, perform a search for the 
following terms and make note of the number of hits you get. 

|No| Term                      |  Counts   |
|--| ------------------------- | ---------:|
|1 | MLH1 AND cancer AND human |           |
|2 | MLH1 AND cancer OR human  |           |
|3 | MLH1 AND (cancer OR human)|           |
|4 | MLH1 AND cancer NOT human |           |


>Q17. Why do you get different number of hits? 
Draw a Venn diagram for each term that illustrate what is included in 
searches 1-4

### Advanced Search Builder

Sometimes it is necessary to be more specific in our searches.

Click on ``Advanced`` under the search box.

>Q18. How many records do you retrieve when searching for sequences 
where MLH1 is found in the title of the 
record and where the sequence is from the human organism.

>Q19. How many chimpanzee sequences that have the word ``mRNA``
in their titles are available?

>Q20. How many of the previous sequences are less than 100 nucleotides? 
Hint: Enter a range of 
``Sequence length`` where you specify a range in the format 1:100

>Q21. How many of the previous sequences are left if you filter away 
sequences described as ``partial``?


***
### Next: [BioInf II: UCSC](https://github.com/bcfgothenburg/VT18/wiki/BioInf-II:-UCSC)
### Previous: [Introduction to Bioinformatics](https://github.com/bcfgothenburg/VT18/wiki/Introduction-to-Bioinformatics)
***
_Created by Marcela Dávila and Tore Samuelsson_
