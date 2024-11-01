Welcome to the population_structure wiki!

`conda install bioconda::plink2`
`plink2 --vcf random_50.vcf.gz --make-bed --chr-set 6 --allow-extra-chr --out A_alb`
`plink2 --bfile A_alb --pca --chr-set 6 --allow-extra-chr --out A_alb`
# 生成的文件导出到本地，用R进行可视化
plink.pca.r

`conda install bioconda::admixture`
# Generate the input file in plink format
plink --vcf /home/data/vcf/$FILE.vcf.gz --make-bed --out $FILE --allow-extra-chr

# ADMIXTURE does not accept chromosome names that are not human chromosomes. We will thus just exchange the first column by 0
awk '{$1="0";print $0}' $FILE.bim > $FILE.bim.tmp
mv $FILE.bim.tmp $FILE.bim




