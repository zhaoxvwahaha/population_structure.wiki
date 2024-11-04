Welcome to the population_structure wiki
Workshop: population structure
# Backgroud information

The aim is to explore the genetic diversity and population structure of Plasmodium across various geographic regions through genomic analysis. 
We will explore different ways of assessing population structure (differentiation). You can think of population structure as identifying clusters or groups of more closely related individuals resulting from reduced gene flow among these groups. 
Populations can be studied to determine if they are structured by using, for example, principal components analysis (PCA)， clustering tools (e.g. admixture) or phylogenetic trees，population differentiation summary statistics (e.g. Fst). 
These techniques answer questions about how genetic diversity is organized within and across populations, providing insights into evolutionary relationships and potential adaptation to local environmental pressures.

## PCA
• A dimensionality reduction technique widely used in data analysis, machine learning, and statistics.
• It’s a powerful tool for visualizing and simplifying high-dimensional data while preserving essential information.
• PCA achieves this by transforming the original data into a new coordinate system where the axes are called principal components，with each axis eing independent of the next (i.e. there should be no correlation between them).

<img width="734" alt="image" src="https://github.com/user-attachments/assets/f8819985-05f1-4ffd-9597-8a0d6fcc825f">
<img width="253" alt="image" src="https://github.com/user-attachments/assets/18284e98-65ed-49fd-9bc3-a2da9314258e">
<img width="227" alt="image" src="https://github.com/user-attachments/assets/5d37d008-c835-41f9-9a6a-1724c58e5d3c">
![image](https://github.com/user-attachments/assets/8e20f8bc-67f9-43d7-ac4f-e9f918d7d50c)

In the context of genetic data, PCA summarizes the major axes of variation in allele frequencies and then produces the coordinates of individuals along these axes.
Now that we have a fully filtered VCF, we can start do some cool analyses with it. First of all we will investigate population structure using principal components analysis. Examining population structure can give us a great deal of insight into the history and origin of populations. Model-free methods for examining population structure and ancestry, such as principal components analysis are extremely popular in population genomic research. This is because it is typically simple to apply and relatively easy to interpret.

## Admixture
An admixture model reveal how genetic material moves between populations, often correlating with geographic proximity. 
ADMIXTURE is a clustering software with the aim to infer populations and individual ancestries
Admixture is a very useful and popular tool to analyse SNP data. It performs an unsupervised clustering of large numbers of samples and allows each individual to be a mixture of clusters.
![image](https://github.com/user-attachments/assets/d70917c4-bbac-4232-8181-3baa37035616)
Genetic admixture occurs when previously isolated populations interbreed resulting in a population that is descended from multiple sources

## Fst
Understand the population genomic parameters Fst
some Genes exhibited high differentiation between populations, indicative of adaptive changes. Detected through fixation index (FST) values and selection metrics across populations, highlighting the role of environmental pressures in shaping genetic diversity.
A measure of population differentiation due to genetic structure. Fst can be interpreted as measuring how much closer two individuals from the same subpopulation are, compared to the total population.
Fst ranges from 0 to 1
Populations that share many SNPs and have similar allele frequencies have low Fst (close to 0)
Populations with many SNP differences between them will have high Fst (close to 1)
<img width="343" alt="image" src="https://github.com/user-attachments/assets/c0076acc-20f9-459c-9549-e4253d9d1648">

# Objectives

## PCA
Learn how to implement PCA of population structure from a VCF file by **PLINK**
Learn how to write R code to visulize PCA output

## Admixture

## Fst
How to estimate Fst from a VCF file
In this session, we are going to explore how Africans and Americans differ in allele frequencies along chromosome 15. 
We will learn how to calculate Fst between two populations using vcftools, how to visualize these differences, and how to look for the genomic annotations at the highly diverging loci.



# Softwares and Databases

# Steps

## PCA

### Install xx

### Running xx
（1）Preparing files in plink
The first thing we need to do is made a bed file and the associated plink format files using the following command in plink

```bash
plink2 --vcf random_50.vcf.gz --make-bed --chr-set 6 --allow-extra-chr --out A_alb
```
这个运行要至少50个样本，或者xxx
Instead of file.vcf, we will be using the vcf file we have prepared, which contains the SNP calls from multiple individuals. The make bed command means that the vcf file information will be used to create a bed file and plink specific files it needs to perform other functions. This software was based originally on human data, and so it expects a X/Y chromosome and 23 chromosomes. However if we are using a non human chromosome set, like Leishmania in this case, which has 36 chromosomes, we need to specify this. We can also specify the number of sex chromosomes, which is none in leishmania, and we specify with no-xy

You should now have files with a suffix bed,fam,ped and bim. If we used a file called file.vcf file would be the prefix

（2）Generating eigenvalues
Using the files plink generated, we can now generate the eigenvalues
```bash
plink2 --bfile A_alb --pca --chr-set 6 --allow-extra-chr --out A_alb
```
Here the –bfile means use a bed file and fam,ped and bim files with the prefix file. The chr-set and no-xy we also have to use here. The –pca part of the command means generate eigenvalues

### Output
You will notice that following this command we have two new output files, they will be file.eigenvec and file.eigenval. The eigenval tells you in order of each PC ( so PC1,PC2….) the percentage each eigenvalue contributes to the variance. The eigenvec contains the coordinates for each sample. This file has no headers, and is tab seperated and contains the sample name in columns one and two, and then subsequently the eigenvals for each PC.

These values can then be outputted and used to generate a plot in R



This analysis allows us to calculate principle components (PCs) that explain the differences between individuals in genetic data. The naming of each of these components is based on the percentage of variation in the data they explain, with PC1 being the most explanatory PC of the data. For instance if PC1 explains 61%, this means that all of the other PCs most account for 39% of the variance observed in the data. PC2 will have the next largest contribution to the genetic variance, for example PC2 may contribute 20%. The overall variance should add up to 100% and so it PC1 and PC2 explain 81% of the variance, the remaining PCs will explain the maining 19%.

* civ_eth.eigenval - the eigenvalues from our analysis

* civ_eth.eigenvec- the eigenvectors from our analysis

* plink binary output

* civ_eth.bed - the civ_eth bed file - this is a binary file necessary for admixture analysis. It is essentially the genotypes of the pruned dataset recoded as 1s and 0s.

* civ_eth.bim - a map file (i.e. information file) of the variants contained in the bed file.

* civ_eth.fam - a map file for the individuals contained in the bed file.

### Plotting the PCA output
Next we turn to R to plot the analysis we have produced!

Setting up the R environment First load the tidyverse package and ensure you have moved the plink output into the working directory you are operating in. You may want to set up an RStudio Project to manage this analysis. See here for a guide on how to do this.
```bash
```
Now that we have done our housekeeping, we have everything in place to actually visualize the data properly. First we will plot the eigenvalues. It is quite straightforward to translate these into percentage variance explained (although note, you could just plot these raw if you wished).
```bash
```
Cumulatively, they explain 100% of the variance but PC1, PC2 and possible PC3 together explain about 30% of the variance. We could calculate this with the cumsum function, like so:
```bash
```
Next we move on to actually plotting our PCA. Given the work we did earlier to get our data into shape, this doesn’t take much effort at all.
```bash
```

## Admixture

### Install xx

### Running xx
（1）Generating the input file
It's very easy to generate the input file from a VCF containing such SNPs
# Generate the input file in plink format, that we have already used for PCA

plink --vcf /home/data/vcf/$FILE.vcf.gz --make-bed --out $FILE --allow-extra-chr
# ADMIXTURE does not accept chromosome names that are not human chromosomes. We will thus just exchange the first column by 0
awk '{$1="0";print $0}' $FILE.bim > $FILE.bim.tmp
mv $FILE.bim.tmp $FILE.bim

```bash

```
（2）Running Admixture

The basic syntax is dead-easy: 
admixture --cv $INPUT.bed $K >log2.out
Here $K is a number indicating the number of clusters you want to infer.
it produces two files with endings .$K.Q and .$K.P.
.Q which contains cluster assignments for each individual and .P which contains for each SNP the population allele frequencies.
```bash
```
（3）How do we know what number of clusters K to use? 
We should run several numbers of clusters, e.g. all numbers between K=3 and K=12 for a start. Then, admixture has a built-in method to evaluate a “cross-validation error” for each K. Computing this “cross-validation error” requires simply to give the flag --cv right after the call to admixture.
Let’s now run it in a for loop with K=3 to K=5 and direct the output into log files 
```bash
for i in {3..5}
 do
 admixture --cv $FILE.bed $i > log${i}.out
done
```
If things run successfully, you should now have a .Q and a .P file in your output directory for every K that you ran.
To identify the best value of k clusters which is the value with lowest cross-validation error, we need to collect the cv errors. Below are three different ways to extract the number of K and the CV error for each corresponding K. Like we said at the start of the course, there are many ways to achieve the same thing in bioinformatics!
```bash
awk '/CV/ {print $3,$4}' *out | cut -c 4,7-20 > $FILE.cv.error
grep "CV" *out | awk '{print $3,$4}' | sed -e 's/(//;s/)//;s/://;s/K=//'  > $FILE.cv.error
grep "CV" *out | awk '{print $3,$4}' | cut -c 4,7-20 > $FILE.cv.error
done
```

（4）Visulize output in R
Here is the code for making the typical ADMIXTURE-barplot for K=6:
```bash
```

### Output
![image](https://github.com/user-attachments/assets/203ff3a0-61b5-41f4-8b1d-5398e72b6d98)


## Fst

### Install xx
vcftools

### Running xx
Assessing genetic diversity almost always starts with an analysis of a parameter such as FST. We will use the data set named CIV_ETH.vcf.gz containing xx individuals from region 1 and 2 from xxx. 
Fst is a statistical measure that tells us how different are two populations at the genetic level. It can be calculated for a single site, over a window (average across sites in the window), or across the entire genome
<img width="814" alt="image" src="https://github.com/user-attachments/assets/b5ae33ea-b416-4df9-a84d-e7f55d35f0ef">
```bash
vcftools --gzvcf /home/genomics/workshop_materials/population_genomics/chr15.pan.fa.a2fb268.4030258.6a1ecc2.smooth.reliable.vcf.gz \
    --weir-fst-pop ../../metadata/afr.onlyid\
    --weir-fst-pop ../../metadata/amr.onlyid \
    --fst-window-size 10000 \
    --out afr-amr.w10k 

## --weir-fst-pop specify a file that contain lists of individuals (one per line) that are members of a population. 
## The function will work with multiple populations if multiple --weir-fst-pop arguments are used.

## --fst-window-size indicate the size of the window in base pairs.

## --out afr-amr.w10k  give a meaningful name to the output, I choose the population pair 'afr-amr', 'w' for windows, '10k' window size. 
## It could be called 'banana', it won't matter.
```

### Output 
Genetic divergence between populations may also vary along a genome，We are interested in loci with high value of Fst because they can be indicative of population-specific genetics features, as the result of genetic drift of natural selection
<img width="604" alt="image" src="https://github.com/user-attachments/assets/a2bd3cb2-ddaa-4f32-bd2d-ded706357d30">

This will produce：
afr-amr.w10k.log
afr-amr.w10k.windowed.weir.fst

cat afr-amr.w10k.windowed.weir.fst | column -t | less -S 
## the column -t indent the columns to improve readability

you should see this：
<img width="483" alt="image" src="https://github.com/user-attachments/assets/1978fd7a-d9a3-43c0-9cdf-7021ad312a7e">
The first line of the files says that: In the first 10kb from 20001 to 30000 there are 212 variants and the weighted avearge Fst is 0.3

The FST is calculated using the following formula:
F_ST = (Σ_i (H_e_i - H_o_i) / H_e_i) / (Σ_i S_i / (n_i*(n_i - 1))) where i represents each population, H_e_i is the expected heterozygosity, H_o_i is the observed heterozygosity, S_i is the number of polymorphic sites, n_i is the number of individuals in the population, and the summation is over all populations.

The Weighted FST is then computed by multiplying the unweighted FST by the harmonic mean of the number of individuals in each population:
F_ST_W = F_ST * (n_1 * n_2 * ... * n_k) / (Σ_i n_i) where k is the number of populations, and n_i is the number of individuals in population i.

（1）Fst along the chromosome
Create a plot of the results by R code, offering an at-a-glance overview of the chromosome's status. 

<img width="514" alt="image" src="https://github.com/user-attachments/assets/74a4d8ea-e6ac-4c59-b886-4927f71ce12f">

（2）Look up for highly differentiated regions
We are interested in loci with high value of Fst because they can be indicative of population-specific genetics features, as the result of genetic drift of natural selection. Filter the files with the Fsts for WEIGHTED_FST and/or MEAN_FST greather than a threshold you like. We can use awk, a powerful programming language and command-line tool used in Unix and Unix-like systems for processing and analyzing text files, particularly useful for manipulating data, generating reports, and performing complex pattern matching.

Looking at previous plot it would be interesting to filter for WEIGHTED_FST> 0.4 or MEAN_FST>0.2:

```bash
awk 'NR==1 || $5 > 0.4' afr-amr.w10k.windowed.weir.fst > highWeightedFst.list

## NR==1 retain the header   
## $5 >0.4 filters the fifth column, i.e. the WEIGHTED_FST, for values greather than 0.4 

awk 'NR==1 || $6 > 0.2' afr-amr.w10k.windowed.weir.fst > highMeanFst.list 
```

```bash
conda install bioconda::plink2
```

```bash
plink2 --vcf random_50.vcf.gz --make-bed --chr-set 6 --allow-extra-chr --out A_alb
```

```bash
plink2 --bfile A_alb --pca --chr-set 6 --allow-extra-chr --out A_alb
```

生成的文件导出到本地，用R进行可视化

plink.pca.r

```bash
xxx
```

```bash
conda install bioconda::admixture
```

# Generate the input file in plink format

```bash
plink --vcf /home/data/vcf/$FILE.vcf.gz --make-bed --out $FILE --allow-extra-chr
```

# ADMIXTURE does not accept chromosome names that are not human chromosomes. We will thus just exchange the first column by 0

```bash
awk '{$1="0";print $0}' $FILE.bim > $FILE.bim.tmp
mv $FILE.bim.tmp $FILE.bim
```

```bash
admixture --cv A_alb.bed 3 > admix.log3.out
```

```bash
admixture --cv A_alb.bed 3 > admix.log3.out
```

```bash
for i in {4..6}; 
do admixture --cv A_alb.bed $i >admix.log${i}.out;
done
```


# admixture.R

```bash
xxx
```






