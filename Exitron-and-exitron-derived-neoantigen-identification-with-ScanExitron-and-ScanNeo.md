# Welcome

Thank you for your interest in using ScanExitron to identify exitron splicing events and ScanNeo to identify exitron-derived neoantigens in your RNA-seq dataset. In this tutorial, I am going to show you how to prepare data, select appropriate parameters, and run ScanExitron and ScanNeo using a toy example dataset and a real dataset. While this vignette accurately portrays the steps I would take to run the software and analyze the results, I do not go into detail on all of the parameters and limitations you should consider when running this on your data. Before starting, please read the original paper [Wang et al., 2021](https://www.cell.com/molecular-cell/fulltext/S1097-2765(21)00223-9).

Through this tutorial I will show you the following things:

* Data preparation
* Software installation
* Software configuration
* Run ScanExitron
* Run ScanNeo

# Data preparation

## Toy example dataset

Example RNA-seq data is available at GitHub [example.bam](https://github.com/ylab-hi/ScanExitron/blob/master/example_data/example.bam), [example.bai](https://github.com/ylab-hi/ScanExitron/blob/master/example_data/example.bai) 

## TCGA PRAD dataset

TCGA PRAD RNA-seq dataset is available at [NCI Genomic Data Commons](https://portal.gdc.cancer.gov/).
The metainfo for this dataset and downloading commands are available at GitHub [TCGA_data](https://github.com/ylab-hi/ScanExitron/tree/master/TCGA_data). But before you start the downloading work, you have to have an [eRA commons](https://era.nih.gov/register-accounts/register-in-era-commons.htm?q=manage-accounts/register-in-era-commons.htm) account.
Once you got one, you can login [NCI Genomic Data Commons](https://portal.gdc.cancer.gov/) to obtain an authentication token [__gdc-user-token.txt__](https://docs.gdc.cancer.gov/API/Users_Guide/Getting_Started/#authentication) so as to download GDC controlled data such as PRAD RNA-seq data.

You can create a folder named __BAMs__. Then run __obtain_.bam.sh__ to download PRAD RNA-seq BAM files.
Here shows the first two lines in "__obtain_bam.sh__", as followed.
```
token=$(<gdc-user-token.txt)
curl --header "X-Auth-Token: $token" 'https://api.gdc.cancer.gov/data/21ebc131-0bdc-4dcb-900f-6da23466ad6a' --output BAMs/TCGA-EJ-A65D-01A-11R-A30B-07.bam && samtools index BAMs/TCGA-EJ-A65D-01A-11R-A30B-07.bam BAMs/TCGA-EJ-A65D-01A-11R-A30B-07.bai
```
# Software installation

## Installing ScanExitron
   a. Install ScanExitron dependencies
         i.  Install RegTools v0.4.2
                       $ git clone --depth 1 --branch 0.4.2 https://github.com/griffithlab/regtools.git
       	   ii. Install other dependent packages via conda.
	   $conda install -c bioconda samtools betools pyfaidx bedops
          b.   Install ScanExitron by running the following code:
 $ git clone https://github.com/ylab-hi/ScanExitron.git
2. Installing ScanNeo
a. Install ScanNeo dependencies
      i. Install transIndel v2.0
  $ git clone https://github.com/cauyrd/transIndel
Add the directory of transIndel_build_RNA.py and transIndel.py to the $PATH environment variable.
ii. Install IEDB HLA class I binding prediction tools (https://downloads.iedb.org/tools/mhci/3.1/IEDB_MHC_I-3.1.tar.gz)
            iii. Install other dependent packages via conda.
      $ conda install -c bioconda optitype ensembl-vep sambamba bedtools picard bwa yara razers3 pyfaidx pyvcf  
      $ conda install -c conda-forge coincbc
      $ conda install -c anaconda hdf5
            iv. configure VEP, optitype and yara index according to the ScanNeo manual (https://github.com/ylab-hi/ScanNeo).
        b. Install ScanNeo by running the following code:
           $ git clone https://github.com/ylab-hi/ScanNeo.git



