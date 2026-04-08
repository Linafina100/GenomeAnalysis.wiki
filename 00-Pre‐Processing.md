# 0.1 Initial Quality Control
Quality assessment of raw sequencing data was performed using FastQC. Analyses were done on chromosome 3 and whole genome datasets (used for later analysis) using 2 to 4 CPU cores depending on file size. The FastQC reports for chromosome 3 Illumina reads indicated high overall sequence quality as seen in the basic statistics below for the forward strand, with strong per base quality scores and no detectable adapter contamination. This indicated that only minimal preprocessing would be required prior to assembly.

<img width="527" height="424" alt="Screenshot 2026-04-08 at 09 57 09" src="https://github.com/user-attachments/assets/2aea1c0e-76e1-4164-8c65-a1f322aeffe6" />

<img width="668" height="423" alt="Screenshot 2026-04-08 at 09 57 50" src="https://github.com/user-attachments/assets/ccfcfc03-db40-4f31-b960-0f1a8d330e9c" />

# Read Trimming
Preprocessing of Illumina paired end reads for chromosome 3 was carried out using Trimmomatic (v0.39). Trimming was performed to remove low quality bases from read ends using the following parameters: a sliding window approach (4:15), removal of leading and trailing bases with quality below 3, and a minimum read length threshold of 36 base pairs. The analysis was executed using 4 CPU cores.

An initial trimming run was interrupted due to loss of SSH connection, and no log file was generated. To ensure full reproducibility and obtain trimming statistics, the trimming step was repeated with output logging.

# Trimming Performance Evaluation
Trimmomatic output statistics indicated that 20,979,851 read pairs were processed, of which 98.85% survived as properly paired reads. A small proportion of reads survived as singletons (0.70% forward only and 0.42% reverse only), while only 0.03% of reads were discarded. These results confirm that the input data were of high quality and required only minimal trimming, consistent with the initial FastQC analysis.

# Post-trimming FastQC Quality Control
A second quality assessment was performed using FastQC on the trimmed paired end reads. This step was conducted to verify that sequence quality remained high after trimming and that the reads were ready for genome assembly.