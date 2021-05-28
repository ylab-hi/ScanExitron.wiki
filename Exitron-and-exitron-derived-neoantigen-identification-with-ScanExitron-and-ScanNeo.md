# Welcome

Thank you for your interest in using ScanExitron to identify exitron splicing events and ScanNeo to identify exitron-derived neoantigens in your RNA-seq dataset. In this tutorial, I am going to show you how to prepare data, select appropriate parameters, and run ScanExitron and ScanNeo using a toy example dataset and a real dataset. While this vignette accurately portrays the steps I would take to run the software and analyze the results, I do not go into detail on all of the parameters and limitations you should consider when running this on your data. Before starting, please read the original paper [Wang et al., 2021](https://www.cell.com/molecular-cell/fulltext/S1097-2765(21)00223-9).

Through this tutorial I will show you the following things:

* Data preparation
* Software installation
* Preparing the reference genome sequences and gene annotation files 
* Run ScanExitron for the example dataset
* Run ScanNeo for the example dataset
* Run this protocol for the TCGA-PRAD dataset

# Data preparation

## Toy example dataset

Example RNA-seq data is available at GitHub [example.bam](https://github.com/ylab-hi/ScanExitron/blob/master/example_data/example.bam), [example.bai](https://github.com/ylab-hi/ScanExitron/blob/master/example_data/example.bai) 

## TCGA PRAD dataset

TCGA PRAD RNA-seq dataset is available at [NCI Genomic Data Commons](https://portal.gdc.cancer.gov/).
The metainfo for this dataset and downloading commands are available at GitHub [TCGA_data](https://github.com/ylab-hi/ScanExitron/tree/master/TCGA_data). But before you start the downloading work, you have to have an [eRA commons](https://era.nih.gov/register-accounts/register-in-era-commons.htm?q=manage-accounts/register-in-era-commons.htm) account.
Once you got one, you can login [NCI Genomic Data Commons](https://portal.gdc.cancer.gov/) to obtain an authentication token [__gdc-user-token.txt__](https://docs.gdc.cancer.gov/API/Users_Guide/Getting_Started/#authentication) so as to download GDC controlled data such as PRAD RNA-seq data.

You can create a folder named __BAMs__. Then run [__obtain_bam.sh__](https://github.com/ylab-hi/ScanExitron/blob/master/TCGA_data/obtain_bam.sh) to download PRAD RNA-seq BAM files.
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
HLA class I four-digit type for this sample will be "HLA-A\*31:01,HLA-C\*17:01,HLA-B\*40:01,HLA-A\*30:04,HLA-C\*03:04,HLA-B\*41:01".

# Software installation

## Installing ScanExitron

+ Install ScanExitron dependencies

   1. Install RegTools v0.4.2

     ```git clone --depth 1 --branch 0.4.2 https://github.com/griffithlab/regtools.git```

   2. Install other dependent packages via conda.

    ```conda install -c bioconda samtools betools pyfaidx bedops```

+ Install ScanExitron by running the following code:

    ```git clone https://github.com/ylab-hi/ScanExitron.git```
    Add the directory of ScanExitron to the $PATH environment variable. 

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
    Add the directory of ScanNeo to the $PATH environment variable.  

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

# Run ScanExitron for the example dataset

+ Run ScanExitron with the following command

```
   ScanExitron.py -i example.bam --ao 3 --pso 0.05 -m 50 -r hg38
```

Note: In practice, the different parameter settings will result in the different number of exitrons identified. For example, if you set a higher alternate allele observation (AO) and percent spliced out (PSO), you will get a smaller number of exitrons.  Additional details for running ScanExitron and updates to the parameters can be found at the project [GitHub repository](https://github.com/ylab-hi/ScanExitron).

  Multiple files will be generated in this step, including 
  * “example.hq.bam”
  * “example.hq.bam.bai”
  * “example.hq.janno”
  * “example.exitron” 

"example.hq.bam" is the mapping quality filtered (MAPQ>50) BAM file. 
"example.hq.janno" is annotated junction file. For a more detailed explanation, please refer to [RegTools](https://regtools.readthedocs.io/en/latest/commands/junctions-annotate/). Researchers may use them for other purpose of interest, so we kept them. 

The identified exitrons are stored in the [example.exitron](https://github.com/ylab-hi/ScanExitron/blob/master/example_data/example.exitron) file. In order to feed the ScanExitron results to ScanNeo, output files of ScanExitron are required to be converted to VCF format using the utility script named [exitron2vcf.py](https://github.com/ylab-hi/ScanExitron/blob/master/utils/exitron2vcf.py) contained in the ScanExitron utils folder with the following command:

```
   exitron2vcf.py -i example.exitron -o example.vcf  
```
The output VCF file is available at [ScanExiton Github repository](https://github.com/ylab-hi/ScanExitron/blob/master/example_data/example.vcf)

# Run ScanNeo for the example dataset

+ ScanNeo first added corresponding reference and alternate allele sequences to each EIS event. Next, these events were annotated with variant effect predictor (VEP) [McLaren et al., 2016](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-016-0974-4).  Run this annotation step of ScanNeo using the following command.  
    
```
ScanNeo.py anno -i example.vcf -o example.vep.vcf
```

+ Neoantigen prediction step of ScanNeo used VEP annotated VCF file as input to predict neoantigens using the following command.
    
```
ScanNeo.py hla -i example.vep.vcf --alleles HLA-A*68:02,HLA-A*23:01,HLA-B*07:02,HLA-B*53:01,HLA-C*07:02,HLA-C*04:01 -t 16 --af PSO -e 9 -p /path/to/iedb/ -o example.tsv
```

The putative exitron-derived neoantigens are stored in the [example.tsv](https://github.com/ylab-hi/ScanExitron/blob/master/example_data/example.tsv) file.
 
# Run this protocol for the TCGA-PRAD dataset

+ In the Data Preparation step, you already downloaded data in the [__BAMs__](https://github.com/ylab-hi/ScanExitron/tree/master/TCGA_data/BAMs) folder.
You can run [__gen_EIS_cmd.py__](https://github.com/ylab-hi/ScanExitron/blob/master/TCGA_data/BAMs/gen_EIS_cmd.py) to generate the [commands](https://github.com/ylab-hi/ScanExitron/blob/master/TCGA_data/BAMs/run_ScanExitron.sh) for exitron calling with ScanExitron. You'd better run the commands in a queue system such as [Slurm](https://slurm.schedmd.com/).

+ According to the metainfo in [PRAD.info.txt](https://github.com/ylab-hi/ScanExitron/blob/master/TCGA_data/PRAD.info.txt), you can separate the exitrons identified into two groups (tumors and normals), and put them into these two folders([tumors](https://github.com/ylab-hi/ScanExitron/tree/master/TCGA_data/tumors) and [normals](https://github.com/ylab-hi/ScanExitron/tree/master/TCGA_data/normals)).

+ In the __normals__ directory, we then used [normal_sample_count.py](https://github.com/ylab-hi/ScanExitron/blob/master/TCGA_data/normals/normal_sample_count.py) to obtain the number of normal samples for every exitron identified in normal samples. The summarized results are available in [normal.stats.txt](https://github.com/ylab-hi/ScanExitron/blob/master/TCGA_data/normals/normal.stats.txt).

+ We can begin to call tumor-specific exitrons(TSEs), by excluding the EIS events in tumor samples that were also found in more than three normal samples. This action has been achieved using [gen_TSEs.py](https://github.com/ylab-hi/ScanExitron/blob/master/TCGA_data/TSEs/gen_TSEs.py). In order to feed the TSEs from ScanExitron to ScanNeo, output files of ScanExitron are required to be converted to VCF format using the utility script named exitron2vcf.py. The directory of exitron2vcf.py should be in the $PATH environment variable.
   1. Create a new folder named [__VCFs__](https://github.com/ylab-hi/ScanExitron/tree/master/TCGA_data/TSEs/VCFs), and run the __exitron2vcf.sh__ which was generated by [__gen_exitron2vcf_cmd.py__](https://github.com/ylab-hi/ScanExitron/blob/master/TCGA_data/TSEs/gen_exitron2vcf_cmd.py).
   2. In the __VCFs__ folder, run [__gen_anno.py__](https://github.com/ylab-hi/ScanExitron/blob/master/TCGA_data/TSEs/VCFs/gen_anno.py) to generate the [shell script](https://github.com/ylab-hi/ScanExitron/blob/master/TCGA_data/TSEs/VCFs/run_ScanNeo_anno.sh) for ScanNeo VCF annotation step. Run this shell script to generate a list of VEP annotated VCF files for TSEs identified (*.vep.vcf).
   3. Create a new folder named [__neoantigens__](https://github.com/ylab-hi/ScanExitron/tree/master/TCGA_data/TSEs/neoantigens). You can run [__gen_neoantigen.py__](https://github.com/ylab-hi/ScanExitron/blob/master/TCGA_data/TSEs/neoantigens/gen_neoantigen.py) to generate the shell script for ScanNeo neoantigen prediction step. Run this shell script to generate exitron-derived neoantigens for PRAD cohort.

   __Note__: We didn't provide __PRAD.info.with.HLA.txt__ used in gen_neoantigen.py here. Because it contains the HLA class I types for the PRAD cohort, which is a controlled dataset by NCI. You can follow the instructions in the __Data preparation__ section to obtain it. Or if you do have difficulty in obtaining the four-digit HLA type data, you may contact the authors for another option.

 # Thank you
Thank you for using this tutorial!
 
If you have any questions, please do not hesitate to contact me through GitHub or at my email:
![email](https://user-images.githubusercontent.com/1468563/120046029-e7ee6900-bfd6-11eb-8eaf-a54cb93eb703.png) 


 





