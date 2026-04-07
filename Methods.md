## Data Organization and Management
A structured directory system was created to ensure reproducibility and robust handling of large sequencing datasets. Raw sequencing data were   extracted from the course directory and linked to the project workspace using symbolic links, mainating the original files while avoiding unnecessary data duplication. To not duplicate data on the project workspace, symbolic links are also created for output sequences after processing. A metadata file (sample_info.csv) was established and updated throughout the project to maintain consistent mapping between sample identifiers and raw file names.

Version control was implemented using Git, with large data files excluded via a .gitignore file because version control for these large datasets is not needed and takes a lot of storage. The .gitignore file was also created to separate source code and analysis outputs from raw and intermediate datasets. 

---

## Initial Quality Control
Quality assessment of raw sequencing data was performed using FastQC. Analyses were done on chromosome 3 and whole genome datasets (used for later analysis) using 2 to 4 CPU cores depending on file size. The FastQC reports for chromosome 3 Illumina reads indicated high overall sequence quality, with strong per base quality scores and no detectable adapter contamination.

---

## Read Trimming

Preprocessing of Illumina paired end reads for chromosome 3 was carried out using Trimmomatic (v0.39). Trimming was performed to remove low quality bases from read ends using the following parameters: a sliding window approach (4:15), removal of leading and trailing bases with quality below 3, and a minimum read length threshold of 36 base pairs. The analysis was executed using 4 CPU cores.

An initial trimming run was interrupted due to loss of SSH connection, and no log file was generated. To ensure full reproducibility and obtain trimming statistics, the trimming step was repeated with output logging.

---
## Trimming Performance Evaluation

Trimmomatic output statistics indicated that 20,979,851 read pairs were processed, of which 98.85% survived as properly paired reads. A small proportion of reads survived as singletons (0.70% forward only and 0.42% reverse only), while only 0.03% of reads were discarded. These results confirm that the input data were of high quality and required only minimal trimming, consistent with the initial FastQC analysis.

---
## Post-trimming FastQC Quality Control

A second quality assessment was performed using FastQC on the trimmed paired end reads. This step was conducted to verify that sequence quality remained high after trimming and that the reads were ready for genome assembly.

---

