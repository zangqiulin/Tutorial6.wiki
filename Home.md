
In this tutorial you will practice a taxonomic profiling example using [MetaPhlAn2](https://bitbucket.org/biobakery/metaphlan2/src/default/) and you will use [STAMP](http://kiwi.cs.dal.ca/Software/STAMP) to visualize the results.

# MetaPhlAn2
## Install MetaPhlAn2:
`$ conda install metaphlan2`  
or  
`$ hg clone https://bitbucket.org/biobakery/metaphlan2 `  
`$ docker pull segatalab/metaphlan2 `  

## Download the data:
`$ wget https://www.dropbox.com/s/l87mmmjs0fr85ir/hmp_metagenomics.zip `  
`$ unzip hmp_metagenomics.zip`  
`$ cd hmp_metagenomics`  

See what the metadata looks like:  
`$ less hmp_map.txt`  

Count how many samples are there:  
`$ wc -l hmp_map.txt`  

## Run MetaPhlAn2:  

Run MetaPhlAn2 on a single sample:  
`$ mkdir output`  
`$ metaphlan2.py ./hmp_metagenomics/fastq/SRS011152.fastq --input_type fastq > output/SRS011152.txt`  
`$ less output/SRS011152.txt`  

Merge the outputs:

`$ ./utils/merge_metaphlan_tables.py ./output/* > metaphlan_merged_all.txt`  
`$ less metaphlan_merged_all.txt`  

Turn txt file into spf file so we can import it into STAMP:  

`$ git clone https://github.com/LangilleLab/microbiome_helper `  
`$ ./microbiome_helper/metaphlan_to_stamp.pl metaphlan_merged_all.txt > metaphlan_merged_all.spf `  
`$ awk '!/t__/ { print }' metaphlan_merged_all.spf > metaphlan_merged_all.spf `  
`$ less metaphlan_merged_all.spf `  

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