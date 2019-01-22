### Course: VT18 Master Medical Biometry/Biostatistics, Introduction to Bioinformatics, Medizinische Fakultät Heidelberg 
<hr>

**The purpose of these exercises is to introduce common procedures in biological sequence alignment and software frequently used.**

>Provide answers to questions that are marked with 'Q'.
   
HIV (Human Immunodeficiency Virus) is a lentivirus (a type of retrovirus), i.e. it has an RNA genome and replicates through a DNA intermediate. The HIV genome contains only 9 genes. A schematic view of the HIV genome is shown below.

***
<img src="https://github.com/bcfgothenburg/VT18/blob/master/HIV_GME.JPG" width="80%">.
***

For many of the following exercises we will make use of programs that are part of the EMBOSS package (The European Molecular Biology Open Source Software Suite). Use any of these EMBOSS Explorer servers:

 * http://bio.biomedicine.gu.se/emboss
 * http://emboss.bioinformatics.nl/

If these are not available, look [here](http://emboss.sourceforge.net/servers/#explorer)

## Open Reading Frames

Protein synthesis (translation) always starts at the codon AUG (translated to M). Let's examine the complete nucleotide sequence of the HIV genome: ``genome_dna.fa``. The EMBOSS program ``plotorf`` identifies open reading frames that start with such a codon and shows them graphically. Locate the program in one of the servers and run with default parameters. 

Compare the ORFs you got to these proteins:

| Protein name | Nucleotide positions |
|--------------|---------------------:|
| GAG          |    336...1838         |
| POL          |   1631...4642         |
| VIF          |   4587...5165         |
| VPR          |   5105...5341         |
| VPU          |   5608...5856         |
| ENV          |   5771...8341         |
| NEF          |   8343...8714         |

>Q1. Do the predictions from ``plotorf`` correspond to the real enconded proteins?


## Translation of nucleotide sequences

An mRNA molecule directs the synthesis of proteins. Each codon (=triplet, three base sequence) specifies an amino acid according to the genetic code. ``sixpack`` is another program from the EMBOSS package that translates a sequence into its six possible reading frames. Use the program to translate the mRNA of the GAG gene: ``gag_mrna.fa``, using default parameters.

The program will create two output files in the same page: ``outfile`` and ``outseq``.

Look at the amino acid sequences for the first 120 nucleotides in the sixpack ``outfile``

>Q2. Is any of the reading frames likely to encode a protein?

This is the GAG protein:

```
>Gag_protein gi|2801504|gb|AAC82593.1| Gag [Human immunodeficiency virus 1]
MGARASVLSGGELDRWEKIRLRPGGKKKYKLKHIVWASRELERFAVNPGLLETSEGCRQILGQLQPSLQT
GSEELRSLYNTVATLYCVHQRIEIKDTKEALDKIEEEQNKSKKKAQQAAADTGHSNQVSQNYPIVQNIQG
QMVHQAISPRTLNAWVKVVEEKAFSPEVIPMFSALSEGATPQDLNTMLNTVGGHQAAMQMLKETINEEAA
EWDRVHPVHAGPIAPGQMREPRGSDIAGTTSTLQEQIGWMTNNPPIPVGEIYKRWIILGLNKIVRMYSPT
SILDIRQGPKEPFRDYVDRFYKTLRAEQASQEVKNWMTETLLVQNANPDCKTILKALGPAATLEEMMTAC
QGVGGPGHKARVLAEAMSQVTNSATIMMQRGNFRNQRKIVKCFNCGKEGHTARNCRAPRKKGCWKCGKEG
HQMKDCTERQANFLGKIWPSYKGRPGNFLQSRPEPTAPPEESFRSGVETTTPPQKQEPIDKELYPLTSLR
SLFGNDPSSQ
```
>Q3. Comparing this protein sequence with your ``sixpack`` results, is the GAG protein encoded by this mRNA?

## Finding repeats 

Repeat regions within the genome can be identified when the sequence is compared to itself. The ``dottup`` program performs such comparisons and plots them for visualization. The ``hiv_ltr_dna.fa`` sequence has a portion of the HIV genome covering the first and last 500 nucleotides. Run ``dottup`` with default parameters.

In the schematic representation of the HIV genome (see above) you can see a region in the 5' terminal part similar to a region in the 3' terminal end.

>Q4. Are you able to identify this region in the ``dottup`` plot? How long is this repeat (approximately from the graph)?

## BLAST and homologues to HIV proteins

Acquired Immune Deficiency Syndrome (AIDS) is caused by two closely related variants of Human Immunodeficiency Virus one (HIV-1) and Human Immunodeficiency Virus two (HIV-2). HIV-1 is responsible for the global pandemic, while HIV-2 has, until recently, been restricted to West Africa and appears to be less virulent in its effects. Viruses related to HIV have been found in many species of non-human primates (monkeys, apes, ...) and have been named Simian Immunodeficiency Virus, SIV.

To identify similar proteins in other organisms we use BLAST, which you can reach at [NCBI](https://blast.ncbi.nlm.nih.gov/Blast.cgi).

Use the ``rev_prot.fa`` (the reverse transcriptase in HIV) and use it as query
 at the NCBI BLAST. Select ``Swissprot`` as database and run. Once it finished, click on``Formatting options``, select ``Old View``, tick ``NCBI-gi``and ``Reformat``.

You should find numerous hits that correspond to REV proteins from different HIV-1 isolates, that have good e-values (e-values smaller than 0.001). Compare some of this hits to the ones that have e-values greater than 0.001.

>Q5. List some differences

You may also find hits to REV proteins from human HIV-2 and monkey viruses named Simian immunodeficiency virus (SIV). (These have names in swissprot REV_HV2* and REV_SIV*, respectively).

>Q6. How many hits to HIV-2 REV and SIV REV do you find? 


Multiple alignments - Origin of HIV
-----------------------------------

``env_prot.fa`` has 13 different protein sequences from isolates of HIV1, HIV2, chimpanzee (SIVCZ) and macaque monkey (SIVM1 and SIVML).

Go to [ClustalO](http://www.ebi.ac.uk/Tools/msa/clustalo/), the web interface of a multiple sequence alignment program. Upload the ``env_prot.fa`` file. Check that you are selecting ``protein`` as format and run with default parameters.

Once you have the results, click on ``Show colors``.

Remember that a summary of conservation is given below the sequences. 

 * **\*** indicates positions which have a single, fully conserved residue
 * **:** indicates positions with strong functional conservation, and 
 * **.** indicates positions with weaker functional conservation.

>Q7. Are you able to identify two major groups? What sequences are contained in the respective groups?

Select ``Phylogenetic Tree``.You will see the phylogenetic tree (evolutionary order) of your sequences.

>Q8. What does this tree tell us about the phylogenetic relationship of HIV-1, HIV-2 and SIV?

When you've thought about the problem, you can read this brief [explanation](http://www.cbs.dtu.dk/dtucourse/cookbooks/gorm/phd.malign.phylo/HIV-phylogeny.php)

## Multiple alignments - HIV drug resistance

A number of drugs against HIV have been developed. One example is AZT which acts as an inhibitor to the reverse transcriptase (RT) encoded by the HIV genome. AZT binds to the active site of the RT and as a result blocks its polymerase activity. However, the mutation frequency of the HIV genome is very high, and resistance to AZT develops easily. This typically occurs by changing amino acids close to the active site so that the affinity for AZT is reduced.

The ``rt_isolates.fa`` file contains amino acid sequences of the RT from AZT resistant as well as sensitive strains. 

Use [ClustalO](http://www.ebi.ac.uk/Tools/msa/clustalo/) again and make a multiple alignment of the RT isolates.

Examine closely the alignment. You should be able to identify two amino acid positions that have been mutated in all the AZT resistant strains. These mutations are responsible of their resistance to the drug. 

>Q9. What are these positions and what are the amino acid changes?

***
**If you have time at the end of the practical feel free to do this section**
***

## HIV-1 RT structure

[This](https://www.youtube.com/watch?v=RO8MP3wMvqg) is an animation describing in a simple manner the life cycle of the HIV virus and explains how the virus may be battled through inhibition of critical mechanisms. And [this](https://www.youtube.com/watch?v=h7V1eVwxV_c) other video explains in more detail the mechanism of action for the Reverse Transcriptase (RT) inhibitors in HIV treatment.

Now let's identify the key elements that are targeted to generate treatments for an HIV infection and understand how the HIV virus responds by creating resistance to these drugs.

[1RTD](https://www.ncbi.nlm.nih.gov/Structure/pdb/1RTD) is an X-ray crystallography structure of HIV-1 RT in complex with DNA. Open the link, this will take you to the Structure database at NCBI.  In the ``Molecular Graphic`` window, you will find a link to ``launch the full feature in iCn3D``, follow the link.

Under ``Structure``, click on ``1RTD``. You will see how the whole structure is highlighted. Then select: 

```
Surface -> Type -> Molecular Surface
```

Look at the structure from different angles by dragging with the mouse. You will identify the following:

 * chainA in light gray (1RTD_A). It is composed of two domains: 
   * the polymerase domain: that catalyzes the polymerization of a complementary DNA strand using an RNA template
   * the RNase H domain: that catalyzes degradation of the RNA template
 * chainB in yellow (1RTD_B).  Composed only of a polymerase domain
 * In blue and pink you see the DNA-RNA complex (1RTD_E and 1RTD_F)

To identify other components, select 

```
Surface -> Type -> Remove``. Then ``Style -> Proteins -> Hide
```

Now you can easily  see the DNA-RNA complex together with:

 * Four magnesium ions in green (1RTD_MG, 1RTD_MG2,1RTD_MG2 and 1RTD_MG4) that are needed to stabilize the structural conformation
 * A thyamine (T), that will be incorporated to the DNA by this machinery

Let's put back chainA. Under ``Chain``, select ``1RTD_A`` and then:

```
Style -> Protein -> Ribbon
```

You can see how the DNA-RNA complex is sitting along the protein guiding it to incorporate the thyamine. Let's focus on the "hand":

```
Style -> Protein -> Hide
```

To highlight the "hand":

```
Select -> Advanced
```

In the new window fill in with the following values:

```
Select: .A:1-324
Name:   polymerase 
```

Click on ``Save Selection``. Under ``Custom``, select ``polymerase`` and then:

```
Style -> Protein -> Ribbon
Color -> Unicolor -> Red
```

To highlight the "Thumb", under the ``Select -> Advanced``, create a new selection:

```
Select: .A:245-324
Name:   thumb
```

Click on ``Save Selection``. Under ``Custom``, select ``thumb`` and then:

```
Style -> Protein -> Ribbon
Color -> Unicolor -> Yellow
```

Rotate the figure until you see the hand as in the figure:

***
<img src="https://github.com/bcfgothenburg/VT18/blob/master/rt3.PNG" width="30%">.
***

Let's add some catalytical aspartates, that are critical for the polymerase function. Under the ``Select -> Advanced``, create a new selection:

```
Select: .A:110,185,186
Name:   aspartates
```

Click on ``Save Selection``. Under ``Custom``, select ``aspartates`` and then:

```
Style -> Protein -> Sphere
Color -> Unicolor -> Cyan
```

And finally, a key tyrosine that stabilizes the template-primer with a hydrogen bond. Under the ``Select -> Advanced``, create a new selection:

```
Select: .A:183
Name:   tyrosine
```

Click on ``Save Selection``. Under ``Custom``, select ``tyrosine`` and then:

```Style -> Protein -> Sphere
Color -> Unicolor -> Gray
```

See how all these key elements are situated close to each other, coordinating the elongation of the DNA-RNA complex.

In a previous exercise, you aligned RT sequences from AZT resistant strains using ClustalO. You identified two residues that are mutated in all three AZT resistant isolates. Highlight these positions in the structure.

>Q10. How could these mutations interfere in the treatment of HIV?


***
### Previous: [Introduction to Bioinformatics](https://github.com/bcfgothenburg/VT18/wiki/Introduction-to-Bioinformatics)
***
_Created by Marcela Dávila and Tore Samuelsson_