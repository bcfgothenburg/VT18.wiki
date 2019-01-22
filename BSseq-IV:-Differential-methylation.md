### Course: VT18 Bioinformatics in Genomics (SC00027)
<hr>

Now, we will use [SeqMonk](http://www.bioinformatics.babraham.ac.uk/projects/seqmonk/), a tool to visualize and analyze high throughput mapped sequence data (not only bisulfite data!). It has different workflows integrated to quantitate mapped data to allow comparisons between datasets, as well as different statistical analysis, visualizations and reporting types.

Launch ``SeqMonk``.

## Selecting the genome

If this is the first time you use ``SeqMonk``, you need to download the genome you will be using:

Select ``File -> New Project -> Import Genome From Server -> H -> Homo sapiens -> GRCh37 -> Download``

Then just select ``GRCh37 -> Start new Project``. You will see:

| Section         | type of information |
|-----------------|---------------------|
| Data view       | overview of your DataSets, DataGroups, Replicate Sets, Annotation sets and ProbeLists |
| Genome view     | the chromosomes of the current genome |
| Chromosome view | where the data is displayed  |

Locate each section.

## Importing data

Now, import the  methylation sites. 
Click on ``File -> Import Data -> Text (Generic)`` and select 
the 6 methylation calls from the CpG's mapped to the original bottom strand (``CpG_OB_XXX_R1_trimmed.fq.gz_bismark_bt2.deduplicated.sort.txt``).

Set the following (check that the numbering below matches your data, if not, change accordingly):

 * Start row  -> 1
 * Chr Col    -> 3
 * Start Col  -> 4
 * End Col    -> 4
 * Strand Col -> 2
 
Then click on ``Import``.

If you click ``Data Sets`` in the ``Data View`` section, you will see the imported files.

## Defining  replicate sets

Since we have several replicates, it is important to identify them, so they are treated as such in the downstream analysis. 

Click on ``Data -> Edit Replicate Sets -> Add New Replicate Set ->`` type in ``blood -> OK``. Select ``blood`` from ``Groups``, then select the three 
blood samples that are under the ``Unused DataStores`` window and click on ``Add``. 

Create a liver replicate set in the same way as above for the blood replicate set. And ``Close``. Check that your replicate sets were created. Look under ``Replicate Sets`` in the ``Data View`` section.

Right click on them and select ``Show track in Chromosome view``. 

To clean up a little, click on ``View -> Set Data Tracks``. Select all the ``CpG_OB`` tracks and ``Remove -> ok``

Click on a chromosome and see how the reads are displayed in the ``Chromosome view``. 

## Defining regions of interest

The regions of interest can be created in different ways, we could use our targeted regions, or we could use the entire genome. 
Here we will generate these regions based on coverage. As a rule of thumb, a coverage of ``10`` reads is considered enough to include 
a region for further analysis (within a research setting!).

``Data -> Define probes -> Read position generator``. Select all the ``CpG_OB`` tracks under the ``Stores to use``
and set to ``10`` the ``Minimum read count per position``. Then click on ``Create probes -> Close``. You can find the regions list under ``Probe Lists`` in the ``Data View`` section.

>Q. How many probes were created?

## Quantitation
 
In order to use any of the analysis tools in ``SeqMonk``, we need to quantitate the data. This will 
allow us to compare different conditions.

Select ``Data -> Quantitate Existing Probes -> Enrichment Quantitation -> Quantitate``

>Q. What is quantitation? Explain a couple of the quantitation methods?

Let's create some plots to compare the samples:

Select ``Plots -> Scatter Plot``. Select to plot ``blood`` vs ``liver``. 
Select ``Plots -> Box Whisker Plot -> Visible Data Stores``.

>Q. Are there any indications that there are genes with tissue specific methylation. Try a couple of more plots 

## Differential methylation

``SeqMonk`` has a number of in-built analysis ready to be used. Although this is quite convenient, remember to always understand what
the software is doing.

Select ``Data -> Quantitation Pipelines -> Bisulphite methylation over features``.
Set to ``10`` the ``Minimum count to include a position`` and ``Run Pipeline``

Now let's identify CpGs with methylation differences greater than 25%. Select ``All Probes`` from the ``Data View`` section. Then click on ``Filtering -> Filter on Value Differences -> Individual probes``. Select ``blood`` and ``liver`` as groups and set ``Maximum as 
difference in quantitated value``. Under ``must be between``, fill in a 25 in the first square and leave in blank the second, 
then ``Run Filter -> OK -> Close``.

>Q. How many probes do you have now? Look under the ``Probe Lists" in the  Hint: the filtered probes are stored in ``Data View`` section


To identify statistically significant differences in methylation, select the filtered probes from 
the ``Probe Lists``. Click on ``Filtering -> Filter by Statistical Test -> Continuous values statistics -> Replicated data -> Replicate set Stats (t-test/ANOVA)``. Then select ``blood`` and 
``liver`` and set the pvalue cutoff to 0.01 and ``Run Filter -> OK -> Close``

>Q. How many probes do you have now? 

Plot these probes.

>Q. Are there any indications that there are genes with tissue specific methylation? why is this different from the previous set of plots?

Inspect some of the regions.

Now let's download the list as a table. Click on ``Reports -> Probe Group report -> select  "all overlapping"  "CDS" -> OK -> Save ``

>Q. What would be your top 10 gene candidates with tissue-specific methylation? 


### Well done! now you have the general workflow to identify differentially methylated regions!
***
### Previous: [BSseq III: Extraction and filtering](https://github.com/bcfgothenburg/VT18/wiki/BSseq-III:-Extraction-and-filtering)
### Home: [Bioinformatics in Genomics](https://github.com/bcfgothenburg/VT18/wiki/Bioinformatics-in-Genomics)
***
_Created by Marcela Dávila and Martina Olsson_


