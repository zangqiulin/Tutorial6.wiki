
In this tutorial you will practice a taxonomic profiling example using [MetaPhlAn2](https://bitbucket.org/biobakery/metaphlan2/src/default/) and you will use [STAMP](http://kiwi.cs.dal.ca/Software/STAMP) to visualize the results. You can run MetaPhlAn on Proteus and download the output and import it in STAMP.

load module:  

`[proteus]$ module load python/2.7.13`  
`[Proteus]$ module load bowtie2/2.2.5`  

## Download data on Proteus:
`[Proteus]$ cp /mnt/HA/groups/rosenclassGrp/Students_SP19/metaphlan2_tutorial2.tgz ./`  
`[Proteus]$ tar xzvf metaphlan2_tutorial2.tgz`  
`[Proteus]$ cd metaphlan2_tutorial2/hmp_metagenomics`  

See what the metadata looks like:  

`[Proteus]$ less hmp_map.txt`  

Count how many samples are there:  

`[Proteus]$ wc -l hmp_map.txt`  


There is only one sample data in the **fastq** file to give you a taste of how MetaPhlAn works. You can click [here](https://www.dropbox.com/s/l87mmmjs0fr85ir/hmp_metagenomics.zip?dl=1) or run  

`wget https://www.dropbox.com/s/l87mmmjs0fr85ir/hmp_metagenomics.zip`

to download all the 30 fastq files.

## Run MetaPhlAn2:  

Run MetaPhlAn2 on a single sample:  

`[Proteus]$ cd ../metaphlan2`  
`[Proteus]$ export PATH=``pwd``:$PATH`  
`[Proteus]$ mkdir ../output`  
`[Proteus]$ metaphlan2.py ../hmp_metagenomics/fastq/SRS011152.fastq --input_type fastq > ../output/SRS011152.txt`  
`[Proteus]$ less ../output/SRS011152.txt`  

Merge the outputs:  
`[Proteus]$ ./utils/merge_metaphlan_tables.py ../hmp_metagenomics/metaphlan_precalculate/* > ../metaphlan_merged_all.txt`  
`[Proteus]$ less ../metaphlan_merged_all.txt`  

Turn txt file into spf file so we can import it into STAMP:  
`[Proteus]$ cd ..`  
`[Proteus]$ ./metaphlan2/microbiome_helper/metaphlan_to_stamp.pl ./metaphlan_merged_all.txt > metaphlan_merged_all.spf `  
`[Proteus]$ awk '!/t__/ { print }' ./metaphlan_merged_all.spf > metaphlan_merged_all.spf `  
`[Proteus]$ less metaphlan_merged_all.spf `  

Download the spf file:  
`$ curl -u <user_name> -O sftp://proteusa01.urcf.drexel.edu/~/metaphlan2_tutorial/metaphlan_merged_all.spf`  

Download the metadata:  
`$ curl -u <user_name> -O sftp://proteusa01.urcf.drexel.edu/~/metaphlan2_tutorial/hmp_metagenomics/hmp_map.txt`  

# Statistical Analysis of Metagenomic Profiles([STAMP](http://kiwi.cs.dal.ca/Software/STAMP))
## Install STAMP (Only support Python 2.7 and 3.3):

Install PyQt4:  

On Ubuntu  
`$ sudo apt-get install python-qt4`

Install STAMP:  

`$ pip install STAMP`  

## Start STAMP:   
`$ STAMP`  

Click 'File -> Load data...'. In the 'Profile file' column, select 'metaphlan_merged_all.spf'.  
In the 'Group metadata' column, select 'hmp_map.txt'.  
Change 'Profile level' to 'Species', you will see the PCA plots.  
Change 'Group field' on the right hand to 'body_site', see the PCA plots by body sites.  
You can hange 'PCA plot' selection to view bar plot, box plot etc.