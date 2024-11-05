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
• PCA achieves this by transforming the original data into a new coordinate system where the axes are called principal components，with each axis eing independent of the next (i.e. there should be no correlation between them).

<img width="734" alt="image" src="https://github.com/user-attachments/assets/f8819985-05f1-4ffd-9597-8a0d6fcc825f">
<img width="253" alt="image" src="https://github.com/user-attachments/assets/18284e98-65ed-49fd-9bc3-a2da9314258e">
<img width="227" alt="image" src="https://github.com/user-attachments/assets/5d37d008-c835-41f9-9a6a-1724c58e5d3c">

In the context of genetic data, PCA summarizes the major axes of variation in allele frequencies and then produces the coordinates of individuals along these axes.
Now that we have a fully filtered VCF, we can start do some cool analyses with it. First of all we will investigate population structure using principal components analysis. Examining population structure can give us a great deal of insight into the history and origin of populations. Model-free methods for examining population structure and ancestry, such as principal components analysis are extremely popular in population genomic research. This is because it is typically simple to apply and relatively easy to interpret.

## Admixture
An admixture model reveal how genetic material moves between populations, often correlating with geographic proximity. 
ADMIXTURE is a clustering software with the aim to infer populations and individual ancestries
Admixture is a very useful and popular tool to analyse SNP data. It performs an unsupervised clustering of large numbers of samples and allows each individual to be a mixture of clusters.
![image](https://github.com/user-attachments/assets/d70917c4-bbac-4232-8181-3baa37035616)
Genetic admixture occurs when previously isolated populations interbreed resulting in a population that is descended from multiple sources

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
<img width="728" alt="image" src="https://github.com/user-attachments/assets/248fb067-01ef-4b26-9ef6-4f00008656a3">


（2）Generating eigenvalues
Using the files plink generated, we can now generate the eigenvalues
```bash
plink2 --bfile A_alb --pca --chr-set 6 --allow-extra-chr --out A_alb
```
Here the –bfile means use a bed file and fam,ped and bim files with the prefix file. The chr-set and no-xy we also have to use here. The –pca part of the command means generate eigenvalues
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/9a93ceda-4fa9-417c-9ee9-47f49e1e65d3">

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
* <img width="537" alt="image" src="https://github.com/user-attachments/assets/bcf20f29-ddbf-4de4-a0d8-f5368f778584">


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
library(ggplot2)
eigenvec <- read.table("/Users/zhaohailong/Desktop/A_alb.eigenvec", header = F)
colnames(eigenvec) <- c("FID", "IID", paste0("PC", 1:(ncol(eigenvec) - 2)))
# Assign FID based on conditions
eigenvec$FID <- ifelse(eigenvec$IID == "M19SYYW1343", "A",
                       ifelse(eigenvec$IID == "21HNDZ8YW1003", "B", "C"))
eigenval <- scan("/Users/zhaohailong/Desktop/A_alb.eigenval")
variance_explained <- eigenval / sum(eigenval) * 100
variance_labels <- paste0("PC", 1:2, " (", round(variance_explained[1:2], 2), "%)")
# Plot PC1 vs PC2
ggplot(eigenvec, aes(x = PC1, y = PC2)) +
  geom_point(aes(color = as.factor(FID))) +  # Optional: color points by FID
  labs(x = variance_labels[1], y = variance_labels[2]) +
  ggtitle("PCA Plot of mosquito/parasite Samples") +
  theme_minimal() +
  theme(legend.title = element_blank())
```
<img width="510" alt="image" src="https://github.com/user-attachments/assets/26b1539d-3031-4d66-8145-316d85f2a3e9">


## Admixture

### Install xx

### Running xx
（1）Generating the input file
It's very easy to generate the input file from a VCF containing such SNPs

Generate the input file in plink format, that we have already used for PCA

plink --vcf /home/data/vcf/$FILE.vcf.gz --make-bed --out $FILE --allow-extra-chr
**# ADMIXTURE does not accept chromosome names that are not human chromosomes. 
```bash
admixture --cv A_alb.bed 3 >admixture.log3.out
```
<img width="525" alt="image" src="https://github.com/user-attachments/assets/1bb01ca6-d032-4fe2-8439-01c77d49d77f">

We will thus just exchange the first column by 0**

```bash
awk '{$1="0";print $0}' A_alb.bim > A_alb.bim.tmp
head A_alb.bim.tmp
mv A_alb.bim.tmp A_alb.bim
```
<img width="516" alt="image" src="https://github.com/user-attachments/assets/1a031ec3-19be-4ed8-88fa-60dbbcfd6edc">

（2）Running Admixture

The basic syntax is dead-easy: 
admixture --cv $INPUT.bed $K >log2.out
Here $K is a number indicating the number of clusters you want to infer.
it produces two files with endings .$K.Q and .$K.P.
.Q which contains cluster assignments for each individual and .P which contains for each SNP the population allele frequencies.
```bash
```
<img width="658" alt="image" src="https://github.com/user-attachments/assets/400bc319-f23b-4426-8974-f36ec84302bb">
<img width="447" alt="image" src="https://github.com/user-attachments/assets/44cd0464-bee8-4d4f-baed-d61d975aec97">

（3）How do we know what number of clusters K to use? 
We should run several numbers of clusters, e.g. all numbers between K=3 and K=12 for a start. Then, admixture has a built-in method to evaluate a “cross-validation error” for each K. Computing this “cross-validation error” requires simply to give the flag --cv right after the call to admixture.
Let’s now run it in a for loop with K=3 to K=5 and direct the output into log files 
```bash
for i in {3..5}
 do
 admixture --cv $FILE.bed $i > log${i}.out
done
```
If things run successfully, you should now have a .Q and a .P file in your output directory for every K that you ran.
<img width="572" alt="image" src="https://github.com/user-attachments/assets/76265b11-00bd-4119-9dc2-b92cf022e83d">

To identify the best value of k clusters which is the value with lowest cross-validation error, we need to collect the cv errors. Below are three different ways to extract the number of K and the CV error for each corresponding K. Like we said at the start of the course, there are many ways to achieve the same thing in bioinformatics!
```bash
awk '/CV/ {print $3,$4}' *out | cut -c 4,7-20 > $FILE.cv.error
grep "CV" *out | awk '{print $3,$4}' | sed -e 's/(//;s/)//;s/://;s/K=//'  > $FILE.cv.error
grep "CV" *out | awk '{print $3,$4}' | cut -c 4,7-20 > $FILE.cv.error
```
<img width="851" alt="image" src="https://github.com/user-attachments/assets/6d999ec0-9eb4-4bd6-8270-741a23f1c93e">

（4）Visulize output in R
Here is the code for making the typical ADMIXTURE-barplot for K=3:
```bash
# Load data
Q_data <- read.table("/Users/zhaohailong/Desktop/admixture.Aedes_albopictus_output.3.Q", header = FALSE)
# Rename columns to represent clusters
colnames(Q_data) <- c("Cluster1", "Cluster2", "Cluster3")
# Add an individual identifier
Q_data$Individual <- 1:nrow(Q_data)
# Reshape data for ggplot2
Q_data_long <- melt(Q_data, id.vars = "Individual", variable.name = "Cluster", value.name = "Proportion")
# Create bar plot，by default, the bar plot in the code above will display individuals in the order they appear in the .Q file. 
ggplot(Q_data_long, aes(x = factor(Individual), y = Proportion, fill = Cluster)) +
  geom_bar(stat = "identity",width = 1) +
  labs(x = "Individuals", y = "Ancestry Proportion", title = "Admixture Plot (K=3)") +
  theme_minimal() +
  theme(axis.text.x = element_blank(),  # Remove x-axis labels for clarity
        axis.ticks.x = element_blank())
```
<img width="770" alt="image" src="https://github.com/user-attachments/assets/d84c8369-3952-4b26-b2d4-8a7b906678c1">

```bash
# Perform hierarchical clustering based on ancestry proportions
distance_matrix <- dist(Q_data[, 1:3])  # Only use Cluster columns for clustering
cluster_order <- hclust(distance_matrix)$order
Q_data <- Q_data[cluster_order, ]
Q_data$Individual <- factor(Q_data$Individual, levels = Q_data$Individual)
Q_data_long <- melt(Q_data, id.vars = "Individual", variable.name = "Cluster", value.name = "Proportion")
# Plot with clustering-based order
ggplot(Q_data_long, aes(x = Individual, y = Proportion, fill = Cluster)) +
  geom_bar(stat = "identity", width = 1) +
  labs(x = "Individuals", y = "Ancestry Proportion", title = "Admixture Plot (Clustered Order)") +
  theme_minimal() +
  theme(axis.text.x = element_blank(), axis.ticks.x = element_blank())
```
<img width="773" alt="image" src="https://github.com/user-attachments/assets/bc56aa1f-34a4-4436-a4a2-873ed968cfa6">

```bash
# Randomly assign each individual to one of five regions
regions <- c("Region1", "Region2", "Region3", "Region4", "Region5")
Q_data$Region <- sample(regions, nrow(Q_data), replace = TRUE)
# Reorder data by Region for grouping in the plot
Q_data <- Q_data[order(Q_data$Region), ]
Q_data$Individual <- factor(Q_data$Individual, levels = Q_data$Individual)
# Reshape data for plotting
Q_data_long <- melt(Q_data, id.vars = c("Individual", "Region"), variable.name = "Cluster", value.name = "Proportion")
# Plot the barplot grouped by Region
ggplot(Q_data_long, aes(x = Individual, y = Proportion, fill = Cluster)) +
  geom_bar(stat = "identity", position = "stack", width = 1) +  # Set width to 1
  facet_grid(~ Region, scales = "free_x", space = "free_x") +
  labs(x = "Individuals", y = "Ancestry Proportion", title = "Admixture Plot by Region") +
  theme_minimal() +
  theme(axis.text.x = element_blank(), 
        axis.ticks.x = element_blank(),
        strip.text = element_text(size = 10))
```
<img width="774" alt="image" src="https://github.com/user-attachments/assets/111ccbc7-f95a-4610-88eb-a0665cdb3f6e">

# Change different color
```bash
library(RColorBrewer)
ggplot(Q_data_long, aes(x = Individual, y = Proportion, fill = Cluster)) +
  geom_bar(stat = "identity",position="stack", width = 1, alpha = 0.8) + #alpha is ratio of transparency
  facet_grid(~ Region, scales = "free_x", space = "free_x") +
  scale_fill_brewer(palette = "Set3") +  # use the Set 3 color schemes of RColorBrewer
  #OR# scale_fill_manual(values = c("#FF6B6B", "#4ECDC4", "#556270")) +  # assign color by yourself
  labs(x = "Individuals", y = "Ancestry Proportion", title = "Admixture Plot (K=3)") +
  theme_minimal() +
  theme(axis.text.x = element_blank(),
        axis.ticks.x = element_blank())
```
<img width="772" alt="image" src="https://github.com/user-attachments/assets/78b2a469-5b51-42d7-b0a4-c44fa0d6475c">

### Output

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

Here is the bash script that uses bcftools and shuf to randomly split the samples from a VCF file into two groups for Fst calculation without worrying about equal division.

```bash
# Step 1: Extract the sample list from the VCF file
bcftools query -l my.vcf > all_samples.txt
conda install bcftools
bcftools: error while loading shared libraries: libgsl.so.25: cannot open shared object file: No such file or directory
Solution : Use Conda to Install GSL and bcftools
You can install both bcftools and its dependencies in an isolated environment.
conda create -n bcf -c bioconda -c conda-forge bcftools
conda activate bcf

# Step 2: Shuffle the sample list randomly
shuf all_samples.txt -o shuffled_samples.txt

# Step 3: Split the shuffled sample list into two files
# The `split` command will divide the shuffled file into two parts (approximately equal)
split -n l/2 shuffled_samples.txt population_list

```
<img width="727" alt="image" src="https://github.com/user-attachments/assets/96857e20-088a-450e-bc90-e095f87f48e1">

Explanation
Extract sample list: The command bcftools query -l my.vcf > all_samples.txt extracts all sample names from the VCF file (my.vcf) and saves them to all_samples.txt. This file contains a list of all samples in the VCF.

Shuffle sample list: The command shuf all_samples.txt -o shuffled_samples.txt randomly shuffles the sample list from all_samples.txt and outputs the result to shuffled_samples.txt. This step ensures the samples are randomly ordered before splitting.

Split into two files: The command split -n l/2 shuffled_samples.txt population_list divides the shuffled sample list into two files, named population_lista and population_listb (by default). This split command will approximate an even split but doesn’t enforce exact equality in sample count. For odd-numbered sample lists, one file may have one more sample than the other.

Now, you can use these two files (population_lista and population_listb) as input for vcftools to calculate Fst values between the two randomly generated groups.

**Example Fst Calculation Command**
vcftools --gzvcf random_50.vcf.gz --weir-fst-pop population_listaa --weir-fst-pop population_listab --out popa_vs_popb_FST

<img width="664" alt="image" src="https://github.com/user-attachments/assets/bf17ac8e-5b64-47be-97af-9342a9b0aa2a">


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






