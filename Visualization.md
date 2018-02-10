### Course: VT18 Bioinformatics in Genomics (SC00027)
<hr>

**The aim of these exercises is to introduce you to the Integrative Genome Viewer (IGV) so you can visualize sequencing data.**

>Provide answers to questions that are marked with 'Q'.
   
Now let's visualize the alignment files!

## Integrative Genome Viewer - IGV

Open ``IGV`` in your local computer. [Here](http://software.broadinstitute.org/software/igv/UserGuide) you can find some documentation. 
    
Make sure ``hg19`` is loaded.

In the viewer go to ``File -> Load from file`` and choose ``Exome.bam`` file.

Zoom in to see the alignments.

By right clicking you will find different options. Try each one of these coloring schemes and explain them:

```
- Color alignment by: 
   - insert size
   - read strand
   - first-of-pair strand

- View as pairs
```
Browse the alignments

>Q. Are you able to identify any SNPs? How are deletions/insertions depicted?

As you have noted, you need to zoom in quite a bit in order to see 

any alignment/coverage. To overcome this, let's generate a coverage track. Go to ``Tools -> Run igvtools``, select ``count``. Then select ``Exome.bam`` and click ``Run``. This will create a ``tdf`` file, a pre-processed 
file for faster display.
 
Load ``Exome.bam.tdf`` once you have it. Now if you zoom out, you will be able to identify regions with coverage.

You can also ``right-click`` on the ``RefSeq Genes`` track, and select ``Expanded``. This will 
let you see the different splice variants.

>Q. Can you find splice variants that are not targeted? Are microRNAs or other non-coding RNAs targeted?

Now load ``RNAseq.bam`` and ``RNAseq.bam.tdf``

Adjust the height for the ``tdf`` tracks, this is useful when you want to compare the coverage of several samples. Select both tracks and right-click on one of them, then select ``Set data range`` and set a ``Max`` value. 

>Q. What differences do you see with the previous alignment?

>Q. Are there genes targeted in the exome data that are not expressed? What about expressed regions not covered by the exome data?

Now that you know the differences between DNA and RNA sequencing. Toggle the color of the alignment between ``read strand`` and ``first-of-pair strand`` and focus on ``Ctrl1.sort.bam``

>Q. How can you explain the different coloring?

You will be using IGV in the next sessions, so feel free to explore more!

 
***
### Home: [Bioinformatics in Genomics](https://github.com/bcfgothenburg/VT18/wiki/Bioinformatics-in-Genomics)

