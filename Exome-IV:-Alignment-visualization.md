### Course: VT18 Bioinformatics in Genomics (SC00027)
<hr>

Now let's visualize the alignment files!

## Integrative Genome Viewer - IGV

Open ``IGV`` in your local computer. [Here](http://software.broadinstitute.org/software/igv/UserGuide) you can find some documentation. 
    
Make sure ``hg19`` is loaded.

In the viewer go to ``File -> Load from file`` and choose ``AS_1.sort.mkdup.bam`` file.

Zoom in to see the alignments.

By right clicking you will find different options. Try the following and understand
what the different coloring means:

```
- Color alignment by: 
   - insert size
   - read strand
   - first-of-pair strand

- View as pairs
```

>Q. Are you able to identify any SNPs? How are deletions/insertions depicted?

As you have noted, you need to zoom in quite a bit in order to see any alignment/coverage. To 
overcome this, let's generate a coverage track. Go to ``Tools -> Run igvtools``, select ``count``.
Then select ``AS_1.sort.mkdup.bam`` and click ``Run``. This will create a ``tdf`` file, a pre-processed 
file for faster display.
 
Load ``AS_1.sort.mkdup.bam.tdf`` once you have it. Now if you zoom out, you will be able to identify regions with coverage.

You can also ``right-click`` on the ``RefSeq Genes`` track, and select ``Expanded``. This will 
let you see the different splice variants.

>Q. Can you find splice variants that are not targeted? Are microRNAs or other non-coding
RNAs targeted?

Load ``AS_2.sort.mkdup.bam.tdf`` and ``AS_ctrl.sort.mkdup.bam.tdf``

>Q. Are the 3 samples covering the same regions? Do they have the same coverage?

***
### Next: [Exome V: Variant calling](https://github.com/bcfgothenburg/VT18/wiki/Exome-V:-Variant-calling)
### Previous: [Exome III: Mapping to a reference genome](https://github.com/bcfgothenburg/VT18/wiki/Exome-III:-Mapping-to-a-reference-genome)
