# Files needed to run GEMMA:

## Genotypes 
Genotype data on 75 Hutterite individuals from Ober Lab
For the initial mapping we are just using the affy-combined genotype data. The positions are with respect to build 37/hg19.

William pulled data using the following PLINK command:

7 arguments: --bfile /var/local/home/wws/lib/affymetrix/plink_format/hutt.3chipoverlap.clean --keep findivs.txt --make-bed --out out
Hostname: o-leut
Working directory: /var/local/home/wws/OUT__affymetrix
Start time: Tue Mar  3 17:05:25 2015

Random number seed: 1425423925
48344 MB RAM detected; reserving 24172 MB for main workspace.
271486 variants loaded from .bim file.
1415 people (648 males, 767 females) loaded from .fam.
--keep: 75 people remaining.
Using 1 thread (no multithreaded calculations invoked).
Before main variant filters, 0 founders and 75 nonfounders present.
Calculating allele frequencies... done.
Total genotyping rate in remaining samples is 0.990366.
271486 variants and 75 people pass filters and QC.
Note: No phenotypes present.
--make-bed to out.bed + out.bim + out.fam ... done.


With PLINK remove the two individuals for which we did not make iPSCs (FindivsToRemove.txt)
108021 and 111581

Options in effect:
	--bfile genotypes/GENODATA/out
	--remove Findivs to remove.txt
	--out 73Indivs
	--make-bed

Reading map (extended format) from [ genotypes/GENODATA/out.bim ] 
271486 markers to be included from [ genotypes/GENODATA/out.bim ]
Reading pedigree information from [ genotypes/GENODATA/out.fam ] 
75 individuals read from [ genotypes/GENODATA/out.fam ] 
0 individuals with nonmissing phenotypes
Assuming a disease phenotype (1=unaff, 2=aff, 0=miss)
Missing phenotype value is also -9
0 cases, 0 controls and 75 missing
37 males, 38 females, and 0 of unspecified sex
Reading genotype bitfile from [ genotypes/GENODATA/out.bed ] 
Detected that binary PED file is v1.00 SNP-major mode
Reading individuals to remove [ Findivs to remove.txt ] ... 2 read
2 individuals removed with --remove option
Before frequency and genotyping pruning, there are 271486 SNPs
0 founders and 73 non-founders found
271486 SNPs with no founder genotypes observed
Warning, MAF set to 0 for these SNPs (see --nonfounders)
Writing list of these SNPs to [ 73Indivs.nof ]
Total genotyping rate in remaining individuals is 0.99017
0 SNPs failed missingness test ( GENO > 1 )
0 SNPs failed frequency test ( MAF < 0 )
After frequency and genotyping pruning, there are 271486 SNPs
After filtering, 0 cases, 0 controls and 73 missing
After filtering, 35 males, 38 females, and 0 of unspecified sex
Writing pedigree information to [ 73Indivs.fam ] 
Writing map (extended format) information to [ 73Indivs.bim ] 
Writing genotype bitfile to [ 73Indivs.bed ] 
Using (default) SNP-major mode


## Phenotypes
To add in expression phenotypes add them as column 6 and beyond to the 73Indivs.fam file
Using excel copy columns from OriginGeneExpression_Normalized_GEMMA into columns 6 and beyond

## Covariates
GEMMA automatically uses sex as a covariate (column 5 in the fam file)
To add batch and pluriscore I created a separate covariate file Covars_forGEMMA.txt
Remove the column with sex and add the first column with an intercept -_** following the GEMMA example I used 1 as the intercept**_