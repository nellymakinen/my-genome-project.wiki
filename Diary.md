### 22nd December 2024
Downloaded my SNP data.
Ran clean_csv_snpdata.py and started running annotate_snps_each_chromosome.py. 

### 28th December 2024
Tried further annotation using Ensembl but did not retrieve the information I wanted, which are the names of the genes residing in the positions of each SNP. 

### 29th December 2024 - 11th January 2025
Realized I needed to update Spyder in Anaconda to continue due to some issues with one package I wanted to use in the scripts. The updates did not want to run smoothly and took several days. I tried the updates in several different ways until I decided to try and uninstall and reinstall everything from the beginning instead. 

### 12th January 2025
Wrote and ran API_connection to see if this was the issue with fetching information from the Ensembl database. Realized the URL resulted in fetching a 404 code instead of the correct information. Finally got the correct information to be downloaded as json but quickly realized that the gene names and ids were not included. Decided to try fetching gene names with the NCBI database instead. 
Started writing on the main_gene_extraction.py and the gene_extraction_utils.py in Thonny.
Downloaded variant and drug interaction data as well as clinical annotation data for downstream analyses. Downloaded the data and database from Pharmgkb and CTDbase.

### 15th January 2025
Started running main_gene_extraction.py and included an NCBI API key which allows for 10 requests per second instead of 3. Did not however include the sleep-function in the script which results in that some gene names and ids are not retrieved correctly. The majority of the requests come through as they should though so I do not believe this impacts the pipeline further down the stream too much. 
Uninstalled Anaconda to reinstall it later, hopefully this solves my updating issues of the softwares and its packages.
Downloaded the GRCh38.p14 human reference genome for downstream analyses.
Had to switch over to a non-parallel script for chromosome 1-9 as well as the two Y-chromosomes since I exceeded the API rate limit which led to no results for gene names and ids. Even when I added the sleep-function and used the API key afterwards it did not want to fetch information properly.



