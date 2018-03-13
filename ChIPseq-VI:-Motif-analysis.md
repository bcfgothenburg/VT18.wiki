### Course: VT18 Bioinformatics in Genomics (SC00027)
<hr>

As we said at the beginning, CTCF binds to the DNA where this consensus sequence is present:  CCGCGNGGNGGCAG

Here you will identify any motif from the list of peaks we obtained using [MEME Suite](http://meme-suite.org/), 
a motif-based sequence analysis tool set. Go to [Meme-ChIP](http://meme-suite.org/tools/meme-chip) (Motif analysis of Large Nucleotide Datasets). 

As you can see, the input for this program is a set of sequences. In our case the sequences where the peaks are found. We will use the [UCSC browser](http://genome.ucsc.edu/cgi-bin/hgTracks?db=mm10&lastVirtModeType=default&lastVirtModeExtraState=&virtModeType=default&virtMode=0&nonVirtPosition=&position=chr12%3A56694976%2D56714605&hgsid=582062667_nXqgR11oawk87Gfm5AUErti1GTRV) to extract the sequences. Go to the ``Table Browser`` and make sure the following is selected:

 * clade: mammal
 * genome: mouse
 * assembly: Dec 2011

Click on ``Add custom tracks``.

From the merged peak file, ``XXX.macs2_peaks.merged.bed``, filter the peaks so you have the ``1000`` most significant protein binding regions. Select the ``chr``,``start`` and ``end`` columns and copy/paste them in the ``Paste URLs or data box`` and ``submit``. Now click the ``go`` button, making sure ``view in table browser`` is selected. You will have the following:

  * group: Custom Tracks
  * track: User Track
  * table: ct_UserTrack_3545

Select:

 * output format: sequence
 * output file: CTCF_XXX.fa
 * file type returned: plain text

Click ``get output`` and select ``Mask repeats`` ``to N``, this will remove/mask repetitive elements what may dominate our motif list. Finally click on ``get sequence``. Save the file in your local computer. 

Meme-ChIP takes the first characters as the name of the sequence, which need to be unique. Unfortunately the first 30 characters of each sequence name is identical. Open the sequence file and remove everything from ``mm10`` to ``range=``. You can use the ``replace`` function from ``Word``. This will leave the peak positions as unique sequence names. 

Now, go back to Meme-ChIP and submit the sequences. As input motifs, select ``Eukaryote DNA`` and ``Vertebrates (in vivo and in silico)``. You can enter your email in case you want a notification and a link to the results. click on ``start search``. This may take a while so you can continue with the practical or have some coffee.

>Q. Did you find the CTCF motif? Was it among the first hits? What other motifs were found?

***

### Home: [Bioinformatics in Genomics](https://github.com/bcfgothenburg/VT18/wiki/Bioinformatics-in-Genomics)

### Previous: [ChIPseq VII: Functional analysis](https://github.com/bcfgothenburg/VT18/wiki/ChIPseq-VII:-Functional-analysis)

