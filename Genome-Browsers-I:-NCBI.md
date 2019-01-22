### Course: VT18 Bioinformatics in Genomics (SC00027)
<hr>

**The aim of these exercises is to introduce you to the frequently used NCBI system for accessing molecular biology information.**

>Provide answers to questions that are marked with 'Q'.
   
***
<img src="https://github.com/bcfgothenburg/VT18/blob/master/ncbi.jpg" width="20%">

***

Here we will examine the blood coagulation Factor IX, which is associated with the bleeding disease: Hemophilia B.

## Global search

Go to  [NCBI](http://www.ncbi.nlm.nih.gov/) . You will see all the different databases listed on your left.

Enter ``Factor IX`` and see how many hits you get in the different datasets.

>Q1. What would happen if instead of searching for Factor IX you search F9, which is the name of the gene for this coagulation factor?

Select ``Gene`` and locate the gene that codes for the human ``Factor IX``. Choose and scroll down and see what information you can find about this gene. 

>Q2. In what tissue is this gene the most expressed? (Look at total ``RNA from 20 human tissues``)

>Q3. How many orthologues genes can you find?

>Q4. How many different names (aliases) do you find for this gene?

>Q5. What conditions have been associated with this gene? 

Look under the header ``NCBI Reference Sequences (RefSeq)``

>Q6. How many different isoforms are there of this gene?

Choose isoform 1 and click on thus click the link ``NP_000124.1``

>Q7. How many amino acids are there in this isoform 1?

Click on ``Graphics``. Now you will see the features of the protein and not the gene!

>Q8. Why do you think one part of the protein is called ``heavy chain`` and the other ``light chain``?

## 3D structure database

Go back to the Gene report header ``NCBI Reference Sequences (RefSeq)``.
Follow the link to UniProtKB/Swiss-Prot ID ``P00740``. 
Scroll down and scan what information you can get here. 

Go to the header ``Structure``. 
You can see here for what parts of the protein that there are known 3D structures.

Look for the 3D structure with the entry ID ``1RFN``. Click on the image of the protein and view the slide show. 
You can also chose the ``3D Visualisation`` link to the right and play around with different views of the structure.

>Q9. For this structure you can find three bound ligands, which are they and to what chain do they bind?

>Q10. What are the weights of the two different chains?

## OMIM database

Information about diseases associated with this gene can be found at the OMIM (Mendelian Inheritance in Man (OMIM) database. 

Go back to the the Gene report and click ``OMIM`` under ``Related information``. 

Click on the entry ``300746 - Coagulation factor IX; F9``.

There is a lot of information related to this specific gene.

>Q11. Can you find the mode of inheritance for Hemophilia B?

Under ``Allelic Variants`` there is a list of mutations that are linked to disease. 
One of the allelic variants is called ``SEATTLE-2`` and causes severe hemophilia B.

>Q12. What is the difference between this variant and the normal gene? What is the effect on the protein with this change in the gene?

## Query retrieval

In this section you will try some queries with the NCBI search tool to understand the 
difference in the syntax as well as learn how to perform advanced searches to retrieve 
specific data. 

To begin with we will use the ``human MLH1 gene``, implicated in colon cancer, to illustrate some principles.

### Boolean operators

Go to the ``Nucleotide Database``, perform a search for the following terms and make note of the number of hits you get. 

| Term                      |  Counts   |
| ------------------------- | ---------:|
| MLH1 AND cancer AND human |           |
| MLH1 AND cancer OR human  |           |
| MLH1 AND (cancer OR human)|           |
| MLH1 AND cancer NOT human |           |

>Q13. Why do you get different number of hits? Draw a Venn diagram for each term that illustrate what is included in the different searches

Go back and search “MLH1 cancer human”. Did you get any hits? Can you figure out why? Try without the ``“ ”``. 

To the right you can see the ``Search details`` (i.e how the search engine interpreted your question 
in the form of a boolean expression). 
You can change the settings in this box and see how the counts change. 
Try to remove: ``OR human[All Fields]``, and add ``AND colon[All Fields]``

>Q14. How does the count change with these two settings?

### Advanced Search Builder

As you saw above you can be more specific and specify in what fields to search for a term.

Click on ``Advanced`` under the search box.

>Q15. How many records do you retrieve when searching for sequences where MLH1 is found in the title of the 
record and where the sequence is from the human organism.

>Q16. How many chimpanzee sequences that have the word ``mRNA`` in their titles are available?

>Q17. How many of the previous sequences are less than 100 nucleotides? Hint: Enter a range of 
``Sequence length`` where you specify a range in the format 1:100

>Q18. How many of the previous sequences are left if you filter away sequences described as ``partial``?

You might also be interested to filter out a list of genes that have been reported with a certain condition.

Go to ``Gene database`` and try to identify genes involved in ``Mitochondrial biogenesis`` in humans.

>Q19. How did you formulate the search question? Did you use ``“ ”``?

>Q20. How many genes did you find? 

Download the list of genes

>Q21. What caution should be made? What would you need to do to manually curate the list?

### Good luck!

***
### Next: [Genome Browsers II: UCSC](https://github.com/bcfgothenburg/VT18/wiki/Genome-Browsers-II:-UCSC)
### Home: [Bioinformatics in Genomics](https://github.com/bcfgothenburg/VT18/wiki/Bioinformatics-in-Genomics)
***
_Created by Marcela Dávila and Tore Samuelsson_
