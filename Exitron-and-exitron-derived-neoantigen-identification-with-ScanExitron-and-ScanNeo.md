# Welcome

Thank you for your interest in using ScanExitron to identify exitron splicing events and ScanNeo to identify exitron-derived neoantigens in your RNA-seq dataset. In this tutorial, I am going to show you how to prepare data, select appropriate parameters, and run ScanExitron and ScanNeo using a toy example dataset and a real dataset. While this vignette accurately portrays the steps I would take to run the software and analyze the results, I do not go into detail on all of the parameters and limitations you should consider when running this on your data. Before starting, please read the original paper [Wang et al., 2021](https://www.cell.com/molecular-cell/fulltext/S1097-2765(21)00223-9).

Through this tutorial I will show you the following things:

* Data preparation
* Software installation
* Preparing the reference genome sequences and gene annotation files 
* Run ScanExitron
* Run ScanNeo

# Data preparation

## Toy example dataset

Example RNA-seq data is available at GitHub [example.bam](https://github.com/ylab-hi/ScanExitron/blob/master/example_data/example.bam), [example.bai](https://github.com/ylab-hi/ScanExitron/blob/master/example_data/example.bai) 

## TCGA PRAD dataset

TCGA PRAD RNA-seq dataset is available at [NCI Genomic Data Commons](https://portal.gdc.cancer.gov/).
The metainfo for this dataset and downloading commands are available at GitHub [TCGA_data](https://github.com/ylab-hi/ScanExitron/tree/master/TCGA_data). But before you start the downloading work, you have to have an [eRA commons](https://era.nih.gov/register-accounts/register-in-era-commons.htm?q=manage-accounts/register-in-era-commons.htm) account.
Once you got one, you can login [NCI Genomic Data Commons](https://portal.gdc.cancer.gov/) to obtain an authentication token [__gdc-user-token.txt__](https://docs.gdc.cancer.gov/API/Users_Guide/Getting_Started/#authentication) so as to download GDC controlled data such as PRAD RNA-seq data.

You can create a folder named __BAMs__. Then run __obtain_bam.sh__ to download PRAD RNA-seq BAM files.
Here shows the first two lines in "__obtain_bam.sh__", as followed.
```
token=$(<gdc-user-token.txt)
curl --header "X-Auth-Token: $token" 'https://api.gdc.cancer.gov/data/21ebc131-0bdc-4dcb-900f-6da23466ad6a' --output BAMs/TCGA-EJ-A65D-01A-11R-A30B-07.bam && samtools index BAMs/TCGA-EJ-A65D-01A-11R-A30B-07.bam BAMs/TCGA-EJ-A65D-01A-11R-A30B-07.bai
```

HLA class I four-digit types of 495 out of 496 TCGA PRAD samples were obtained from (Thorsson et al., 2018) (https://gdc.cancer.gov/about-data/publications/panimmune). 
```
token=$(<gdc-user-token.txt)
curl --header "X-Auth-Token: $token" 'https://api.gdc.cancer.gov/data/2cf05dd5-9653-497a-8c7e-45ba0d1d237a' --output OptiTypeCallsHLA_20171207.tsv
```

For the last remaining sample used in this study, ScanNeo was employed for HLA class I typing.

```
ScanNeo_utils.py TCGA-M7-A725-01A-12R-A32O-07.bam
```
HLA class I four-digit type for this sample will be "HLA-A*31:01,HLA-C*17:01,HLA-B*40:01,HLA-A*30:04,HLA-C*03:04,HLA-B*41:01".

# Software installation

## Installing ScanExitron

+ Install ScanExitron dependencies

   1. Install RegTools v0.4.2

     ```git clone --depth 1 --branch 0.4.2 https://github.com/griffithlab/regtools.git```

   2. Install other dependent packages via conda.

    ```conda install -c bioconda samtools betools pyfaidx bedops```

+ Install ScanExitron by running the following code:

    ```git clone https://github.com/ylab-hi/ScanExitron.git```

## Installing ScanNeo

+ Install ScanNeo dependencies
   1. Install transIndel v2.0

  ```$ git clone https://github.com/cauyrd/transIndel```

   Add the directory of transIndel_build_RNA.py and transIndel.py to the $PATH environment variable.
  
   2. Install [IEDB HLA class I binding prediction tools](https://downloads.iedb.org/tools/mhci/3.1/IEDB_MHC_I-3.1.tar.gz)

   3. Install other dependent packages via conda.

   ```conda install -c bioconda optitype ensembl-vep sambamba bedtools picard bwa yara razers3 pyfaidx pyvcf``` 
   ```conda install -c conda-forge coincbc```
   ```conda install -c anaconda hdf5```

   4. configure VEP, optitype and yara index according to the [ScanNeo manual](https://github.com/ylab-hi/ScanNeo).
+ Install ScanNeo by running the following code:
     ```$ git clone https://github.com/ylab-hi/ScanNeo.git```

# Preparing the reference genome sequences and gene annotation files

ScanExitron utilized annotated coding sequence (CDS) to probe the exitrons, and it also extracted splice sites using the reference genome sequences. The human reference genome sequences and gene annotation will be used for ScanExitron. 

ScanNeo utilized reference genome sequences to update the reference and alternate allele sequences to each exitron splicing event.

For hg38 reference genome, you can run the following commands for preparation.
```
wget https://hgdownload.cse.ucsc.edu/goldenpath/hg38/bigZips/hg38.fa.gz
gunzip hg38.fa.gz
wget ftp://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_21/gencode.v21.annotation.gtf.gz
gunzip gencode.v21.annotation.gtf.gz
grep -P "\tCDS\t" gencode.v21.annotation.gtf | gtf2bed  > gencode.hg38.CDS.bed
```

For hg19 reference genome, you can run the following commands for preparation.

```
wget https://hgdownload.cse.ucsc.edu/goldenpath/hg19/bigZips/hg19.fa.gz
gunzip hg19.fa.gz
ftp://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_19/gencode.v19.annotation.gtf.gz
gunzip gencode.v19.annotation.gtf.gz
grep -P "\tCDS\t" gencode.v19.annotation.gtf | gtf2bed  > gencode.hg19.CDS.bed
```

# Run ScanExitron




# Run ScanNeo