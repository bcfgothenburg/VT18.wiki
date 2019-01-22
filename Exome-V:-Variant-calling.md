### Course: VT18 Bioinformatics in Genomics (SC00027)
<hr>

The Genome Analysis Toolkit or [GATK](https://software.broadinstitute.org/gatk/) is a software package developed to analyze 
next-generation resequencing data, focusing on variant discovery and genotyping. 
For the variant calling we will use the ``HaplotypeCaller``, which is an SNP/indel 
caller that uses a Bayesian genotype likelihood model to estimate simultaneously 
the most likely genotypes and allele frequency in a population of N samples:

```
java -Xmx16g -jar GenomeAnalysisTK.jar \
   -T HaplotypeCaller \
   -R genome_Hg19_mtrCRS.fa \
   -I AS_1.sort.mkdup.bam \
   -o AS_1.gatk.raw.vcf \
   --max_alternate_alleles 1
```

Inspect ``AS_1.gatk.raw.vcf``, get familiar with its information.

>Q. How do you differentiate between a homozygous mutations from an heterozygous one? 
How many SNPs do you 
have in each sample? Where can you find the coverage of each mutation? Are there any
insertions/deletions?

SNP-callers emit a number of false-positive mutations, as any prediction program. Some of these false-positives can be 
detected and rejected by various statistical tests. Filtering or flagging the variant calls 
in the ``vcf`` file is a useful step to detect such false-positives. For this we will use 
``Variant Filtration`` from ``GATK``:

```
java -Xmx16g -jar GenomeAnalysisTK.jar -T VariantFiltration \ 
   -R genome_Hg19_mtrCRS.fa \
   --variant  AS_1.gatk.raw.vcf \
   -o AS_1.gatk.raw.flag.vcf \
   --filterExpression "DP < 10.0" --filterName "LowDP" \
   --filterExpression "QD < 2.0" --filterName "QD" \
   --filterExpression "MQ < 40.0" --filterName "MQD" \
   --filterExpression "FS > 60.0" --filterName "FSsnp" \
   --filterExpression "FS > 200.0" --filterName "FSindel" -l OFF
```

Try to understand the filtering done above. You may find some info at the 
beginning of the ``vcf`` file.

Now, have a look at ``AS_1.gatk.raw.flag.vcf``.

>Q. How many variants have passed our filtering criteria?

Load ``AS_1.gatk.raw.flag.vcf`` in ``IGV``

>Q. How are the mutations distributed? Are they all in exons? 
How do you differentiate between heterozygous and homozygous mutations?
Some mutations are slightly faded, what does this mean?



***
### Next: [Exome VI: Variant annotation and filtering](https://github.com/bcfgothenburg/VT18/wiki/Exome-VI:-Variant-annotation-and-filtering)
### Previous: [Exome IV: Alignment visualization](https://github.com/bcfgothenburg/VT18/wiki/Exome-IV:-Alignment-visualization)
***
_Created by Marcela Dávila_