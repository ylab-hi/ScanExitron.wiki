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
Once you got one, you can login [NCI Genomic Data Commons](https://portal.gdc.cancer.gov/) to obtain an authentication token (gdc-user-token.txt) so as to download GDC controlled data such as PRAD RNA-seq data.

Here shows the first two lines in "obtain_bam.sh"
```
token=$(<gdc-user-token.txt)
curl --header "X-Auth-Token: $token" 'https://api.gdc.cancer.gov/data/21ebc131-0bdc-4dcb-900f-6da23466ad6a' --output BAMs/TCGA-EJ-A65D-01A-11R-A30B-07.bam && samtools index BAMs/TCGA-EJ-A65D-01A-11R-A30B-07.bam BAMs/TCGA-EJ-A65D-01A-11R-A30B-07.bai
```

