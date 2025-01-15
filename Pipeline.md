## General setup of my pipeline
1. Clean downloaded csv-file of SNPs
2. Annotate SNPs to their function and divide original file into files separated by chromosome
3. Annotate SNPs to their gene name and ID
4. Clean files of non-relevant data
5. Drugs and chemical analysis

### 1. Clean downloaded csv-file
In the first part of the pipeline, clean_csv_snpdata.py was run using Spyder through Anaconda to remove any metadata in the csv-file which is not needed for the downstream analysis. The input file to this script is the raw data in the form of a csv-file downloaded from previous sequencing of my own DNA, resulting in approximately 650 k SNPs derived from SNP genotyping. The output file is a copy of the input file, without any metadata.

### 2. Annotate SNPs to their variants and divide original file into files separated by chromosome
annotate_snps_each_chromosome.py was run using Spyder through Anaconda to insert a column in the csv-files describing what kind of variant each SNP corresponds to in the genome, for example such as intergenic, intron, missense, regulatory region etc variant. The information was retrieved from Ensembl. This script also divides the original csv-file into 24 separate csv-files, one for each chromosome and outputs them into one directory. The input of this script is the cleaned file from the previous step of the pipeline and the output is a directory containing csv-files with annotations in form of types of variants for each SNP.

### 3. Annotate SNPs to their gene name and ID
main_gene_extraction.py was run, which utilizes functions included in gene_extraction_utils.py using Thonny to add information in the csv-files such as gene name and gene ID for each SNP is the data. The information was retrieved from NCBI. The input to this script are the annotated csv-files from the previous step of this pipeline and the output is a directory which includes all files with further annotations of gene name and id for each chromosome.

### 4. Clean files of non-relevant data

### 5. Drugs and chemical analysis



