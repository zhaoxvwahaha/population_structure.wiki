Welcome to the population_structure wiki!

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






