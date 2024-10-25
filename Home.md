Welcome to the population_structure wiki!

`wget https://snpeff.blob.core.windows.net/versions/snpEff_latest_core.zip` OR

`unzip snpEff_latest_core.zip`

-bash: unzip: command not found

`conda install -c conda-forge unzip`

`cd snpEff/`

`java -jar snpEff.jar databases | less`

-bash: java: command not found

`conda install -c conda-forge openjdk`

`java -version`
openjdk version "22.0.1-internal" 2024-04-16

`java -jar snpEff.jar databases | grep -i plasmodium >plasmodium.snpeff.list`

`wget https://datasetsnpeff.blob.core.windows.net/dataset/protocols.zip?sv=2019-10-10`  #空文件

`java -Xmx8g -jar snpEff.jar test.1KG.vcf >zhl.test.1KG.vcf`
java.lang.RuntimeException: Property: 'test.1KG.vcf.genome' not found in config file '/home/zhaohailong/snpEff/snpEff.config'

`java -jar snpEff.jar databases | grep -i aedes > aedes.ref.list`
`less -S aedes.ref.list`
`java -Xmx8g -jar /home/zhaohailong/snpEff/snpEff.jar -v -stats ex1.html Aedes_albopictus /home/zhaohailong/population_structure/filtered_random_20_samples.vcf.gz > ex1.ann.vcf
`

`conda deactivate`

`conda install bioconda::admixture`

`conda install bioconda::plink2`


