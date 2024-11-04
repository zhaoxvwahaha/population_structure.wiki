Welcome to the population_structure wiki
Workshop: population structure
# Backgroud information

The aim is to explore the genetic diversity and population structure of Plasmodium across various geographic regions through genomic analysis. Methods like principal components analysis (PCA) and clustering tools (e.g. admixture) help define and visualize the population structure of parasites. 
These techniques answer questions about how genetic diversity is organized within and across populations, providing insights into evolutionary relationships and potential adaptation to local environmental pressures.

## PCA
• A dimensionality reduction technique widely used in data analysis, machine learning, and statistics.
• It’s a powerful tool for visualizing and simplifying high-dimensional data while preserving essential information.
• PCA achieves this by transforming the original data into a new coordinate system where the axes are called principal components，with each axis eing independent of the next (i.e. there should be no correlation between them).

<img width="734" alt="image" src="https://github.com/user-attachments/assets/f8819985-05f1-4ffd-9597-8a0d6fcc825f">
<img width="253" alt="image" src="https://github.com/user-attachments/assets/18284e98-65ed-49fd-9bc3-a2da9314258e">
<img width="227" alt="image" src="https://github.com/user-attachments/assets/5d37d008-c835-41f9-9a6a-1724c58e5d3c">
![image](https://github.com/user-attachments/assets/8e20f8bc-67f9-43d7-ac4f-e9f918d7d50c)


PCA is typically simple to apply and relatively easy to interpret.
In the context of genetic data, PCA summarizes the major axes of variation in allele frequencies and then produces the coordinates of individuals along these axes.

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
Learn how to implement PCA of population structure from a VCF file

## Admixture

## Fst
How to estimate Fst from a VCF file

# Softwares and Databases

# Steps

## PCA

### Install xx

### Running xx

### Output

## Admixture

### Install xx

### Running xx
（1）Generating the input file
It's very easy to generate the input file from a VCF containing such SNPs
# Generate the input file in plink format.
```bash

```
（2）Running Admixture
The basic syntax is dead-easy: 
admixture $INPUT.bed $K
Here $K is a number indicating the number of clusters you want to infer.

```bash
```
（3）How do we know what number of clusters K to use? 
We should run several numbers of clusters, e.g. all numbers between K=3 and K=12 for a start. Then, admixture has a built-in method to evaluate a “cross-validation error” for each K. Computing this “cross-validation error” requires simply to give the flag --cv right after the call to admixture. 

it produces two files with endings .$K.Q and .$K.P. 
If things run successfully, you should now have a .Q and a .P file in your output directory for every K that you ran.
```bash
```
（4）Visulize
```bash
```

### Output

## Fst

### Install xx

### Running xx
<img width="814" alt="image" src="https://github.com/user-attachments/assets/b5ae33ea-b416-4df9-a84d-e7f55d35f0ef">


### Output 
Genetic divergence between populations may also vary along a genome，We are interested in loci with high value of Fst because they can be indicative of population-specific genetics features, as the result of genetic drift of natural selection
<img width="604" alt="image" src="https://github.com/user-attachments/assets/a2bd3cb2-ddaa-4f32-bd2d-ded706357d30">

Create a plot of the results by R code, offering an at-a-glance overview of the chromosome's status. 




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






