### Course: VT18 Bioinformatics in Genomics (SC00027)
<hr>

Now we need to annotate our variants in terms of genomic context, aminoacid change and effect, previous mutation knowledge, etc. so we can evaluate and filter mutations that are irrelevant.

## Variant annotation (Annovar)

[ANNOVAR](http://annovar.openbioinformatics.org/en/latest/) is a tool that annotates genetic variants. The overall procedure is to create an input file from the ``vcf`` files:

```
convert2annovar.pl  -format vcf4 AS_1.raw.flag.vcf \
   -outfile AS_1.raw.flag.annovar
```

Then we annotate the positions with the use of several databases:

```
table_annovar.pl AS_1.raw.flag.annovar humandb \
   -buildver hg19 \
   -protocol dbsnp_137_gatk,knowngene,refGene,ljb2_all,phastConsElements46way,1000g2012apr_all,cosmic65 \
   -operation f,g,g,f,r,f,f \
   -outfile AS_1.gatk.raw.flag.table \
   --nastring - \
   --remove
```

>Q. What kind of information are we adding to our mutations? [Here](http://annovar.openbioinformatics.org/en/latest/user-guide/download/) you can find some information, would there be any other databases
we should be using?

Inspect ``AS_1.tsv``

Here are some useful values:

| Column         | Description                                                                              |
|----------------|------------------------------------------------------------------------------------------|
| DP             | Depth                                                                                    | 
| FS             | Fisher strand                                                                            |
| QD             | Quality by Depth                                                                         |
| MQ             | Mapping quality                                                                          |
| GT             | Genotype                                                                                 |
| AD             | Allele depth                                                                             |
| GQ             | Genotype quality                                                                         |
| MITO_LOC       | indicates if the protein is a mitochondrial protein                                      |
| SIFT           | D = damaging, T = tolerated                                                              |
| HDIV           | D = probably damaging, P = possibly damaging, B = benign                                 |
| HVAR           | D = probably damaging, P = possibly damaging, B = benign                                 |
| LRT            | D = deleterious, N = Neutral , U = Unknown                                               |
| MutationTaster | A=disease_causing_automatic, D=disease_causing, N=polymorphism, P=polymorphism_automatic |            
| phyloP100way   | the higher the value the more conserved is the aminoacid in other organisms              |

This is how you read the ``AAChange`` column:
	
	PGM1:NM_001172818:exon2:c.A316G:p.I106V,PGM1:NM_002633:exon2:c.A262G:p.I88V

	PGM1 -> Gene name
		NM_001172818 => Transcript ID_1
			exon2 => exon where the mutation is found
				c.A316G => in the DNA, at position 316 the reference base A is changed to an G
				p.I106V => in the protein, at positon 106 the reference aminoacid I is changed to a V
	PGM1 => Gene name
		NM_002633 => Transcript ID_2
			exon2 => exon where the mutation is found	
				A262G => in the DNA, at position 262 the reference base A is changed to a G
				p.I88V => in the protein, at position 88 the reference aminoacid I is changed to a V
	
## Variant filtering

With all this information, it is possible to narrow down the list of 
mutations to a handful of SNPs. Filter each sample (``AS_1.tsv`` and ``AS_2.tsv``)

>Q. Which are your candidate genes? What was your filtering strategy?

Once you have your list, visual inspection of your candidates helps 
in assessing them further. Have a look at your candidates in ``IGV``, 
you may want to load ``AS_2.gatk.raw.flag.vcf``, ``AS_ctrl.gatk.raw.flag.vcf``, ``AS_2.sort.mkdup.bam`` and ``AS_ctrl.sort.mkdup.bam``. 

>Q. Could you filter out some of your candidates with your visual inspection? Which are you final candidate genes? What was your filtering strategy?

### Well done! now you have the general workflow to identify disease causing mutations!

***
### Home: [Bioinformatics in Genomics](https://github.com/bcfgothenburg/VT18/wiki/Bioinformatics-in-Genomics)
### Previous: [Exome V: Variant calling](https://github.com/bcfgothenburg/VT18/wiki/Exome-V:-Variant-calling)
***
_Created by Marcela Dávila_