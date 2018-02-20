### Course: VT18 Bioinformatics in Genomics (SC00027)
<hr>

**The purpose of these exercises is to introduce you to the post-processing of RNA-seq data. 
You will start by assessing the quality of the sequencing data. Then you will perform a standard differential expression analysis
as well as a pathway analysis.**

>Your task is to identify possible differentially expressed (DE) genes that are specific to individuals infected with visceral leishmaniasis (VL).<br><br> Write a report where you shortly describe the different steps taken to identify statistical significant DE genes and their functional analysis, include any details you may consider important. Incorporate relevant graphical representations and your overall conclusions.
>>Answers to marked questions with a 'Q', are for you to explore different output files, you do not need to include them in the report

***
<p  align="center">
<img src="https://github.com/bcfgothenburg/HT17/blob/master/Alignment.PNG" width="80%"></p>

***

_Due to limit in time, you won't be running some analysis, but rather interpreting the results.
These analyses can be performed using a web server (Galaxy, for instance), where you can choose an array of tools to produce the same output files you will be provided with.
Throughout the practical, we include the command lines we have used in a linux environment to generate the output files._

## The Data

Leishmaniasis, is a disease caused by protozoan parasites of the genus Leishmania and spread by the bite of certain types of sandflies. The raw data (``fastq`` files) were downloaded from [ENA](http://www.ebi.ac.uk/ena) (European Nucleotide Archive) under the project ``E-MTAB-4902``. 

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

You can find the article [here](https://academic.oup.com/jid/article-lookup/doi/10.1093/infdis/jiw446)
	
***
### Next: [RNAseq II: QC and data preprocessing](https://github.com/bcfgothenburg/VT18/wiki/RNAseq-II:-QC-and-data-preprocessing)
### Home: [Bioinformatics in Genomics](https://github.com/bcfgothenburg/VT18/wiki/Bioinformatics-in-Genomics)