### 22nd December 2024 - Start of the project
Downloaded my SNP data.
Ran clean_csv_snpdata.py and started running annotate_snps_each_chromosome.py. 

### 28th December 2024
Tried further annotation using Ensembl but did not retrieve the information I wanted, which are the names of the genes residing in the positions of each SNP. Decided to try with the NCBI database instead. 

### 29th December - 11th January
Realized I needed to update Spyder in Anaconda to continue due to some issues with one package I wanted to use in the scripts. The updates did not want to run smoothly and took several days. I tried the updates in several different ways until I decided to try and uninstall and reinstall everything from the beginning instead. 

### 12th January 2025
Started writing on the main_gene_extraction.py and the gene_extraction_utils.py in Thonny.

### 15th January 2025
Started running main_gene_extraction.py and included an NCBI API key which allows for 10 requests per second instead of 3. Did not however include the sleep-function in the script which results in that some gene names and ids are not retrieved correctly. The majority of the requests come through as they should though so I do not believe this impacts the pipeline further down the stream too much. 
Uninstalled Anaconda to reinstall it later, hopefully this solves my updating issues of the softwares and its packages.



